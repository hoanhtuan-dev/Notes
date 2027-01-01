# Mô hình hoàn chỉnh: Go + TypeScript + agent-lsp

---

## I. Tổng quan mô hình

Mô hình này chia hệ thống thành **ba khối ngôn ngữ/runtime** với ranh giới rõ ràng:

```
┌─────────────────────────────────────────────────────────────────┐
│  KHỐI 1 · AGENT & EDITOR (TypeScript)                           │
│  - Agent runtime, workflow orchestration                        │
│  - MCP client                                                   │
│  - VSCode extension (editor bridge)                             │
└──────────────────────────┬──────────────────────────────────────┘
                           │  MCP stdio  |  WebSocket
┌──────────────────────────▼──────────────────────────────────────┐
│  KHỐI 2 · CODE INTELLIGENCE BACKEND (Go)                        │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Seam + Orchestrator + Compactor (tự xây)               │    │
│  │  - 4 operation đọc cố định                              │    │
│  │  - Context bundle, blast radius                         │    │
│  │  - Token budget, cache theo nội dung                    │    │
│  └───────────────────────┬─────────────────────────────────┘    │
│  ┌───────────────────────▼─────────────────────────────────┐    │
│  │  agent-lsp/pkg/lsp + pkg/session (thư viện)             │    │
│  │  - LSPClient, ServerManager                             │    │
│  │  - Speculative execution                                │    │
│  │  - SQLite cache, daemon broker                          │    │
│  └───────────────────────┬─────────────────────────────────┘    │
└──────────────────────────┼──────────────────────────────────────┘
                           │  LSP JSON-RPC (stdio)
┌──────────────────────────▼──────────────────────────────────────┐
│  KHỐI 3 · LANGUAGE SERVERS (process con, bên ngoài)             │
│  gopls · tsserver · pyright · rust-analyzer · jdtls ...         │
└─────────────────────────────────────────────────────────────────┘
```

**Ý tưởng cốt lõi:** TypeScript nói chuyện với **con người và agent**; Go nói chuyện với **language server và dữ liệu code**; agent-lsp cung cấp phần **hạ tầng LSP đã được kiểm chứng** để Go không phải tự xây lại từ đầu.

---

## II. Phân vai chi tiết

### Khối 1 · TypeScript — lớp tiêu thụ và tích hợp

| Thành phần | Vai trò | Vì sao TypeScript |
|---|---|---|
| **Agent runtime** | Điều phối LLM, quản lý conversation, gọi MCP tool | SDK agent framework (Anthropic, LangChain.js) chủ yếu bằng TypeScript |
| **MCP client** | Kết nối tới Go backend qua stdio | `@modelcontextprotocol/sdk` là SDK Tier 1 |
| **VSCode extension** | Lấy `documentSymbol`, `diagnostics`, `selection`; gửi context | Cùng ngôn ngữ với VSCode API, hệ sinh thái LSP phong phú nhất |
| **Workflow / skills** | Chuỗi `impact → preview → apply → verify` | Thay đổi nhanh, cần hệ sinh thái npm |

**TypeScript không làm:** LSP pool, symbol index, compactor, xử lý file watcher, quản lý process language server.

**Điểm mấu chốt:** TypeScript là **client mỏng**. Nó không giữ state bền vững, không quản lý process, không quyết định chiến lược nén token. Mọi thứ nặng nằm ở Go.

### Khối 2 · Go — lõi code intelligence

