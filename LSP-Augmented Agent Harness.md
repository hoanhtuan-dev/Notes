# Tinh chỉnh & Nâng cấp — LSP-Augmented Agent Harness (và biến thể Document Intelligence)

Dưới đây là kết quả đọc, tinh chỉnh, nâng cấp tài liệu của bạn và bổ sung toàn bộ cấu trúc dự án + hướng dẫn cho agent khác triển khai.

---

## PHẦN A — CÁC NÂNG CẤP CHÍNH (tóm tắt thay đổi so với bản gốc)

| # | Vấn đề trong bản gốc | Nâng cấp |
|---|---|---|
| 1 | Có lỗi chính tả ("số liệou"), thiếu định nghĩa thuật ngữ ("GCF") | Sửa lỗi; định nghĩa rõ **GCF** = *Grouped Compact Format* (định dạng nén 1 dòng/mục, xem §A.4) |
| 2 | "4 operation đọc cố định" không có JSON schema | Bổ sung **hợp đồng chi tiết** (request/response/error) cho từng operation |
| 3 | Chưa có **data model** cho Symbol Index và Document Index | Bổ sung **SQLite schema** cụ thể |
| 4 | "Graceful Degradation" mô tả bằng lời, chưa có ma trận | Bổ sung **Fallback Matrix** (lỗi nào → fallback nào) |
| 5 | Chưa có **config schema** | Bổ sung `harness.yaml` với đầy đủ field |
| 6 | Chưa có **observability spec** | Bổ sung metrics + log format + benchmark protocol |
| 7 | Chưa có **test strategy** | Bổ sung unit/integration/e2e/benchmark checklist |
| 8 | Chưa có **ADRs** | Bổ sung nơi ghi quyết định kiến trúc |
| 9 | "Dạng A vs Dạng B" thiếu tiêu chí chuyển đổi cụ thể | Bổ sung **gate criteria** để chuyển phase |
| 10 | Chưa có **AGENTS.md** để agent khác onboard | Bổ sung template hoàn chỉnh |
| 11 | Document Intelligence: "claim–evidence" chưa có schema | Bổ sung schema cho navigation tree + claim leaf |
| 12 | Chưa có **chiến lược versioning** cho schema tool | Bổ sung: schema versioned qua `seam_version` + migration policy |

---

## PHẦN B — HỢP ĐỒNG CHI TIẾT (Seam Contract)

### B.1. Seam versioning
- Mỗi response có field `seam_version: "1.0"`.
- Breaking change → bump major, giữ endpoint cũ song song 2 phiên bản.
- Model prompt ghi rõ `seam_version` — không phụ thuộc backend version.

### B.2. Operation 1 — `lsp_definition`

**Request**
```json
{ "path": "src/auth/token.ts", "line": 42, "character": 10, "workspace_root": "/repo" }
```

**Response**
```json
{
  "seam_version": "1.0",
  "symbol": { "name": "verifyToken", "kind": "function", "signature": "verifyToken(tok: string): Claims" },
  "locations": [ { "path": "src/auth/token.ts", "range": { "start": {"line":12,"character":0}, "end": {"line":48,"character":1} } } ],
  "cache": "hit" | "miss" | "stale",
  "compacted": true,
  "token_count": 87
}
```

**Errors**: `OUT_OF_WORKSPACE`, `SYMBOL_NOT_FOUND`, `LSP_UNAVAILABLE`, `FILE_UNINDEXED`.

### B.3. Operation 2 — `lsp_references`
Giống definition nhưng `locations[]` có `is_definition`, `is_declaration`, `in_test: bool`.
Tham số thêm: `include_declaration: bool` (default true), `max_results: int` (default 200, cap 1000).

### B.4. Operation 3 — `lsp_implementation`
`locations[]` kèm `subtype: "implementation" | "override" | "subtype"`.

### B.5. Operation 4 — `lsp_hover`
```json
{ "seam_version": "1.0", "markdown": "…", "range": {…}, "token_count": 23 }
```
Hover text bị cắt theo `hover_max_tokens` (default 120).

