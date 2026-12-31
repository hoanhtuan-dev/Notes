# HỆ THỐNG VẬN HÀNH AGENT LOCAL TRÊN DEEPSEEK HARNESS

**Phiên bản:** 1.0 — Tài liệu vận hành cuối cùng
**Đối tượng đọc:** Agent (Router, Worker, Reviewer) và người vận hành
**Ngân sách ngữ cảnh:** 128K mặc định, 256K mở rộng có điều kiện
**Nền tảng:** DeepSeek Harness (DSH) + model local (Ollama / llama.cpp / LM Studio / vLLM)

---

## 0. NGUYÊN TẮC XUYÊN SUỐT

Năm nguyên tắc bất biến. Mọi quyết định thiết kế phía sau đều suy ra từ đây.

1. **Không để LLM tự chia việc.** Phân rã task do spec deterministic quyết định, không do Router/Planner sinh bằng LLM.
2. **Không merge không kiểm chứng.** Mọi thay đổi vào main phải qua trial merge + `verify_cmd` xanh + review gate.
3. **Không có LLM trong vòng quyết định merge.** Merge Engine là code deterministic.
4. **Ngữ cảnh là tài nguyên có hạn.** Mỗi token nạp vào phải có lý do; ledger và audit trail nằm **ngoài** context window.
5. **Đo trước, tối ưu sau.** Không có metric thì không có tối ưu — chỉ có giả thuyết.

---

## 1. KIẾN TRÚC TỔNG THỂ

### 1.1. Bốn tầng, một luồng

```
User Goal
   │
   ▼
┌──────────────────────────────────────────────┐
│  TẦNG 1 — PLANNER (deterministic)            │
│  • Đọc architecture.json + spec template     │
│  • Sinh task DAG (YAML)                      │
│  • Spec Linter chạy trước khi dispatch       │
└──────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────┐
│  TẦNG 2 — TASK STORE (SQLite/JSON)           │
│  • Atomic claim                              │
│  • File ownership lock (runtime)             │
│  • Dispatch khi deps xong + scope rảnh       │
└──────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────┐
│  TẦNG 3 — WORKER POOL (DSH subagent)         │
│  • Mỗi task một git worktree riêng           │
│  • spawn / fork-lite / continuable           │
│  • Context budget riêng theo lane            │
└──────────────────────────────────────────────┘
   │
   ▼
┌──────────────────────────────────────────────┐
│  TẦNG 4 — MERGE ENGINE + EVIDENCE LAYER      │
│  • Serial merge queue                        │
│  • Trial merge → verify_cmd → verdict        │
│  • Receipt + Ledger + Attribution            │
│  • Xanh → main moves; đỏ → needs_human       │
└──────────────────────────────────────────────┘
```

### 1.2. Vai trò DSH trong kiến trúc

DSH cung cấp sẵn:
- **Router/Worker pattern** (Super-agent): Router giữ ngữ cảnh toàn cục, Worker chạy session riêng.
- **Subagent backends**: `spawn`, `fork`, `fork-lite`, `continuable`.
- **Worktree isolation**: `enter_worktree({ name, from })`.
- **Local model routing**: `dsh-local-ai` (Ollama/LM Studio/vLLM/llama.cpp + fallback cloud).
- **Task runner**: `dsh-plugin-task-runner` với `maxWorkerResultTokens`, `maxWorkerContextTokens`.
- **Context engineering**: `dsh-context-engineering` (injectionQuotas), `dsh-agent-instructions` (maxBytes), `dsh-workspace-docs` (on-demand doc map), `dsh-projects-mode` (project memory).
- **Accounting**: `dsh-work-log`, `dsh-token2biq`, `dsh-supervisor-mode` (verify + verdict.json), `dsh-agent-contract` (ledger + audit).