| Thành phần | Vai trò | Vì sao Go |
|---|---|---|
| **Seam với model** (tự xây) | 4 operation đọc cố định: definition, references, implementation, hover | Hợp đồng với model phải do bạn kiểm soát |
| **Query Orchestrator** (tự xây) | Gộp truy vấn, gọi agent-lsp, trả bundle | Logic quyết định giá trị token |
| **Token Compactor** (tự xây) | GCF, cache theo nội dung, cắt tỉa dead code | Phụ thuộc schema index riêng |
| **Context Bundle Builder** (tự xây) | Callers, callees, blast radius trong một call | Gắn với schema `edges` của bạn |
| **MCP Server** (`go-sdk`) | Phơi bày tool qua MCP protocol | SDK chính thức Tier 1 |
| **LSP Client** (agent-lsp `pkg/lsp`) | Spawn, JSON-RPC, quản lý vòng đời server | Đã được kiểm chứng, tránh bug concurrency |
| **Speculative Engine** (agent-lsp `pkg/session`) | Simulate-before-apply | Workflow preview có sẵn |
| **SQLite Cache** (agent-lsp) | Cache reference keyed theo content hash | Không phải tự xây lại |

**Go làm tất cả những gì chạy thường trực, cần đồng thời cao, cần cold-start thấp.**

### Khối 3 · Language Servers — tài nguyên ngoài

Không do bạn viết. Go backend quản lý vòng đời của chúng thông qua agent-lsp:
- `gopls` cho Go
- `tsserver` cho TypeScript/JavaScript
- `pyright` cho Python
- `rust-analyzer` cho Rust
- `jdtls` cho Java
- … (agent-lsp hỗ trợ 33 ngôn ngữ đã qua CI)

---

## III. Vai trò chính xác của agent-lsp

agent-lsp xuất hiện trong mô hình ở **một trong hai dạng**, và cần quyết định rõ dùng dạng nào:

### Dạng A · Thư viện Go (khuyến nghị)

```
Go backend (binary của bạn)
├── Seam + Orchestrator + Compactor  ← bạn viết
├── MCP Server                        ← bạn viết (go-sdk)
└── agent-lsp/pkg/lsp                 ← thư viện
    └── agent-lsp/pkg/session         ← thư viện (nếu cần speculative)
```

**Đặc điểm:**
- Import `pkg/lsp` và `pkg/types`; optionally `pkg/session`.
- agent-lsp cung cấp `LSPClient`, `ServerManager`, `ClientResolver`, cache SQLite, daemon broker, file watcher.
- Bạn tự xây seam, orchestrator, compactor, context bundle — phần quyết định giá trị token.
- Schema tool với model do **bạn kiểm soát hoàn toàn**.

**Khi nào chọn:** Bạn muốn xây lõi riêng, kiểm soát schema, nhưng không muốn viết lại LSP client.

### Dạng B · MCP server độc lập

```
Agent (TypeScript)
    │ MCP stdio
    ▼
agent-lsp binary (Go)          ← chạy như process riêng
    ├── 66 tool có sẵn
    ├── GCF compaction có sẵn
    └── LSP client + cache
```

**Đặc điểm:**
- Agent kết nối trực tiếp tới agent-lsp như một MCP server.
- Không cần viết Go backend riêng — chỉ cần TypeScript agent.
- Nhận đủ 66 tool có sẵn (blast_radius, safe_apply_edit, context bundle…).
- Schema tool do agent-lsp quyết định.

**Khi nào chọn:** Bạn muốn đi nhanh, chấp nhận schema có sẵn, không cần kiểm soát từng tool.

### So sánh

| Tiêu chí | Dạng A · Thư viện | Dạng B · MCP server |
|---|---|---|
| Kiểm soát schema tool | **Hoàn toàn** | Hạn chế |
| Công sức xây | Trung bình | Thấp |
| Rủi ro API breaking change | Có (pin version) | Thấp |
| Tùy biến compactor / context bundle | **Có** | Không |
| Tận dụng 66 tool có sẵn | Một phần | **Đầy đủ** |
| Phù hợp với kiến trúc "seam hẹp" | **Có** | Không hoàn toàn |

**Khuyến nghị:** Bắt đầu bằng **Dạng B** để đi nhanh và học cách agent dùng LSP thực tế. Khi đã hiểu rõ workflow và muốn tối ưu sâu (compactor riêng, schema 4 operation, context bundle theo domain), chuyển sang **Dạng A**.