### B.6. Operation 5 — `context_bundle` (composite — điểm nhấn tối ưu)
**Request**: `{ symbol_id, depth: 1|2, include_tests: bool, budget_tokens: int }`
**Response** (đã nén theo GCF):
```
symbol: verifyToken | fn | src/auth/token.ts:12
sig: verifyToken(tok: string): Claims
callers(4): login:88, middleware/auth:34, refresh:21, test/auth.test:15[test]
callees(2): parseJWT:5, isExpired:40
blast_radius: 7 files, 12 symbols, 2 tests | risk: MEDIUM
recent_changes: 3 commits (7d)
```
`token_count` là bắt buộc trong response.

### B.7. Operation 6 — `semantic_search` (tuỳ chọn, Tầng 3)
**Request**: `{ query, k: 10, filters: { path_glob, language, is_test } }`
**Response**: ranked list `{ symbol_id, path, score, snippet }`, snippet ≤ 20 tokens.

### B.8. Operation 7 — `safe_apply_edit` (speculative, dùng `pkg/session`)
**Request**: `{ edits: [{ path, range, new_text }] }`
**Response**: `{ applied: bool, preview_diff_hash, diagnostic_delta: {errors: -2, warnings: +1}, rolled_back: false }`.

### B.9. Ma trận fallback (Graceful Degradation)

| Trigger | Fallback tầng | Hành vi |
|---|---|---|
| LSP server chưa spawn xong | Tree-sitter parser | Trả lời từ AST tĩnh, `cache: "cold"`, `fallback: "tree-sitter"` |
| LSP crash / timeout 5s | Restart LSP (max 3×) | Nếu vẫn fail → tree-sitter |
| File chưa index | Tầng 2 index miss → gọi LSP on-demand | Đánh dấu `stale: true` |
| Symbol index DB corrupt | Rebuild incremental từ git | Trong lúc rebuild → fallback direct LSP |
| Workspace root không tồn tại | Reject request | Error `OUT_OF_WORKSPACE`, không spawn |
| Budget exceeded | Compactor force GCF + prune | Trả `compacted: true, truncated: true` |

### B.10. GCF — Grouped Compact Format (định nghĩa chính thức)
- **Mục đích**: thay JSON đầy đủ khi `token_count > budget`.
- **Định dạng**: 1 dòng = 1 mục; separator `|`; key:value; nhóm bằng `name(n):`.
- **Rule cắt tỉa**: (1) bỏ `is_declaration` của references nếu không phải call site; (2) bỏ reference trong test nếu `include_tests=false`; (3) bỏ dead symbol (in-degree = 0) khỏi caller list; (4) hover cắt ở câu đầu nếu quá `hover_max_tokens`.
- **Không nén** nếu tiết kiệm < 500 tokens (ngưỡng, xem nguyên tắc "tối ưu có ngưỡng").

---

## PHẦN C — DATA MODEL

### C.1. Symbol Index (SQLite)

```sql
PRAGMA journal_mode=WAL;
PRAGMA foreign_keys=ON;

CREATE TABLE files (
  id INTEGER PRIMARY KEY,
  path TEXT UNIQUE NOT NULL,
  content_hash TEXT NOT NULL,      -- sha256, cache key
  mtime INTEGER NOT NULL,
  size INTEGER NOT NULL,
  language TEXT,
  indexed_at INTEGER NOT NULL
);

CREATE TABLE symbols (
  id INTEGER PRIMARY KEY,
  file_id INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  qualified_name TEXT,
  kind TEXT NOT NULL,              -- fn, class, method, iface, var, ...
  signature TEXT,
  start_line INTEGER, end_line INTEGER,
  is_test INTEGER DEFAULT 0,
  summary TEXT                      -- LLM-generated, optional, ≤ 30 tokens
);
CREATE INDEX idx_symbols_name ON symbols(name);
CREATE INDEX idx_symbols_file ON symbols(file_id);

CREATE TABLE edges (
  src_symbol_id INTEGER NOT NULL REFERENCES symbols(id),
  dst_symbol_id INTEGER NOT NULL REFERENCES symbols(id),
  kind TEXT NOT NULL,              -- call, ref, impl, extends, imports
  file_id INTEGER NOT NULL,
  line INTEGER,
  PRIMARY KEY (src_symbol_id, dst_symbol_id, kind, line)
);
CREATE INDEX idx_edges_dst ON edges(dst_symbol_id, kind);
CREATE INDEX idx_edges_src ON edges(src_symbol_id, kind);

CREATE TABLE symbol_fts USING fts5(name, qualified_name, signature, summary);
```