Bạn **bổ sung** ba lớp mà DSH chưa ép buộc:
1. **Spec Linter** (Tầng 1) — chặn spec sai trước dispatch.
2. **File Ownership Lock** (Tầng 2) — runtime lock, không chỉ dựa vào spec.
3. **Merge Engine deterministic** (Tầng 4) — code, không phải agent.

---

## 2. CẤU TRÚC DỰ ÁN

### 2.1. Cây thư mục chuẩn

```
project-root/
├── AGENTS.md                  # Router ngữ cảnh — ≤60 dòng
├── architecture.json          # Bản đồ module — ≤3K token
├── .dsh/
│   └── skills/                # Skill dự án (rank 100)
│       ├── review-diff/SKILL.md
│       ├── add-endpoint/SKILL.md
│       └── migrate-db/SKILL.md
├── .agents/
│   └── skills/                # Skill dùng chung (rank 200)
├── .dshignore                 # File không bao giờ vào context
├── docs/
│   ├── PROJECT.md             # Mục tiêu, stack, lệnh
│   ├── CONVENTIONS.md         # Quy ước code
│   ├── ARCHITECTURE.md        # ADR
│   └── ONBOARDING.md          # Setup local
├── specs/
│   ├── templates/             # Template spec theo loại task
│   │   ├── add-endpoint.yaml
│   │   ├── fix-bug.yaml
│   │   └── refactor.yaml
│   └── active/                # Spec đang chạy
│       └── <goal-id>.yaml
├── .dsh-state/                # Ngoài context — ledger & receipts
│   ├── ledger.jsonl           # Token/回合 theo task, domain, lane
│   ├── receipts/<task-id>.json
│   ├── verdicts/<task-id>.json
│   └── locks/                 # File ownership lock
├── src/
│   ├── core/                  # Nucleus — <80 dòng
│   │   └── engine.ts
│   ├── auth/                  # Domain
│   │   ├── index.ts           # PUBLIC SURFACE
│   │   ├── contracts.ts       # Types + errors
│   │   └── internal/          # Ẩn — chỉ mở khi task chỉ định
│   │       ├── token.ts
│   │       └── refresh.ts
│   ├── payments/
│   │   ├── index.ts
│   │   ├── contracts.ts
│   │   └── internal/
│   └── shared/                # Tiện ích nhỏ, không logic domain
└── tests/
```

### 2.2. `AGENTS.md` — Router ngữ cảnh, ≤60 dòng

**Chỉ chứa ba thứ:** điểm khởi đầu, ràng buộc cứng, đường dẫn tri thức sâu.

```markdown
# AGENTS.md

## Điểm khởi đầu (bắt buộc theo thứ tự)
1. Đọc `architecture.json` — bản đồ module + dependency.
2. Đọc task spec trong `specs/active/<goal-id>.yaml` — task của bạn nằm ở đó.
3. Chỉ mở file trong `owned_files` của task bạn được giao.

## Ràng buộc cứng
- KHÔNG sửa file ngoài `owned_files`.
- KHÔNG mở `internal/` của domain khác domain đang làm.
- KHÔNG tự merge; merge do Merge Engine quyết định.
- Khi task kết thúc: ghi receipt vào `.dsh-state/receipts/<task-id>.json`.
- KHÔNG đọc `.dsh-state/ledger.jsonl` trừ khi Router yêu cầu truy vấn cụ thể.

## Tri thức sâu (đọc on-demand)
- Quy ước code: `docs/CONVENTIONS.md` — đọc trước khi viết code mới.
- Kiến trúc & ADR: `docs/ARCHITECTURE.md` — đọc khi refactor hoặc thêm module.
- Setup môi trường: `docs/ONBOARDING.md` — chỉ khi task liên quan môi trường.
- Quy trình theo loại task: `.dsh/skills/` — skill tự nạp khi intent khớp.
```

**Quy tắc:** Không mô tả dài dòng dự án. Không liệt kê file. Không lịch sử thay đổi. Không hướng dẫn debug chi tiết.

### 2.3. `architecture.json` — ≤3K token