---

## IV. Các đường giao tiếp

### 4.1. Agent ↔ Backend: MCP qua stdio

```
TypeScript agent  ──stdin/stdout──►  Go MCP server
```

- Transport đơn giản, không cần port, không cần auth.
- Một process agent ↔ một process backend.
- Agent khởi động backend bằng `StdioClientTransport`.
- Schema tool khớp giữa hai phía; validate ở cả hai.

### 4.2. Editor ↔ Backend: WebSocket

```
VSCode extension (TS)  ──WebSocket──►  Go backend
Neovim plugin (Lua)    ──WebSocket──►  Go backend
```

- Editor kết nối thường trực, có thể reconnect.
- Dữ liệu là JSON thuần (không cần `Content-Length` framing).
- Go backend dùng `lspbridge`-style relay nếu cần chuyển tiếp LSP traffic.
- Editor chỉ gửi **ngữ cảnh** (file, cursor, selection, diagnostics) — không gửi request LSP trực tiếp.

### 4.3. Backend ↔ Language Server: LSP qua stdio

```
Go backend  ──LSP JSON-RPC (stdio)──►  gopls / tsserver / pyright / …
```

- Do agent-lsp `pkg/lsp` đảm nhận hoàn toàn.
- Bạn không cần biết chi tiết framing, request correlation, server-initiated request.
- agent-lsp quản lý vòng đời: spawn, health-check, restart, shutdown.

### 4.4. Khi nào cần gRPC

Chỉ khi cần **streaming hai chiều với độ trễ thấp** giữa Go backend và TypeScript agent — ví dụ nếu agent cần nhận update liên tục từ backend (progress của long-running index). Với use case thông thường, MCP stdio là đủ.

---

## V. Luồng dữ liệu điển hình

### Task: "Sửa lỗi xử lý token trong module auth"

```
┌─ TypeScript Agent ─────────────────────────────────────────────┐
│ 1. Nhận task từ người dùng                                     │
│ 2. Gọi MCP tool: semantic_search("token auth")                 │
│ 3. Gọi MCP tool: lsp_context_bundle(symbol_id, depth=2)        │
│ 4. Đọc source của 2–3 file thực sự cần                         │
│ 5. gọi MCP tool: safe_apply_edit (preview)                     │
│ 6. Đọc diagnostic delta, quyết định commit hay discard         │
└─────────────────────────┬──────────────────────────────────────┘
                          │ MCP stdio
┌─ Go Backend ────────────▼──────────────────────────────────────┐
│ 2a. semantic_search → symbol index (SQLite) → ranked symbols   │
│ 3a. context_bundle → gọi agent-lsp pkg/lsp:                    │
│     - GetDefinition / GetReferences / GetCallHierarchy         │
│     - agent-lsp trả về Location[]                              │
│     - Orchestrator gộp thành bundle: signature + callers +     │
│       callees + blast_radius_size                              │
│     - Compactor nén theo ngân sách, cache theo content hash    │
│ 5a. safe_apply_edit → agent-lsp pkg/session:                   │
│     - ApplyEdit trong bộ nhớ                                   │
│     - Evaluate diagnostic delta                                │
│     - Trả về NetDelta cho agent quyết định                     │
└─────────────────────────┬──────────────────────────────────────┘
                          │ LSP JSON-RPC
┌─ gopls / tsserver ──────▼──────────────────────────────────────┐
│ Nhận request, trả về definition/references/diagnostics         │
└────────────────────────────────────────────────────────────────┘
```

**Điểm mấu chốt:** Agent chỉ gọi **5–6 tool call** cho một task thay vì 20+ grep/read. Mỗi tool call đã được gộp sẵn ở Go backend, nén sẵn theo ngân sách, cache sẵn nếu có thể.

---