**Incremental update**: file watcher → hash đổi → xoá edges có `file_id`, re-parse, re-insert. Không rebuild toàn bộ.

### C.2. Document Index (biến thể Document Intelligence)

```sql
CREATE TABLE documents (
  id INTEGER PRIMARY KEY,
  path TEXT UNIQUE, content_hash TEXT, format TEXT,  -- pdf|docx|md|html
  title TEXT, author TEXT, created_at INTEGER, language TEXT
);

CREATE TABLE sections (
  id INTEGER PRIMARY KEY, doc_id INTEGER REFERENCES documents(id),
  parent_id INTEGER,                -- heading tree
  ordinal INTEGER, heading TEXT, level INTEGER,
  start_byte INTEGER, end_byte INTEGER
);

CREATE TABLE chunks (
  id INTEGER PRIMARY KEY, section_id INTEGER REFERENCES sections(id),
  text TEXT, token_count INTEGER, content_hash TEXT
);

CREATE TABLE claims (          -- cho knowledge compilation
  id INTEGER PRIMARY KEY,
  text TEXT NOT NULL,            -- claim statement (LLM extracted)
  confidence REAL,               -- 0..1
  section_id INTEGER REFERENCES sections(id),
  normalized_hash TEXT UNIQUE    -- dedup
);

CREATE TABLE claim_evidence (  -- leaf của navigation tree
  claim_id INTEGER REFERENCES claims(id),
  chunk_id INTEGER REFERENCES chunks(id),
  excerpt_start INTEGER, excerpt_end INTEGER,
  PRIMARY KEY (claim_id, chunk_id)
);

CREATE TABLE doc_edges (
  src_doc_id INTEGER, dst_doc_id INTEGER,
  kind TEXT,                     -- cites, references, governs, supersedes
  evidence_chunk_id INTEGER,
  weight REAL
);
```

**Navigation tree** = `sections` tree + leaf claims; truy vấn agent nhận tree summary, rồi mở xuống `claim_evidence` khi cần.

---

## PHẦN D — CẤU TRÚC DỰ ÁN HOÀN CHỈNH