```json
{
  "nucleus": "src/core/engine.ts",
  "domains": {
    "auth": {
      "entry": "src/auth/index.ts",
      "contracts": "src/auth/contracts.ts",
      "deps": ["shared"],
      "exports": ["authenticate", "authorize", "validateToken"],
      "description": "Authentication and authorization"
    },
    "payments": {
      "entry": "src/payments/index.ts",
      "contracts": "src/payments/contracts.ts",
      "deps": ["shared", "auth"],
      "exports": ["charge", "refund"],
      "description": "Payment processing"
    }
  },
  "layer_flow": "interface → domain → shared",
  "forbidden": [
    "domain → other domain internal/",
    "domain → domain circular",
    "shared → domain"
  ],
  "commands": {
    "test": "npm test",
    "lint": "npm run lint",
    "verify_all": "npm run verify"
  }
}
```

**Quy tắc:** Không liệt kê từng file — chỉ domain và export. Agent dùng công cụ để "khoan" xuống chi tiết.

### 2.4. Domain — "bề mặt mỏng, ruột sâu"

Mỗi domain có:
- `index.ts` — public surface, **chỉ export contract** (20–40 dòng).
- `contracts.ts` — types + error definitions.
- `internal/` — implementation, **không mở trừ khi task chỉ định**.

**Quy tắc agent:** Khi sửa domain `auth`, mở `auth/index.ts` + `auth/contracts.ts` để hiểu interface, sau đó **chỉ mở đúng file `internal/` mà `owned_files` chỉ định**. Không bao giờ đọc cả thư mục `internal/`.

**Ngưỡng phân rã:** Module vượt **~120 dòng** → tách thành domain độc lập.

### 2.5. Skill — progressive disclosure

Đặt trong `.dsh/skills/<skill-name>/SKILL.md`. DSH chỉ nạp **metadata** (tên + mô tả) khi khởi động, nạp **toàn bộ nội dung** khi intent khớp.

**Nguyên tắc viết SKILL.md:** Self-contained. Agent đọc skill là đủ để thực hiện task mà không cần mở file hướng dẫn nào khác.

### 2.6. `.dshignore` — Bảo mật & loại nhiễu

Liệt kê file không bao giờ vào context:
```
.env
.env.*
secrets/
*.pem
*.key
node_modules/
.git/
dist/
build/
.dsh-state/ledger.jsonl    # Ledger không tự động nạp
```

---

## 3. TASK SPEC & SPEC LINTER

### 3.1. Cấu trúc Task Spec (YAML)

```yaml
goal: "Add JWT refresh token support"
goal_verify: "npm run verify:auth"    # verify cấp goal
tasks:
  - id: t1
    type: implement
    owned_files:
      - src/auth/internal/token.ts
      - src/auth/internal/refresh.ts
    deps: []
    verify: "npm test -- auth/token auth/refresh"
    subagent: spawn
    context_budget: 48K
    acceptance:
      - "refresh token có thể được cấp mới"
      - "token cũ bị revoke sau khi refresh"
  - id: t2
    type: test
    owned_files:
      - tests/auth/refresh.test.ts
    deps: [t1]
    verify: "npm test -- auth/refresh"
    subagent: fork-lite
    context_budget: 32K
  - id: t3
    type: docs
    owned_files:
      - docs/auth.md
    deps: [t1]
    verify: "node scripts/check-docs.js"
    subagent: spawn
    context_budget: 24K
```

**Trường bắt buộc:** `id`, `type`, `owned_files`, `deps`, `verify`, `subagent`, `context_budget`.
**Trường khuyến nghị:** `acceptance`, `goal_verify`.

### 3.2. Spec Linter — chạy trước dispatch (BẮT BUỘC)

Spec Linter là **script deterministic**, chạy trước khi Task Store dispatch bất kỳ task nào. Nếu linter fail → không dispatch, báo người.