## VI. Những gì tự xây và những gì nhúng

| Thành phần | Tự xây | Nhúng | Lý do |
|---|---|---|---|
| **Seam với model** | ✅ | | Hợp đồng phải do bạn kiểm soát |
| **Token Compactor** | ✅ | | Phụ thuộc schema index và workflow riêng |
| **Context Bundle Builder** | ✅ | | Gắn với schema `edges` của bạn |
| **Blast Radius / Dead-code pruning** | ✅ | | Logic graph trên index riêng |
| **MCP Server** | | ✅ `go-sdk` | SDK chính thức, protocol đầy đủ |
| **MCP Client** | | ✅ `@modelcontextprotocol/sdk` | SDK chính thức |
| **LSP Client** | | ✅ `agent-lsp/pkg/lsp` | Đã được kiểm chứng, tránh bug concurrency |
| **Speculative Engine** | | ✅ `agent-lsp/pkg/session` | Workflow preview có sẵn |
| **SQLite Cache** | | ✅ `agent-lsp` | Cache reference theo content hash |
| **Symbol Index** | Một phần | Một phần | Schema riêng, dùng `database/sql` + SQLite driver |
| **Tree-sitter fallback** | Một phần | ✅ `go-tree-sitter` | Grammar đã có sẵn |
| **Editor Bridge** | ✅ VSCode extension | | Cần tích hợp context cụ thể |
| **Workflow / Skills** | ✅ | | Chính sách, không phải giao thức |

**Nguyên tắc:** tự xây **chính sách** (quyết định giá trị token, schema model); nhúng **giao thức và hạ tầng** (JSON-RPC, MCP, LSP client, cache).

---

## VII. Mô hình triển khai

### 7.1. Cấu trúc repo đề xuất

```
agent-harness/
├── go/                              # Khối Go backend
│   ├── cmd/
│   │   └── harness-mcp/             # Entry point MCP server
│   ├── internal/
│   │   ├── seam/                    # 4 operation đọc cố định
│   │   ├── orchestrator/            # Query orchestration
│   │   ├── compactor/               # Token compactor (GCF, cache)
│   │   ├── bundle/                  # Context bundle, blast radius
│   │   ├── index/                   # Symbol index (SQLite)
│   │   ├── tools/                   # MCP tool definitions (go-sdk)
│   │   └── lspadapter/              # Wrapper mỏng quanh agent-lsp
│   └── go.mod                       # pin agent-lsp version
├── ts/                              # Khối TypeScript
│   ├── agent/                       # Agent runtime
│   ├── mcp-client/                  # MCP client wrapper
│   ├── vscode-ext/                  # VSCode extension
│   └── package.json
└── docs/
    ├── architecture.md
    ├── seam-contract.md             # Hợp đồng với model
    └── benchmarks.md                # Trước/sau
```

### 7.2. Wrapper mỏng quanh agent-lsp

**Quan trọng:** đừng import `agent-lsp/pkg/lsp` trực tiếp ở khắp nơi trong codebase. Thay vào đó, tạo `internal/lspadapter` định nghĩa interface riêng của bạn:

```
type LspClient interface {
    Definition(ctx, path, pos) ([]Location, error)
    References(ctx, path, pos) ([]Location, error)
    Implementation(ctx, path, pos) ([]Location, error)
    Hover(ctx, path, pos) (string, error)
    Close(ctx) error
}
```

`agent-lsp/pkg/lsp` triển khai interface này. Lợi ích:
- Nếu agent-lsp có breaking change trong `pkg/`, chỉ sửa một chỗ.
- Nếu sau này muốn thay bằng implementation khác (tự viết, hoặc `pygls` qua bridge), không phải sửa toàn codebase.
- Test dễ hơn — mock interface là xong.

### 7.3. Pin version và theo dõi changelog

agent-lsp ở v0.30.x, release liên tục, `pkg/` là re-export layer của `internal/`. Trong `go.mod`:

```
require github.com/blackwell-systems/agent-lsp v0.30.1
```

Khi nâng cấp, đọc changelog và chạy lại benchmark trước/sau — vì thay đổi nhỏ trong LSP client có thể ảnh hưởng hành vi của agent (ví dụ thay đổi thứ tự trả về Location có thể làm agent chọn sai file).

### 7.4. Binary duy nhất, không runtime cho backend

Go backend biên dịch thành **một binary tĩnh** (dùng `modernc.org/sqlite` thay vì driver cgo). Triển khai trên Linux chỉ cần:

```
./harness-mcp --workspace /path/to/project
```

TypeScript agent kết nối qua stdio. Không cần cài Node cho backend, không cần Docker, không cần quản lý runtime.

---

## VIII. Mô hình phát triển

### 8.1. Giai đoạn 0 — PoC với Dạng B (agent-lsp MCP server độc lập)

- Chạy agent-lsp như một MCP server độc lập.
- Viết TypeScript agent kết nối tới nó.
- Đo baseline: token, tool call, wall-clock trên 10–20 task thực tế.
- **Mục tiêu:** hiểu agent thực sự dùng tool nào, workflow nào hiệu quả, workflow nào lãng phí.

### 8.2. Giai đoạn 1 — Chuyển sang Dạng A (thư viện Go)

- Dựng Go backend mới với `agent-lsp/pkg/lsp` làm LSP client.
- Seam 4 operation đọc cố định.
- MCP server với `go-sdk`.
- TypeScript agent chuyển từ agent-lsp MCP server sang backend của bạn.
- **Mục tiêu:** kiểm soát schema tool, bắt đầu tối ưu token.

### 8.3. Giai đoạn 2 — Compactor và Context Bundle

- Xây compactor (GCF, cache theo content hash).
- Xây context bundle (callers + callees + blast radius trong một call).
- Dead-code pruning.
- **Mục tiêu:** giảm mạnh token và số tool call so với giai đoạn 1.

### 8.4. Giai đoạn 3 — Speculative Engine và VSCode Extension

- Dùng `agent-lsp/pkg/session` cho speculative editing.
- Xây VSCode extension kết nối qua WebSocket.
- Thêm semantic index (tuỳ chọn).
- **Mục tiêu:** workflow `impact → preview → apply → verify` hoàn chỉnh; tích hợp editor mượt.

### 8.5. Giai đoạn 4 — Đo lường và tối ưu liên tục

- Benchmark trước/sau trên cùng bộ task.
- Log `tokens_in/out`, `tool_calls`, `wall_time`, `cache_hit_rate`, `fallback_rate`, `lsp_selection_rate`.
- Điều chỉnh prompt guidance cho tool dựa trên số liệu (agent chọn LSP hay grep? vì sao?).
- **Mục tiêu:** mỗi cải tiến đều có số liệu chứng minh.

---

## IX. Nguyên tắc xuyên suốt mô hình

### 9.1. Phân tầng rõ ràng
TypeScript không nói chuyện với language server. Go không nói chuyện với LLM. Editor không giữ state bền vững.

### 9.2. Một chiều phụ thuộc
```
TypeScript agent  →  Go backend  →  agent-lsp  →  language server
```
Không có phụ thuộc ngược. Nếu cần luồng ngược (ví dụ language server push diagnostic), nó đi qua `agent-lsp` → Go backend → MCP notification → TypeScript agent.

### 9.3. Hợp đồng hẹp với model
Seam chỉ phơi ra 4 operation đọc cố định. Không escape JSON-RPC. Schema ổn định qua các phiên bản backend.

### 9.4. Chính sách tự xây, giao thức nhúng
Seam, compactor, context bundle, workflow — tự xây. JSON-RPC, MCP, LSP client, SQLite, tree-sitter — nhúng.