```
agent-harness/
├── AGENTS.md                          # ★ Onboarding cho agent khác (xem Phần E)
├── README.md
├── LICENSE
├── Makefile                           # build, test, bench, lint
├── .github/workflows/
│   ├── ci.yml                         # build + unit + integration
│   └── benchmark.yml                  # chạy bench trên PR, so trước/sau
├── docs/
│   ├── architecture.md                # từ tài liệu gốc (bản đã tinh chỉnh)
│   ├── seam-contract.md               # Phần B ở trên
│   ├── data-model.md                  # Phần C ở trên
│   ├── fallback-matrix.md             # B.9
│   ├── observability.md               # metrics, log, trace
│   ├── benchmark-protocol.md          # xem Phần F
│   ├── security.md                    # workspace scope, secrets
│   ├── adr/                           # Architecture Decision Records
│   │   ├── 0001-go-as-core.md
│   │   ├── 0002-agent-lsp-as-library.md
│   │   ├── 0003-seam-4-operations.md
│   │   └── 0004-gcf-compaction.md
│   └── workflows/
│       ├── impact-preview-apply-verify.md
│       └── document-qa-flow.md
│
├── go/                                # Khối Go backend
│   ├── go.mod                         # pin agent-lsp version
│   ├── go.sum
│   ├── cmd/
│   │   ├── harness-mcp/               # MCP server entry (stdio)
│   │   │   └── main.go
│   │   ├── harness-editor-relay/      # WebSocket relay cho editor
│   │   │   └── main.go
│   │   └── harness-bench/             # CLI chạy benchmark
│   │       └── main.go
│   ├── internal/
│   │   ├── config/                    # load harness.yaml, validate
│   │   ├── seam/                      # 4+1 operation, JSON schemas
│   │   ├── orchestrator/              # gộp query, cache, budget
│   │   ├── compactor/                 # GCF, pruning, budget
│   │   ├── bundle/                    # context_bundle builder
│   │   ├── blastradius/               # graph traversal
│   │   ├── index/                     # SQLite symbol index
│   │   │   ├── schema.sql
│   │   │   ├── migrate.go
│   │   │   └── queries.go
│   │   ├── lspadapter/                # ★ wrapper mỏng quanh agent-lsp
│   │   │   ├── adapter.go             # interface
│   │   │   └── agentlsp.go            # implementation dùng agent-lsp/pkg/lsp
│   │   ├── fallback/                  # tree-sitter fallback
│   │   ├── tools/                     # MCP tool defs (go-sdk)
│   │   ├── observability/             # metrics, logger, tracer
│   │   ├── watcher/                   # fsnotify file watcher
│   │   └── workspace/                 # workspace root, path guards
│   ├── testdata/                      # fixture repos cho integration test
│   └── internal/**/*_test.go
│
├── go-doc/                            # Biến thể Document Intelligence (cùng patterns)
│   ├── go.mod
│   ├── cmd/harness-doc-mcp/main.go
│   ├── internal/
│   │   ├── ingest/                    # pdf/docx/md/html → sections → chunks
│   │   ├── compile/                   # LLM enrichment → claims, navigation tree
│   │   ├── index/                     # SQLite (C.2)
│   │   ├── seam/                      # locate/retrieve/impact/provenance
│   │   ├── gate/                      # decision gate (deep-read hay không)
│   │   └── ...
│   └── ...
│
├── ts/                                # Khối TypeScript
│   ├── package.json
│   ├── tsconfig.json
│   ├── agent/                         # agent runtime
│   │   ├── src/index.ts
│   │   ├── src/workflows/
│   │   │   ├── impact-preview-apply-verify.ts
│   │   │   └── document-qa.ts
│   │   └── src/prompts/               # system prompt + tool guidance
│   ├── mcp-client/                    # wrapper @modelcontextprotocol/sdk
│   │   └── src/client.ts
│   ├── vscode-ext/                    # editor bridge
│   │   ├── src/extension.ts
│   │   └── src/contextSync.ts         # gửi cursor/selection/diagnostics qua WS
│   └── bench/                         # harness so sánh trước/sau
│       └── src/run.ts
│
├── benchmarks/
│   ├── tasks/                         # 20 task mẫu (code + doc)
│   │   ├── code-fix-token-auth/
│   │   ├── code-refactor-rename/
│   │   └── doc-policy-impact/
│   ├── baselines/                     # grep/read baseline scripts
│   └── results/                       # JSON output, versioned
│
├── scripts/
│   ├── bootstrap.sh                   # install go/ts deps, run migrate
│   ├── dev.sh                         # chạy MCP + agent ở local
│   └── seed-fixtures.sh
│
└── configs/
    ├── harness.code.yaml              # config mặc định cho code
    └── harness.doc.yaml               # config mặc định cho document
```

**Ghi chú:** `go/` và `go-doc/` tách module để có thể ship độc lập, nhưng **dùng chung** `internal/lspadapter`, `internal/compactor`, `internal/seam` — nên cân nhắc tách `go-shared/` hoặc dùng Go workspace (`go.work`). Chọn **Go workspace** để tránh publish module nội bộ.

---

## PHẦN E — `AGENTS.md` (đặt ở root — hướng dẫn cho agent khác)