**Bảy kiểm tra bắt buộc:**

| # | Kiểm tra | Lý do |
|---|---|---|
| 1 | `owned_files` giữa các task in-flight **không giao nhau** | Ngăn xung đột file |
| 2 | `deps` **không có cycle** | Ngăn deadlock |
| 3 | `verify_cmd` **tồn tại** trong `architecture.json → commands` | Ngăn lệnh bịa |
| 4 | `verify_cmd` **fail trên baseline** (code cũ) | Nếu pass ngay, verify vô nghĩa |
| 5 | `owned_files` **tồn tại** và **nằm trong domain được phép** | Ngăn sửa file lạ |
| 6 | `owned_files` **không chạm `.dsh-state/` hoặc `secrets/`** | Ngăn rò rỉ / hỏng ledger |
| 7 | `context_budget` **≤ ngưỡng lane** (xem §5.2) | Ngăn spec đòi ngân sách vô lý |

**Kiểm tra #4 là quan trọng nhất** — nếu `verify_cmd` đã pass trên code cũ, nó không kiểm chứng được gì. Linter phải **chạy thử verify_cmd trên branch main hiện tại** và yêu cầu nó **fail** (trừ khi task là loại "docs" với verify đặc thù).

### 3.3. Spec Templates

Để tránh bottleneck "ai viết spec", cung cấp template cho các loại task phổ biến:

- `specs/templates/add-endpoint.yaml`
- `specs/templates/fix-bug.yaml`
- `specs/templates/refactor.yaml`
- `specs/templates/add-test.yaml`

Người vận hành chỉ cần copy template, điền `owned_files`, `deps`, `verify`. **Không để LLM sinh spec từ đầu** trừ khi có người review.

---

## 4. DISPATCH & PHÂN CÔNG

### 4.1. Quy tắc chọn `subagent` backend

| Loại task | Backend | Lý do |
|---|---|---|
| Implement module mới, độc lập | `spawn` | Context trống, thấp nhất |
| Sửa lỗi dựa trên phân tích trước | `fork-lite` | Chỉ N lượt gần nhất; tránh context rot |
| Review diff | `spawn` | Chỉ cần spec + diff + file gốc |
| Tiếp tục task gián đoạn | `continuable` | Giữ session, không spawn lại |
| **KHÔNG dùng** `fork` toàn bộ | — | Kế thừa lịch sử dài → context rot ngay |

**Trước khi `fork-lite`:** chạy **deterministic compaction** để đưa lịch sử cha về **≤40K**.

### 4.2. File Ownership Lock — runtime, không chỉ spec

Task Store phải có **lock table**: khi task được dispatch, các file trong `owned_files` bị **lock**. Task khác có `owned_files` giao nhau → **từ chối dispatch** cho đến khi lock được giải phóng (task xong hoặc bị hủy).

Lock nằm trong `.dsh-state/locks/`. Lock được giải phóng khi:
- Task `verified` → giải phóng.
- Task `needs_human` → giữ lock, người xử lý.
- Task bị hủy → giải phóng.

**Đây là hàng rào cuối cùng** khi Spec Linter bị bypass hoặc spec thay đổi giữa chừng.

### 4.3. Thứ tự dispatch

Thứ tự suy ra từ `deps` trong spec — **thuần logic, 0 token**. Task Store chỉ dispatch task khi:
1. Tất cả `deps` đã `verified`.
2. Tất cả `owned_files` không bị lock bởi task khác.
3. Ngân sách token toàn cục còn đủ (xem §9).

---

## 5. NGÂN SÁCH NGỮ CẢNH 128K / 256K

### 5.1. Ngân sách hoạt động thực tế

Cửa sổ 128K là tổng ngân sách. Ngân sách **hoạt động** thực tế phải nhỏ hơn để chừa:
- System prompt + tool definitions: 5–15K.
- Output dự phòng: 4–8K.
- Vùng an toàn chống context rot.