### 9.5. Wrapper mỏng quanh agent-lsp
Không import trực tiếp `agent-lsp/pkg/lsp` khắp codebase. Luôn đi qua `internal/lspadapter` với interface riêng.

### 9.6. Pin version, đo trước/sau khi nâng cấp
agent-lsp đang tiến hoá nhanh. Mỗi lần nâng cấp phải có benchmark chứng minh không làm giảm chất lượng.

### 9.7. Thất bại mềm
Language server crash → agent-lsp restart. LSP chưa index xong → fallback tree-sitter. Cache thiếu → query trực tiếp. Backend chết → TypeScript agent báo lỗi rõ ràng, không treo.

### 9.8. Binary tĩnh, không runtime cho backend
Go backend là một binary duy nhất. Triển khai trên Linux chỉ cần copy file và chạy.

---

## X. Bảng tóm tắt toàn mô hình

| Khía cạnh | Quyết định |
|---|---|
| **Ngôn ngữ lõi** | Go (một binary duy nhất) |
| **Ngôn ngữ tích hợp** | TypeScript (agent, MCP client, VSCode extension) |
| **Thư viện LSP** | `agent-lsp/pkg/lsp` (Dạng A) hoặc agent-lsp MCP server (Dạng B) |
| **MCP Server** | Go, dùng `github.com/modelcontextprotocol/go-sdk` |
| **MCP Client** | TypeScript, dùng `@modelcontextprotocol/sdk` |
| **Transport Agent ↔ Backend** | MCP stdio |
| **Transport Editor ↔ Backend** | WebSocket |
| **Transport Backend ↔ LSP** | LSP JSON-RPC stdio (do agent-lsp xử lý) |
| **Schema tool với model** | 4 operation đọc cố định (seam tự xây) |
| **Tối ưu token** | Compactor tự xây + cache agent-lsp |
| **Speculative editing** | `agent-lsp/pkg/session` |
| **Triển khai Linux** | Binary tĩnh, không cần Node runtime cho backend |
| **Giai đoạn đầu** | Dạng B (đi nhanh, học workflow) |
| **Giai đoạn sau** | Dạng A (kiểm soát schema, tối ưu token sâu) |
| **Wrapper bắt buộc** | `internal/lspadapter` với interface riêng |
| **Pin version** | `agent-lsp v0.30.1` trong `go.mod` |
| **Đo lường** | Token, tool call, wall-clock, cache hit, fallback rate |

---

## XI. Tóm tắt tư tưởng

Mô hình Go + TypeScript + agent-lsp giải quyết đúng bài toán đã đặt ra ở đầu: **đưa code intelligence đến cho agent qua một hợp đồng hẹp, đồng thời tối ưu token và thời gian phía sau hợp đồng đó**, mà không phải viết lại những thứ đã có người làm tốt.

- **TypeScript** đảm nhận phần giao tiếp với con người và agent — nơi hệ sinh thái SDK phong phú nhất và tốc độ phát triển quan trọng hơn hiệu năng thô.
- **Go** đảm nhận phần chạy thường trực — LSP pool, symbol index, compactor, MCP server — nơi hiệu năng, cold-start thấp và quản lý đồng thời là yếu tố quyết định.
- **agent-lsp** cung cấp hạ tầng LSP đã được kiểm chứng — LSP client, speculative engine, SQLite cache, daemon broker — để Go không phải viết lại từ đầu và không mắc phải những bug concurrency mà bất kỳ ai viết LSP client cũng gặp.
- **Seam, compactor, context bundle, workflow** vẫn do bạn tự xây — vì đó là nơi tạo ra giá trị khác biệt và là hợp đồng với model.

Kết quả là một hệ thống **vừa nhanh vừa kiểm soát được**, triển khai gọn trên Linux, mở rộng đa ngôn ngữ bằng cách đăng ký provider, và mỗi cải tiến đều có số liệu chứng minh giá trị token và thời gian.