```markdown
# AGENTS.md — Hướng dẫn cho coding agent

## Bối cảnh
Repo này xây một "LSP-Augmented Agent Harness": AI agent thao tác codebase
với độ chính xác language server, tối ưu token và số tool call.

Kiến trúc tổng quát: TS agent → Go backend (MCP stdio) → LSP servers.
Biến thể Document: TS agent → Go-doc backend → nguồn tài liệu.

## Nguyên tắc bất di bất dịch (ĐỌC TRƯỚC KHI SỬA)
1. Seam với model chỉ có 4 operation đọc cố định + context_bundle + safe_apply_edit.
   KHÔNG thêm operation trực tiếp, KHÔNG mở escape sang JSON-RPC tuỳ ý.
2. Mọi thay đổi schema phải cập nhật docs/seam-contract.md + bump seam_version.
3. Tầng nào làm việc nấy: giao thức không biết token, compactor không biết LSP,
   index không gọi LLM. Vi phạm là anti-pattern — từ chối.
4. Cache key = workspace_root + content_hash, KHÔNG dùng path/mtime alone.
5. Không import agent-lsp/pkg/lsp trực tiếp khắp codebase. Luôn qua
   internal/lspadapter (interface riêng). Nếu cần method mới, thêm vào interface.
6. Khi language server không sẵn sàng → fallback tree-sitter, không throw chặn.
   Xem docs/fallback-matrix.md — mọi lỗi phải có hành vi mô tả ở đó.
7. Mỗi thay đổi tối ưu token phải đi kèm benchmark trước/sau trong
   benchmarks/results/. Không có số liệu = không merge.
8. Process warm: LSP server giữ ấm giữa các session; không spawn/teardown
   trong hot path.

## Cấu trúc code
- `go/internal/seam`: 4 operation. Nếu phải sửa, cập nhật seam-contract.md.
- `go/internal/orchestrator`: gộp query, chọn tầng (index/LSP/semantic), cache.
- `go/internal/compactor`: GCF, pruning. Test: `compactor_test.go` là spec.
- `go/internal/lspadapter`: interface duy nhất nói chuyện với agent-lsp.
- `go/internal/index`: SQLite schema ở schema.sql. Migration ở migrate.go.
- `ts/agent`: prompt + workflow. Không đặt logic nghiệp vụ Go ở đây.
- `ts/vscode-ext`: chỉ gửi context, không làm code intelligence.

## Lệnh thường dùng
- `make build` — build cả go + ts
- `make test` — unit + integration
- `make bench` — benchmark 20 task, so sánh với benchmarks/results/latest.json
- `make lint` — go vet + staticcheck + tsc --noEmit
- `make dev` — chạy MCP server + agent local

## Definition of Done cho một thay đổi
- [ ] Code build (`make build`)
- [ ] Unit test pass (`make test`)
- [ ] Nếu chạm seam → cập nhật seam-contract.md + bump version
- [ ] Nếu chạm compactor/index → chạy `make bench`, ghi results/, cải thiện ≥ 0%
      (không regression > 5% token hoặc latency)
- [ ] Cập nhật ADR nếu có quyết định kiến trúc mới
- [ ] Không thêm dependency ngoài đã có trong go.mod/package.json nếu chưa
      hỏi maintainer

## Khi bắt đầu task mới
1. Đọc docs/architecture.md (10 phút) — hiểu 6 tầng.
2. Đọc docs/seam-contract.md — biết chính xác operation nào tồn tại.
3. Đọc docs/fallback-matrix.md — biết cách xử lý lỗi.
4. Chạy `make test` để xác nhận baseline xanh.
5. Task phức tạp → mở draft ADR trước khi code.

## Không được làm
- KHÔNG cho agent gọi JSON-RPC trực tiếp tới language server.
- KHÔNG trả JSON đầy đủ khi token_count > budget — phải GCF.
- KHÔNG cache theo path không có hash.
- KHÔNG tự viết LSP client — đã có agent-lsp.
- KHÔNG thêm tool mới vào MCP mà không có mục trong seam-contract.md.
- KHÔNG commit secrets, không hardcode workspace_root.
```

---