### 5.2. Bảng ngân sách theo lane

| Lane | 128K mode | 256K mode | Ghi chú |
|---|---|---|---|
| **Router** | ≤32K | ≤48K | Chỉ giữ plan + summary từ worker |
| **Worker ngắn** (≤120 dòng) | 32–48K | 48–64K | Implement module độc lập |
| **Worker dài** (refactor xuyên file) | 64–80K | 96–128K | Chỉ dùng khi task thực sự cần |
| **Reviewer** | 24–32K | 32–48K | Chỉ đọc diff + spec + file trong scope |
| **Compaction** | Deterministic (0 token LLM) | Deterministic | Không gọi model để nén |

### 5.3. Ngưỡng compaction

- **Soft threshold:** 60% cửa sổ (~77K ở 128K mode) → bắt đầu elide tool output cũ.
- **Hard threshold:** 85% (~109K) → nén mạnh, giữ system prompt + task + 2 lượt gần nhất.
- **Nếu model local yếu:** hạ soft xuống 50% (~64K).

**Cơ chế nén ưu tiên: deterministic elision** — xóa thinking + bulk tool output, giữ nguyên user message + assistant text + tool-call stub. Tốn <1 giây. Tool output cũ lưu **nguyên văn trên disk**; agent gọi `recall` để đọc lại.

### 5.4. Khi nào nâng lên 256K

Chỉ nâng **lane Worker dài** lên 256K khi **một trong các điều kiện sau đúng**:

1. Task yêu cầu đọc **>3 file liên quan chặt chẽ** trong cùng một logic.
2. Worker cần **giữ toàn bộ call graph 2-hop** để quyết định sửa đúng chỗ.
3. Bạn đã **đo được** worker 128K thất bại vì **thiếu ngữ cảnh**, không phải vì context rot.

**Không nâng Router lên 256K.** Nếu Router cần 256K, nghĩa là Worker trả về quá nhiều chi tiết — siết `maxWorkerResultTokens` xuống ≤2000 token/worker.

### 5.5. Quota injection (dsh-context-engineering)

```yaml
injectionQuotas:
  skill: 4096
  docs: 2048
  tool_output: 10240
  worker_receipt: 2048
```

---

## 6. CÔ LẬP WORKER

### 6.1. Git worktree bắt buộc

Mỗi task implement/test chạy trong **git worktree riêng**, trên branch riêng. DSH cung cấp `enter_worktree({ name, from })`. Plugin `dsh-orchestrator` tự động tạo worktree cho mỗi write task và **không merge vào main nếu chưa được duyệt**.

**Lợi ích:**
- Worker A không thấy thay đổi của Worker B → context không bị nhiễm.
- Merge có kiểm soát: mỗi worktree là một đề xuất hoàn chỉnh.

### 6.2. Main branch không bao giờ bị chạm trực tiếp

Router và Worker **không có quyền** chạm main. Chỉ Merge Engine (code) chạm main, và chỉ khi verdict xanh.

---

## 7. MERGE ENGINE

### 7.1. Ba bước bắt buộc

1. **Trial merge** worktree vào main (hoặc integration branch).
2. **Chạy `verify_cmd`** của task trên cây đã gộp.
3. **Quyết định:** xanh → main moves; đỏ hoặc xung đột → `needs_human`.

**Không bao giờ merge nhiều branch cùng lúc.** Serial merge queue.

### 7.2. Vòng quyết định không có LLM

Merge Engine là **script deterministic**. Nó đọc receipt + verdict từ `.dsh-state/`, chạy verify, ghi verdict mới. **Không có LLM nào trong vòng quyết định merge.**

Xung đột ngữ nghĩa (từng nhánh xanh, gộp lại fail) → **`needs_human`**, không tự sửa bằng LLM.

### 7.3. Review gate