## PHẦN F — HƯỚNG DẪN TRIỂN KHAI THEO PHASE (để agent khác làm theo)

### Phase 0 — PoC với Dạng B (dự kiến 1–2 tuần)

**Mục tiêu**: hiểu workflow thực tế của agent trước khi xây lõi.

**Tasks**
- [ ] Cài `agent-lsp` binary, chạy như MCP server: `agent-lsp --mcp`.
- [ ] Viết `ts/agent/src/index.ts`: kết nối MCP stdio, đăng ký 5–6 tool mẫu (definition, references, context_bundle, safe_apply_edit).
- [ ] Tạo 10 task fixture trong `benchmarks/tasks/code-*`.
- [ ] Viết `benchmarks/baselines/grep-read.ts`: baseline thuần grep + read.
- [ ] Chạy `ts/bench` trên 10 task, log JSON: `{task_id, tokens_in, tokens_out, tool_calls, wall_ms, lsp_selected, cache_hits}`.
- [ ] Ghi `benchmarks/results/phase0.json`.

**Gate để sang Phase 1**
- Đã có ≥ 10 task chạy xong end-to-end.
- Biết rõ agent dùng tool nào thường xuyên, tool nào bỏ qua.
- Có baseline token/latency đo được.

### Phase 1 — Dạng A: Go backend riêng với `agent-lsp/pkg/lsp`

**Tasks**
- [ ] `go/internal/lspadapter`: interface `LspClient`, impl gọi `agent-lsp/pkg/lsp`. Unit test mock interface.
- [ ] `go/internal/config`: load `harness.code.yaml` (xem schema bên dưới).
- [ ] `go/internal/workspace`: guard path, chặn out-of-workspace.
- [ ] `go/internal/seam`: 4 operation đầu tiên (definition/references/impl/hover), JSON schema đúng Phần B.
- [ ] `go/internal/tools`: MCP server dùng `go-sdk`, expose 4 tool, mô tả tool có **guidance dẫn dắt agent chọn LSP thay vì grep**.
- [ ] `go/cmd/harness-mcp`: entry chạy stdio.
- [ ] `ts/agent`: chuyển MCP client trỏ sang binary Go.
- [ ] Chạy lại 10 task Phase 0, ghi `benchmarks/results/phase1.json`.

**Gate để sang Phase 2**
- Tất cả 4 operation trả lời đúng trong integration test (dùng `testdata/go-mini-repo`).
- Không regression token > 5% so với Phase 0.
- `lsp_selected_rate` ≥ 0.5 (agent thực sự chọn LSP thay vì grep).

### Phase 2 — Compactor + Context Bundle

**Tasks**
- [ ] `go/internal/index`: SQLite schema C.1 + migrate + incremental update (watcher).
- [ ] `go/internal/orchestrator`: gộp 4 operation + query index, trả combined.
- [ ] `go/internal/bundle`: context_bundle builder (callers, callees, blast radius).
- [ ] `go/internal/compactor`: GCF, pruning dead-code, budget enforcement.
- [ ] `go/internal/fallback`: tree-sitter fallback cho 3 ngôn ngữ đầu (Go/TS/Python).
- [ ] `go/internal/seam`: thêm operation 5 `context_bundle`, operation 7 `safe_apply_edit` (dùng `pkg/session`).
- [ ] Benchmark: kỳ vọng token giảm ≥ 3× so với Phase 1, tool_calls giảm ≥ 2×.

**Gate để sang Phase 3**
- Token giảm ≥ 3× so với baseline grep/read trên 20 task.
- `cache_hit_rate` ≥ 0.3 trong session nhiều file.
- Fallback hoạt động: tắt LSP → vẫn trả lời qua tree-sitter.

### Phase 3 — Speculative + Editor Bridge

**Tasks**
- [ ] `go/internal/seam`: `safe_apply_edit` trả `diagnostic_delta` đầy đủ.
- [ ] `go/cmd/harness-editor-relay`: WebSocket relay, nhận context từ editor.
- [ ] `ts/vscode-ext`: gửi cursor/selection/diagnostics mỗi lần đổi.
- [ ] `ts/agent/src/workflows/impact-preview-apply-verify.ts`: workflow chuẩn.
- [ ] Benchmark workflow mới, ghi `phase3.json`.

### Phase 4 — Document Intelligence (biến thể)

**Tasks**
- [ ] Fork cấu trúc Go sang `go-doc/`, giữ patterns compactor/seam.
- [ ] `go-doc/internal/ingest`: PDF (pdftotext), DOCX (mammoth-like), MD, HTML → sections → chunks.
- [ ] `go-doc/internal/compile`: LLM enrich → claims + claim_evidence (navigation tree).
- [ ] `go-doc/internal/seam`: `locate`, `retrieve`, `impact`, `provenance`, `metadata`, `context_pack`.
- [ ] `go-doc/internal/gate`: decision gate — nếu claim không có evidence đủ → từ chối deep read, trả tree summary.
- [ ] Benchmark trên 10 task document (policy impact, provenance trace, QA).
- [ ] Kỳ vọng: token giảm ≥ 30% so với đọc toàn bộ; latency ≤ 40% (tương đương 140s → ≤ 56s).

---

## PHẦN G — CONFIG SCHEMA (`harness.code.yaml`)

```yaml
seam_version: "1.0"
workspace:
  root: "${HARNESS_WORKSPACE:-.}"
  deny_globs: ["**/node_modules/**", "**/.git/**", "**/dist/**"]
lsp:
  servers:
    go:     { cmd: ["gopls"],         init_timeout_ms: 30000 }
    ts:     { cmd: ["typescript-language-server", "--stdio"], init_timeout_ms: 20000 }
    python: { cmd: ["pyright-langserver", "--stdio"],         init_timeout_ms: 20000 }
  warm_pool_size: 1
  crash_restart_max: 3
  request_timeout_ms: 5000
index:
  db_path: "${XDG_CACHE_HOME:-~/.cache}/harness/index.sqlite"
  incremental: true
  rebuild_on_schema_change: true
compactor:
  budget_tokens_default: 4000
  budget_tokens_hard_cap: 16000
  min_savings_to_compact: 500
  prune_dead_symbols: true
  exclude_tests_in_blast_radius: true
cache:
  enabled: true
  key: "content_hash"        # KHÔNG đổi sang "path"
  ttl_seconds: null          # null = sống cùng content_hash
  max_entries: 50000
observability:
  metrics_addr: "127.0.0.1:9090"     # Prometheus /metrics
  log_level: "info"
  log_format: "json"
  trace_sample_rate: 0.1
fallback:
  on_lsp_timeout: "tree-sitter"
  on_index_miss: "on-demand-lsp"
  on_crash: "restart-then-tree-sitter"
security:
  reject_out_of_workspace: true
  redact_hover_secrets: true
  max_hover_tokens: 120
```

---

## PHẦN H — OBSERVABILITY SPEC

### Metrics (Prometheus naming)
- `harness_tokens_in_total{op, workspace}`
- `harness_tokens_out_total{op, workspace, compacted}`
- `harness_tool_calls_total{tool, lsp_selected}`
- `harness_wall_ms_bucket{workflow}`
- `harness_cache_hits_total{tier}` / `harness_cache_misses_total{tier}` (tier = lsp|index|hover)
- `harness_fallback_total{reason}` (reason = lsp_timeout|crash|index_miss|unindexed_file)
- `harness_lsp_server_state{language}` (1=healthy, 0=down)

### Log format (JSON)
```json
{ "ts": "…", "level": "info", "op": "lsp_references", "workspace_hash": "ab12",
  "symbol": "verifyToken", "result_count": 7, "cache": "hit",
  "token_count": 87, "compacted": false, "fallback": null, "duration_ms": 12 }
```