- **Deterministic checks (0 token):** author ≠ reviewer, diff chỉ chạm `owned_files`, `verify_cmd` exit 0.
- **LLM reviewer (nếu cần):** dùng `spawn`, context ≤24K, chỉ đọc diff + spec + file gốc trong scope. **Verdict không parse được → mặc định `REQUEST_CHANGES`.**

### 7.4. Verify cấp goal

Sau khi tất cả task xong, chạy **`goal_verify`** trên main. Chỉ khi `goal_verify` xanh thì goal mới được đánh dấu hoàn thành. **Không chỉ verify từng task.**

---

## 8. EVIDENCE LAYER: CHẤM CÔNG / HOÀN CÔNG / GHI CÔNG

### 8.1. Ba thành phần, một sổ cái

| Thành phần | Nội dung | Nơi lưu | Ai ghi |
|---|---|---|---|
| **Receipt (回执)** | Task ID, worker ID, backend, `owned_files`, diff summary, `verify_cmd` result, token/回合 ước tính | `.dsh-state/receipts/<task-id>.json` | Worker runtime (code) |
| **Ledger (账本)** | Token/回合 theo task, domain, lane | `.dsh-state/ledger.jsonl` | Task Store / accounting plugin |
| **Verdict (结案)** | `verified` / `needs_human`, reviewer verdict, author ≠ reviewer, ownership trail | `.dsh-state/verdicts/<task-id>.json` + `git log` | Merge Engine (code) |

### 8.2. Nguyên tắc: ledger nằm NGOÀI context window

Không nhét ledger vào `AGENTS.md` hoặc system prompt. Ledger chỉ được **truy vấn theo yêu cầu**: Router hỏi "task t3 đã verify chưa?" → đọc đúng `verdicts/t3.json` (vài chục token).

### 8.3. Không để LLM làm "supervisor chấm công"

Bằng chứng phải do **runtime sinh**, không do model tự khai. Supervisor LLM không đáng tin để phán xét completion — `verify_cmd` exit code mới đáng tin.

### 8.4. Receipt format tối thiểu

```json
{
  "task_id": "t1",
  "worker_id": "worker-7f3a",
  "backend": "spawn",
  "started_at": "2026-12-31T10:00:00Z",
  "finished_at": "2026-12-31T10:12:34Z",
  "owned_files_actual": ["src/auth/internal/token.ts", "src/auth/internal/refresh.ts"],
  "outside_scope_changes": [],
  "verify_cmd": "npm test -- auth/token auth/refresh",
  "verify_exit_code": 0,
  "tokens_estimated": 23456,
  "turns": 14,
  "model": "qwen2.5-coder-14b-q4",
  "fallback_used": false
}
```

Trường `outside_scope_changes` và `fallback_used` là **bắt buộc** — để phát hiện vi phạm scope và chi phí cloud ngoài ý muốn.

---

## 9. METRICS & OBSERVABILITY

### 9.1. Năm metric bắt buộc

| Metric | Cách đo | Ngưỡng cảnh báo |
|---|---|---|
| **Token/task** (theo lane) | Ledger | Worker ngắn >15K → spec chưa self-contained |
| **Tỷ lệ verify pass lần đầu** | `verdicts/` | <70% → spec hoặc verify_cmd yếu |
| **Tỷ lệ `needs_human`** | Ledger | >20% → task quá lớn hoặc xung đột ngữ nghĩa |
| **Tỷ lệ mở `internal/` ngoài scope** | Audit tool call | >10% → cấu trúc domain chưa đủ rõ |
| **Tỷ lệ tool call lặp lại** | Audit | Tăng dần → dấu hiệu context rot |

### 9.2. Ngân sách token toàn cục

Task Store theo dõi **tổng token đã dùng trong phiên**. Nếu vượt ngưỡng (ví dụ 80% ngân sách phiên) → **ngừng dispatch task mới**, báo người.

---

## 10. RETRY / ROLLBACK / ESCALATION

### 10.1. Retry