### Benchmark protocol (cho `docs/benchmark-protocol.md`)
1. Task set cố định: 20 task trong `benchmarks/tasks/` (10 code + 10 doc).
2. Mỗi task chạy 3 lần, lấy median.
3. Baseline: `benchmarks/baselines/grep-read.ts` — thuần `grep -rn` + đọc file.
4. So sánh: token_in, token_out, tool_calls, wall_ms.
5. Output JSON có schema cố định → vào `benchmarks/results/<phase>.json`.
6. Regression gate: từ chối merge nếu (a) token tăng > 5%, hoặc (b) tool_calls tăng > 5%, hoặc (c) wall_ms tăng > 10%, trừ khi có lý do ghi trong ADR.

---

## PHẦN I — CHECKLIST CHO AGENT KHÁC KHI ĐƯỢC GIAO BUILD

Khi một agent khác nhận task "xây app", nó cần làm đúng thứ tự này:

1. **Đọc** `AGENTS.md` (root) → hiểu 8 nguyên tắc bất di bất dịch.
2. **Đọc** `docs/architecture.md` → hiểu 6 tầng.
3. **Đọc** `docs/seam-contract.md` → biết chính xác 4 operation + 3 composite.
4. **Đọc** `docs/fallback-matrix.md` → biết hành vi mọi loại lỗi.
5. **Chạy** `make bootstrap && make test` → xác nhận baseline xanh.
6. **Xác định phase** từ tài liệu này (Phần F) → chỉ làm task trong phase hiện tại, không vượt phase.
7. **Trước khi thêm bất cứ gì vào `internal/seam`**: viết ADR draft, cập nhật `seam-contract.md`, bump `seam_version`.
8. **Sau mỗi task**: chạy `make bench`, ghi vào `benchmarks/results/<phase>.json`, so với `latest.json`.
9. **Trước khi báo done**: chạy `make lint && make test`, đảm bảo Definition of Done trong AGENTS.md được tick đủ.
10. **Không được**: viết LSP client mới, import agent-lsp ngoài `internal/lspadapter`, thêm dependency chưa được duyệt, thay đổi cache key từ content_hash sang path.

---

## PHẦN J — CÁC QUYẾT ĐỊNH KIẾN TRÚC CẦN GHI ADR

Những quyết định đã có trong tài liệu gốc nhưng chưa có ADR — agent khác nên tạo ngay khi bắt đầu:

- `0001-go-as-core.md`: Vì sao Go cho backend (binary tĩnh, concurrency, cold-start).
- `0002-agent-lsp-as-library.md`: Vì sao Dạng A (thư viện) thay vì Dạng B sau Phase 0.
- `0003-seam-4-operations.md`: Vì sao khoá schema ở 4 read op + composite.
- `0004-gcf-compaction.md`: Định nghĩa GCF, ngưỡng 500 token, rule pruning.
- `0005-cache-content-hash.md`: Cache key theo content_hash, không path.
- `0006-wrapper-lspadapter.md`: Vì sao bắt buộc interface trung gian.
- `0007-document-intelligence-parallel.md`: Vì sao biến thể document là module riêng, không nhét chung vào seam code.

---

## TÓM TẮT ĐỂ GIAO CHO AGENT KHÁC

> Bạn được giao xây "LSP-Augmented Agent Harness". **Đọc AGENTS.md trước** — nó tóm tắt 8 ràng buộc bất di bất dịch. Làm theo Phần F của tài liệu này: bắt đầu Phase 0 bằng PoC với `agent-lsp` chạy như MCP server, đo baseline 10 task, **chỉ chuyển phase khi qua gate criteria**. Mọi thứ chạm seam/index/compactor phải cập nhật tài liệu trong `docs/` và có benchmark trong `benchmarks/results/`. Không viết lại LSP client — dùng `agent-lsp/pkg/lsp` qua `internal/lspadapter`. Không phá contract 4 operation. Nếu muốn thêm operation: ADR + bump seam_version + cập nhật seam-contract.md trước khi code.

---

Bạn muốn mình đi sâu vào phần nào tiếp theo: (1) viết đầy đủ `internal/lspadapter` + unit test khung, (2) viết prompt system cho agent trong `ts/agent/src/prompts/`, hay (3) viết benchmark harness `benchmarks/baselines/grep-read.ts` + schema results?