- **Cùng spec, cùng model, tối đa N lần** (mặc định N=2).
- Mỗi lần retry phải **ghi lý do fail** vào ledger.
- **Không retry vô hạn** — mỗi lần retry đốt token.
- Fail N lần → `needs_human`, giải phóng lock sau khi người xử lý.

### 10.2. Rollback

- Mỗi merge commit phải **có thể revert độc lập**.
- Nếu phát hiện lỗi ngữ nghĩa sau merge: `git revert` + ledger ghi rõ task nào gây lỗi.
- Không "sửa forward" bằng LLM khi chưa hiểu nguyên nhân.

### 10.3. Escalation

Khi nào escalate `needs_human`:
- Verify fail sau N lần retry.
- Merge conflict không tự giải quyết.
- Reviewer verdict không parse được sau 2 lần.
- Worker sửa file ngoài `owned_files` (vi phạm scope).
- Token vượt ngưỡng task.

Escalation phải **ghi đầy đủ vào ledger**: task nào, lý do gì, đã thử gì.

### 10.4. Fallback cloud

`dsh-local-ai` fallback cloud khi local timeout trước token đầu tiên. **Nhưng:** fallback phá vỡ tính deterministic của chi phí. Ledger phải ghi rõ `fallback_used: true` để không "ngạc nhiên" khi xem hóa đơn.

---

## 11. BẢO MẬT

- **`.dshignore`** loại trừ `.env`, `secrets/`, `*.pem`, `*.key` khỏi context.
- **Spec Linter** từ chối `owned_files` chạm `secrets/` hoặc `.dsh-state/`.
- **Không đưa secret vào `AGENTS.md`**, `architecture.json`, hay skill.
- **Log tool call** phải được **redact** trước khi ghi ledger nếu chứa secret.

---

## 12. VÒNG LẶP HỌC (ĐỊNH KỲ)

**Hàng tuần hoặc sau mỗi milestone**, người vận hành review ledger:

| Tín hiệu | Hành động |
|---|---|
| Domain có tỷ lệ `needs_human` cao | Tách nhỏ domain hoặc làm mỏng contract |
| Task có token/task bất thường | Viết lại spec hoặc thêm skill |
| Worker hay sửa file ngoài scope | Siết `owned_files` hoặc thêm ràng buộc vào `AGENTS.md` |
| Verify pass lần đầu thấp | Cải thiện `verify_cmd` hoặc acceptance criteria |
| Tool call lặp lại tăng | Kiểm tra context rot; hạ compaction threshold |

**Không có vòng lặp này, ledger chỉ là nghĩa địa dữ liệu.**

---

## 13. CHECKLIST THỰC THI CHO AGENT

Agent đọc và thực hiện tuần tự:

### 13.1. Router (đầu phiên)

1. Đọc `AGENTS.md` (≤60 dòng) và `architecture.json` (≤3K token).
2. Đọc task spec trong `specs/active/<goal-id>.yaml`.
3. **Chạy Spec Linter** — nếu fail, dừng, báo người.
4. Dispatch task theo thứ tự `deps`, kiểm tra lock trước khi dispatch.
5. Chỉ nhận **receipt tóm tắt** (≤2000 token/worker) từ Worker.
6. Không đọc `ledger.jsonl` trừ khi truy vấn cụ thể.

### 13.2. Worker (mỗi task)

1. Nhận task spec + `owned_files` + `context_budget`.
2. Chạy trong **worktree riêng** trên branch riêng.
3. Chỉ mở file trong `owned_files`; mở `index.ts` + `contracts.ts` của domain để hiểu interface nếu cần.
4. **Không mở `internal/` của domain khác.**
5. Sau mỗi tool output lớn: **deterministic elision** (xóa thinking + bulk output).
6. Khi cần chi tiết cũ: `recall` nguyên văn từ disk.
7. Kết thúc: **ghi receipt** vào `.dsh-state/receipts/<task-id>.json` với `outside_scope_changes` và `fallback_used`.

### 13.3. Reviewer (nếu được dispatch)

1. Dùng `spawn`, context ≤24K.
2. Chỉ đọc **diff + spec + file gốc trong scope**.
3. Verdict phải **parse được**; nếu không → `REQUEST_CHANGES`.
4. Không tự merge.

### 13.4. Merge Engine (code, không phải agent)

1. Trial merge worktree vào main.
2. Chạy `verify_cmd` trên cây đã gộp.
3. Ghi `verdicts/<task-id>.json`: `verified` hoặc `needs_human`.
4. Xanh → main moves, giải phóng lock.
5. Đỏ → `needs_human`, giữ lock, ghi lý do vào ledger.

### 13.5. Kết thúc goal

1. Sau khi tất cả task `verified`, chạy `goal_verify` trên main.
2. Xanh → goal hoàn thành.
3. Đỏ → `needs_human`, không đánh dấu goal xong.

---

## 14. BẢNG QUYẾT ĐỊNH NHANH

### 14.1. 128K vs 256K

| Tình huống | 128K mode | 256K mode |
|---|---|---|
| Task implement module mới, 1–2 file | ✅ Đủ | Không cần |
| Refactor xuyên 3 file cùng domain | ⚠️ Cần AST + call graph 2-hop | ✅ Nếu worker thực sự cần giữ call graph |
| Đọc toàn bộ thư mục để "hiểu context" | ❌ **Không bao giờ** | ❌ **Không bao giờ** |
| Router cần thêm ngữ cảnh từ worker | Siết `maxWorkerResultTokens` ≤2000 | Không nâng Router; siết summary |
| Worker timeout vì thiếu ngữ cảnh | Kiểm tra spec + call graph trước | Nâng worker dài lên 96–128K |

### 14.2. Subagent backend

| Tình huống | Backend |
|---|---|
| Task độc lập | `spawn` |
| Cần vài lượt gần nhất | `fork-lite` |
| Tiếp tục task gián đoạn | `continuable` |
| **Không bao giờ** | `fork` toàn bộ (trừ khi lịch sử cha ≤40K) |

### 14.3. Escalation

| Tín hiệu | Hành động |
|---|---|
| Verify fail N lần | `needs_human` |
| Merge conflict | `needs_human` |
| Reviewer verdict không parse | `REQUEST_CHANGES` |
| Worker sửa ngoài scope | `needs_human` |
| Token vượt ngưỡng task | `needs_human` |

---

## 15. THỨ TỰ TRIỂN KHAI (KHUYẾN NGHỊ)

Nếu chỉ làm được ba thứ trước, làm theo thứ tự:

1. **Spec Linter** (§3.2) — spec sai làm hỏng toàn bộ pipeline.
2. **Metrics tối thiểu** (§9.1) — không đo thì không biết có tối ưu thật không.
3. **Retry / Escalation / Rollback** (§10) — worker local sẽ fail, câu hỏi chỉ là khi nào.

Sau khi pipeline chạy ổn định: thêm **File Ownership Lock runtime** (§4.2), **vòng lặp học** (§12), **bảo mật** (§11).

---

## KẾT LUẬN

Hệ thống này không cần một "Super-agent thông minh tự chia việc". Nó cần **một hệ điều hành tác vụ deterministic**:

- **DSH** cung cấp Router/Worker, spawn/fork/fork-lite, worktree, routing local.
- **Code của bạn** cung cấp Spec Linter, File Lock, Merge Engine, Evidence Layer.
- **LLM local** chỉ phải làm đúng một việc trong một scope hẹp.

Khi đó, **128K trở thành đủ rộng** thay vì "gần đủ", và 256K là van xả có điều kiện — không phải mặc định.

**Tối ưu là quá trình đo — sửa — đo lại**, không phải một thiết kế trên giấy. Tài liệu này là **khung xương đúng**; phần thịt là các con số từ ledger của chính bạn.