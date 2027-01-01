# Kiến trúc "LSP-Augmented Agent Harness" — Bản thiết kế toàn diện

---

## I. MỤC TIÊU

### 1. Mục tiêu tối thượng
Xây dựng một hệ thống mà AI agent có thể **hiểu, định vị, truy vết và thao tác trên codebase** với độ chính xác của một language server, đồng thời giữ chi phí token, thời gian đọc và số lượt gọi tool ở mức tối thiểu — biến code intelligence từ "tính năng editor" thành "dịch vụ nền tảng dùng chung cho mọi agent".

### 2. Mục tiêu cụ thể (đo được)
- **Tối ưu token:** giảm tổng token tiêu thụ cho cùng một task so với baseline grep/read, mục tiêu từ 5× đến hàng chục lần.
- **Tối ưu thời gian:** giảm wall-clock bằng cách gộp nhiều truy vấn thành một lượt và loại bỏ cold-start của language server.
- **Tối ưu số lượt tương tác:** giảm số tool call mỗi session bằng cách thay chuỗi grep/read bằng một context bundle duy nhất.
- **Tăng độ chính xác ngữ nghĩa:** phân biệt tham chiếu thật với text match, hiểu interface/implementation, hiểu call graph.
- **Khả mở rộng đa ngôn ngữ:** thêm ngôn ngữ mới chỉ bằng cách đăng ký provider, không sửa lõi.
- **Khả tái sử dụng:** cùng một dịch vụ phục vụ nhiều client (Neovim, VSCode, CLI, CI) và nhiều agent framework.
- **Khả quan sát:** mọi session có số liệu token, thời gian, lượt gọi để so sánh trước/sau.

### 3. Mục tiêu phi chức năng
- **Ổn định schema:** model chỉ thấy một tập operation cố định, không bị thay đổi khi nâng cấp backend.
- **An toàn phạm vi:** chỉ truy cập trong workspace root, không rò rỉ nội dung ngoài phạm vi được phép.
- **Khả kiểm chứng:** mỗi quyết định tối ưu token phải có benchmark đi kèm.
- **Khả thay thế:** từng tầng có thể thay thế độc lập mà không phá vỡ tầng khác.

---

## II. Ý TƯỞNG CỐT LÕI

### 1. Ý tưởng trung tâm: "Capability Seam"
Thay vì để agent gọi trực tiếp language server (JSON-RPC tuỳ ý), ta dựng một **đường nối năng lực (capability seam)** — một hợp đồng hẹp giữa agent và hệ thống code intelligence. Seam chỉ phơi ra một vài operation đọc đã được chuẩn hoá; mọi thứ phía sau seam (language server nào, process nào, cache ra sao) đều là chi tiết triển khai. Nhờ đó model có schema ổn định, hệ thống có thể tiến hoá mà không phá vỡ prompt.

### 2. Ý tưởng "Precision Aid, không phải Replacement"
LSP được định vị là **công cụ chính xác**, không phải công cụ duy nhất. Search và read vẫn là cách điều hướng mặc định; LSP được kích hoạt khi:
- Text match mơ hồ (symbol phổ biến như `get`, `init`, `handle`).
- Cần phân biệt tham chiếu thật và comment/string.
- Trước khi thay đổi code cần biết definition, implementation, references.
- Cần blast radius để đánh giá ảnh hưởng.

Ngược lại, nếu không có guidance này trong mô tả tool, agent sẽ bỏ qua LSP và quay lại grep — mất toàn bộ lợi ích.

### 3. Ý tưởng "Bản đồ dữ liệu" (Data Map / Code Map)
Song song với LSP (trả lời từng câu hỏi đơn lẻ), ta xây một **bản đồ dữ liệu bền vững** về codebase: file, symbol, quan hệ gọi, quan hệ tham chiếu, phân loại test/non-test, tóm tắt ngắn. Bản đồ này:
- Được xây một lần và cập nhật tăng dần khi file đổi.
- Cho phép trả lời câu hỏi phức tạp (callers transitive, blast radius, dead code) mà không cần nhiều lượt LSP.
- Là nền tảng để nén output và loại bỏ thông tin không liên quan.

### 4. Ý tưởng "Context Bundle thay vì chuỗi truy vấn"
Thay vì để agent tự ghép 10–20 lượt gọi (definition → hover → references → đọc file → references của từng kết quả…), ta gói sẵn **một bundle ngữ cảnh**: signature, callers, callees, blast radius, ghi chú test — trả trong một lượt. Đây là điểm tạo ra phần lớn tiết kiệm lượt gọi và thời gian.

### 5. Ý tưởng "Nén thích ứng theo ngân sách"
Mọi output tool đều chịu một **ngân sách token**. Khi vượt ngưỡng, compactor sẽ:
- Chuyển từ JSON đầy đủ sang định dạng một dòng một mục.
- Cắt tỉa theo mức ưu tiên (giữ định nghĩa, cắt tham chiếu ở file test nếu đang đánh giá blast radius cho non-test).
- Loại bỏ symbol không có incoming edge (dead code) khỏi prompt.
- Cache kết quả theo hash nội dung file để lần đọc lại gần như miễn phí.

Nguyên tắc là **nén theo ngữ cảnh sử dụng**, không nén cơ học.

### 6. Ý tưởng "Tầng ngữ cảnh editor là tầng thấp nhất, không phải nguồn sự thật"
Editor (Neovim/VSCode) chỉ cung cấp **ngữ cảnh tức thời** (file đang mở, cursor, selection, diagnostics). Nguồn sự thật về code intelligence vẫn là LSP pool và symbol index phía sau. Nhờ tách bạch này, agent hoạt động được cả khi không có editor, và editor không trở thành điểm nghẽn.

### 7. Ý tưởng "Tự xây chính sách, nhúng giao thức"
Phần **quyết định giá trị** (seam, compactor, context bundle, blast radius, workflow) do ta tự xây vì nó gắn với schema và workflow riêng. Phần **hàng hóa** (JSON-RPC framing, MCP SDK, tree-sitter grammar, embedding model) được nhúng thư viện đã kiểm chứng. Ranh giới này giữ dự án vừa kiểm soát được vừa không phí công viết lại thứ đã có.

---

## III. NGUYÊN TẮC THIẾT KẾ

### 1. Nguyên tắc phân tầng (Layered Separation)
Mỗi tầng chỉ biết tầng liền kề và chỉ làm một việc. Tầng giao thức không biết về token. Tầng nén token không biết về language server. Tầng index không gọi LLM. Tầng editor không giữ state lâu dài. Vi phạm nguyên tắc này là nguồn gốc của mọi khó bảo trì sau này.

### 2. Nguyên tắc hợp đồng hẹp (Narrow Contract)
Seam với model chỉ có một số operation cố định (đọc định nghĩa, đọc tham chiếu, đọc implementation, đọc hover). Không có đường thoát sang JSON-RPC tuỳ ý. Mọi yêu cầu mới phải đi qua quy trình thêm operation, không phải mở rộng tham số.

### 3. Nguyên tắc "một lượt, một mục đích"
Mỗi tool call phải trả về đúng thứ agent cần để quyết định bước tiếp theo, không hơn. Trả về `path:line` thay vì JSON đầy đủ; trả về signature thay vì thân hàm; trả về blast radius size thay vì danh sách đầy đủ nếu agent chỉ cần đánh giá mức độ ảnh hưởng.

### 4. Nguyên tắc "cache theo nội dung, không theo thời gian"
Cache key phải gồm workspace root và hash nội dung file (hoặc mtime kết hợp kích thước), không phải chỉ path. Nếu không, sau khi sửa file agent sẽ nhận kết quả cũ — sai lầm nguy hiểm hơn cả việc không cache.

### 5. Nguyên tắc "tiến bộ được quan sát"
Mỗi tầng phát ra số liệu: token vào/ra, số lượt gọi, thời gian, tỉ lệ cache hit, tỉ lệ fallback sang tree-sitter. Không có số liệu thì không có tối ưu; không có benchmark trước/sau thì không có bằng chứng.

### 6. Nguyên tắc "thất bại mềm" (Graceful Degradation)
Khi language server chưa sẵn sàng, khi file chưa được index, khi ngôn ngữ chưa có provider — hệ thống phải hạ cấp xuống tree-sitter hoặc search, không được treo hay trả lỗi chặn agent. Mỗi tầng có fallback rõ ràng.

### 7. Nguyên tắc "process ấm, không process lạnh"
Language server phải được giữ ấm giữa các session, tái sử dụng server đang chạy trong editor nếu có thể. Cold-start là kẻ thù của cả thời gian lẫn token (agent thường đọc lại nhiều thứ trong lúc chờ index).

### 8. Nguyên tắc "an toàn theo phạm vi"
Mọi truy vấn đều bị giới hạn trong workspace root đã khai báo. Đường dẫn ngoài workspace bị từ chối ở seam. Nội dung hover/docstring được coi là dữ liệu nhạy cảm khi chạy trong sandbox.

### 9. Nguyên tắc "schema ổn định, backend tiến hoá"
Model thấy một hợp đồng cố định. Bên dưới có thể đổi từ pygls sang JSON-RPC thuần, từ SQLite sang DuckDB, từ tree-sitter sang LSP thuần — miễn là hợp đồng không đổi.

### 10. Nguyên tắc "tối ưu có ngưỡng"
Không nén vụn. Chỉ kích hoạt compactor khi tiết kiệm vượt một ngưỡng đáng kể (ví dụ vài nghìn token), tránh làm mất thông tin vì tiết kiệm nhỏ.

---

## IV. CẤU TRÚC HỆ THỐNG

### Sơ đồ tầng (từ trên xuống)

```
┌──────────────────────────────────────────────────────────┐
│  TẦNG 6 · EDITOR BRIDGE                                  │
│  Đồng bộ ngữ cảnh tức thời từ Neovim / VSCode / CLI      │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  TẦNG 5 · AGENT TOOL LAYER (giao thức MCP)               │
│  Phơi bày operation đọc đã chuẩn hoá cho model           │
└────────────────────────┬─────────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────────┐
│  TẦNG 4 · QUERY ORCHESTRATOR + TOKEN COMPACTOR           │
│  Gộp truy vấn, nén output, cache, cắt tỉa theo ngân sách │
└───────────┬────────────────────────────┬─────────────────┘
            │                            │
┌───────────▼──────────────┐  ┌──────────▼─────────────────┐
│  TẦNG 2 · SYMBOL INDEX   │  │  TẦNG 1 · LSP PROVIDER POOL│
│  Bản đồ dữ liệu bền vững │  │  Language server ấm, đa NN │
│  (file, symbol, edges)   │  │  (JSON-RPC, health-check)  │
└──────────────────────────┘  └────────────────────────────┘

        ┌─────────────────────────────────────┐
        │  TẦNG 3 · SEMANTIC INDEX (tuỳ chọn) │
        │  Embedding + vector search theo ý định│
        └─────────────────────────────────────┘
```

### Mô tả từng tầng

**Tầng 0 · Workspace**
Quản lý `workspace root`, theo dõi thay đổi file, giữ snapshot tài liệu. Không chứa logic LSP, không chứa logic token. Là nền tảng để mọi tầng khác tham chiếu.

**Tầng 1 · LSP Provider Pool**
Spawn và giữ ấm language server theo ngôn ngữ; chuẩn hoá request/response; health-check và restart khi crash; đăng ký mapping extension → language. Không biết gì về token hay prompt. Có thể tái sử dụng server đang chạy trong editor.

**Tầng 2 · Symbol Index / Code Map**
Lưu trữ bền vững file, symbol, quan hệ gọi, quan hệ tham chiếu, phân loại test/non-test, tóm tắt ngắn. Cập nhật tăng dần khi file đổi. Cung cấp truy vấn graph (callers, callees, blast radius, dead code). Không gọi LLM.

**Tầng 3 · Semantic Index (tuỳ chọn)**
Embedding và tìm kiếm vector theo ý định ("token auth", "xử lý lỗi timeout"). Bổ sung cho LSP khi agent chưa biết symbol name. Không thay thế LSP; là lớp định tuyến mềm.

**Tầng 4 · Query Orchestrator + Token Compactor**
Nhận yêu cầu từ tầng tool, phân rã thành các truy vấn LSP/index, gộp kết quả thành bundle, nén theo ngân sách, cache theo nội dung, cắt tỉa dead code, giới hạn kích thước kết quả. Là nơi tập trung toàn bộ chính sách tối ưu token.

**Tầng 5 · Agent Tool Layer**
Phơi bày operation đọc cho model qua giao thức MCP: định nghĩa, tham chiếu, implementation, hover, context bundle, tìm kiếm ngữ nghĩa. Kiểm tra tham số, giới hạn phạm vi, chuẩn hoá mô tả tool để dẫn dắt agent dùng đúng chỗ.

**Tầng 6 · Editor Bridge**
Đồng bộ file đang mở, cursor, selection, diagnostics từ editor sang harness. Là tầng mỏng, không giữ state, không đóng vai trò language server. Có thể thay bằng ACP nếu harness hỗ trợ.

### Luồng dữ liệu điển hình

Một task sửa lỗi đi qua các tầng theo thứ tự:
1. **Tầng 6** gửi ngữ cảnh editor (file đang mở, cursor).
2. **Tầng 5** nhận yêu cầu từ agent, chuẩn hoá thành operation đọc.
3. **Tầng 4** quyết định gọi tầng 2 hay tầng 1, gộp kết quả, nén.
4. **Tầng 2 / Tầng 1** thực thi truy vấn, trả kết quả thô.
5. **Tầng 4** nén và cache, trả về tầng 5.
6. **Tầng 5** trả cho agent với schema ổn định.

Nhờ tách bạch, agent có thể bỏ qua tầng 6 (chạy headless), tầng 3 có thể tắt (chỉ dùng LSP), tầng 2 có thể tạm mất (fallback tree-sitter) — hệ thống vẫn hoạt động.

---

## V. CHIẾN LƯỢC TRIỂN KHAI

### Giai đoạn 0 — Nền tảng
Dựng LSP pool ấm và seam với một số operation đọc cố định. Mục tiêu: agent gọi được định nghĩa và tham chiếu thật, thay vì grep. Đo baseline token và thời gian ngay từ giai đoạn này.

### Giai đoạn 1 — Bản đồ dữ liệu
Dựng symbol index tối thiểu (file, symbol, quan hệ gọi) với fallback tree-sitter khi LSP chưa index xong. Mục tiêu: trả lời callers/callees mà không cần nhiều lượt LSP.

### Giai đoạn 2 — Lớp tool cho model
Phơi bày operation đọc qua giao thức MCP, kèm mô tả tool dẫn dắt agent dùng đúng chỗ. Mục tiêu: agent thực sự dùng LSP thay vì bỏ qua.

### Giai đoạn 3 — Tối ưu token
Dựng compactor, cache theo nội dung, context bundle, cắt tỉa dead code, giới hạn ngân sách. Mục tiêu: giảm mạnh token và số lượt gọi so với giai đoạn 2.

### Giai đoạn 4 — Mở rộng
Thêm semantic index (tuỳ chọn), editor bridge cho Neovim/VSCode, đo lường đầy đủ, tài liệu hoá workflow (impact → preview → apply → verify).

Mỗi giai đoạn phải có **benchmark trước/sau** trên cùng một bộ task để chứng minh giá trị. Không chuyển giai đoạn khi chưa có số liệu.

---

## VI. ĐO LƯỜNG VÀ TIÊU CHÍ THÀNH CÔNG

### Chỉ số cần theo dõi
- **Token vào / token ra** cho mỗi session và mỗi task.
- **Số lượt gọi tool** mỗi session.
- **Wall-clock** từ lúc nhận task đến khi hoàn thành.
- **Tỉ lệ cache hit** ở tầng compactor.
- **Tỉ lệ fallback** sang tree-sitter hoặc search.
- **Tỉ lệ agent chọn LSP** so với search/read (đo hiệu quả của prompt guidance).
- **Độ chính xác định vị** (so với kết quả LSP thuần).

### Tiêu chí thành công
- Giảm đáng kể token và lượt gọi so với baseline grep/read trên cùng bộ task.
- Agent dùng LSP đúng chỗ (precision aid), không lạm dụng cũng không bỏ qua.
- Thêm ngôn ngữ mới chỉ bằng đăng ký provider, không sửa lõi.
- Hệ thống chạy được cả khi không có editor (headless) và cả khi có editor.
- Mọi tầng có thể thay thế độc lập mà không phá vỡ hợp đồng với model.

---

## VII. TỔNG KẾT TƯ TƯỞNG

Toàn bộ thiết kế xoay quanh một câu: **"đưa code intelligence đến cho agent qua một hợp đồng hẹp, và tối ưu mọi thứ phía sau hợp đồng đó"**. Hợp đồng hẹp giữ cho model ổn định và dễ dẫn dắt; phía sau hợp đồng là một chuỗi tầng chuyên trách — pool language server ấm, bản đồ dữ liệu bền vững, orchestrator gộp truy vấn, compactor nén theo ngân sách, và một editor bridge mỏng chỉ để đồng bộ ngữ cảnh. Nguyên tắc xuyên suốt là phân tầng rõ ràng, tự xây chính sách, nhúng giao thức, cache theo nội dung, thất bại mềm, và tiến bộ phải quan sát được. Kết quả là một dịch vụ code intelligence có thể tái sử dụng cho mọi agent, mọi editor, mọi ngôn ngữ — và mỗi cải tiến đều có số liệu chứng minh giá trị token và thời gian.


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

Kết quả là một hệ thống **vừa nhanh vừa kiểm soát được**, triển khai gọn trên Linux, mở rộng đa ngôn ngữ bằng cách đăng ký provider, và mỗi cải tiến đều có số liệou chứng minh giá trị token và thời gian.

LSP không còn phù hợp trực tiếp khi dự án là kho dữ liệu hoặc tài liệu — nhưng **vai trò của LSP vẫn cần được thay thế**, chỉ là bằng một lớp khác: **Document Intelligence / Knowledge Compilation**. Mô hình Go + TypeScript vẫn giữ nguyên; thứ thay đổi là lớp “code intelligence backend” được đổi thành “document intelligence backend”.

---

## 1. Vì sao LSP không dùng được cho tài liệu, và cái gì thay thế nó

LSP được thiết kế cho **ngôn ngữ có cú pháp hình thức**: định nghĩa, tham chiếu, implementation, hover — tất cả đều dựa trên AST và symbol table. Tài liệu (PDF, DOCX, Markdown, HTML) không có AST theo nghĩa đó, không có “định nghĩa” hay “tham chiếu” theo nghĩa lập trình.

Nhưng **nhu cầu của agent thì vẫn giống hệt**: định vị thông tin liên quan, truy vết ngữ cảnh, hiểu cấu trúc, trả lời “cái này liên quan đến cái gì” mà không phải đọc toàn bộ kho. Điều này được giải quyết bằng **Knowledge Compilation** — một lớp “supply” biến tài liệu thô thành cấu trúc mà agent tiêu thụ được. Nghiên cứu “Context as Infrastructure” mô tả chính xác khoảng trống này: một harness chỉ với BM25/grep đã trả lời đúng 85% BrowseComp-Plus và 91% multi-hop FRAMES, nhưng **lãng phí context** vì lặp truy vấn, đọc lại tài liệu, nhồi đoạn không dùng. Lớp còn thiếu là **knowledge compilation**: ingestion pipeline dùng LLM để làm giàu tài liệu bằng những thứ không chunk nào chứa một mình — cây điều hướng với lá claim–evidence, entity graph, timeline, ontology, wiki, memory.

Nói ngắn: **LSP trả lời “symbol này định nghĩa ở đâu”**; **knowledge compilation trả lời “claim này được chứng minh bởi đoạn nào, trong tài liệu nào, liên quan đến tài liệu nào khác”**.

---

## 2. Bảng ánh xạ: LSP operation ↔ Document Intelligence operation

| LSP (code) | Tương đương cho tài liệu | Cơ chế |
|---|---|---|
| `textDocument/definition` | **Định vị section/chunk nguồn** | Heading tree + chunk index, trả `doc_id:section:lines` |
| `textDocument/references` | **Cross-reference / citation** | Wikilink, hyperlink, frontmatter `related_to`, trích dẫn |
| `textDocument/implementation` | **Tài liệu triển khai / áp dụng** | Edge “policy → SOP → procedure”, “claim → evidence” |
| `textDocument/hover` | **Metadata + tóm tắt chunk** | Title, author, date, tags, abstract, tóm tắt do LLM sinh |
| `workspace/symbol` | **Tìm theo heading / entity / tag** | FTS + vector + graph traversal |
| **Blast radius** (call graph) | **Impact analysis** | “Nếu sửa policy này, tài liệu nào bị ảnh hưởng” — graph edge `references`/`governs` |
| **Call hierarchy** | **Citation / provenance chain** | Truy vết claim → evidence → nguồn gốc |
| **Dead code pruning** | **Dead document / drift detection** | Tài liệu không có incoming edge, hoặc lệch status/review_due |

Điểm mấu chốt: **operation thì giống, backend thì khác**. Seam với model vẫn có thể giữ 4–6 operation cố định; chỉ có phần thực thi phía sau seam là thay đổi.

---

## 3. Kiến trúc mới: Go + TypeScript + Document Intelligence

```
┌─────────────────────────────────────────────────────────────┐
│  KHỐI 1 · AGENT & EDITOR (TypeScript)                        │
│  MCP client · agent runtime · VSCode extension               │
└─────────────────────────┬───────────────────────────────────┘
                          │ MCP stdio | WebSocket
┌─────────────────────────▼───────────────────────────────────┐
│  KHỐI 2 · DOCUMENT INTELLIGENCE BACKEND (Go)                 │
│  ┌───────────────────────────────────────────────────────┐   │
│  │  Seam + Orchestrator + Compactor (tự xây)             │   │
│  │  - 4–6 operation đọc cố định                          │   │
│  │  - Context pack, impact analysis, provenance trace    │   │
│  │  - Token budget, cache theo content hash              │   │
│  └───────────────────────┬───────────────────────────────┘   │
│  ┌───────────────────────▼───────────────────────────────┐   │
│  │  Document Intelligence Engine (thư viện / tự xây)     │   │
│  │  - Ingestion: parse đa định dạng → metadata → chunk   │   │
│  │  - Index: SQLite FTS5 + vector + graph edges          │   │
│  │  - Knowledge compilation: navigation tree, ontology   │   │
│  └───────────────────────┬───────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────┘
                          │ file system / DB
┌─────────────────────────▼───────────────────────────────────┐
│  KHỐI 3 · NGUỒN TÀI LIỆU (PDF, DOCX, MD, HTML, …)           │
└─────────────────────────────────────────────────────────────┘
```

**Go vẫn đảm nhận lõi** vì lý do cũ: ingestion pipeline chạy thường trực, index SQLite, graph traversal, MCP server — tất cả đều là tải I/O và CPU mà Go xử lý tốt. **TypeScript vẫn là client mỏng**: agent, MCP client, VSCode extension.

**Thứ thay đổi duy nhất** là lớp giữa: thay vì `agent-lsp/pkg/lsp` gọi language server, ta có **Document Intelligence Engine** (tự xây hoặc dùng thư viện Go có sẵn) đọc nguồn tài liệu, index và trả lời truy vấn.

---

## 4. Các dự án Go tham khảo (rất sát mô hình này)

### 4.1. `docgraph` — Go, gần như là “agent-lsp phiên bản tài liệu”

`docgraph` là một **Go binary đơn lẻ, không runtime dependency**, index `.md`, `.docx`, `.html`, `.pdf` và phơi bày qua MCP. Kiến trúc của nó:

- **Index**: SQLite với FTS5; node là document/section/heading, edge là hyperlink, wikilink, frontmatter `related_to`.
- **Graph traversal**: `operation=incoming`, `outgoing`, `impact` (blast radius, depth cấu hình được), `trace` (shortest path giữa hai tài liệu).
- **Domain packs**: governance (status, owner, review_due, sensitivity), research_provenance (claim_id, evidence, confidence), entity (entity_type, canonical_name).
- **Hiệu năng**: index 70–700 file trong 2–6 giây; ~950 node và ~670 edge mỗi 100 file được index.
- **Incremental sync** dựa trên hash, không rebuild toàn bộ.

Đây chính là thứ gần nhất với `agent-lsp` trong thế giới tài liệu: **cùng ngôn ngữ Go, cùng mô hình MCP server, cùng binary tĩnh**. Nếu bạn muốn đi nhanh, có thể dùng `docgraph` làm thư viện hoặc MCP server độc lập, y như cách bạn cân nhắc `agent-lsp` cho code.

### 4.2. `IWE` — knowledge graph từ Markdown, 14 MCP tool

IWE biến thư mục Markdown thành knowledge graph, phơi bày **14 tool MCP** (`iwe_find`, `iwe_retrieve`, `iwe_create`, `iwe_extract`, `iwe_normalize`…). Đáng chú ý:

- **Query language kiểu MongoDB** trên frontmatter và graph edge (`$includes`, `$includedBy`, `$references`, `$referencedBy`).
- **Hai ranker hợp nhất**: fuzzy trên title/key + BM25 trên title/body, kết hợp Reciprocal Rank Fusion.
- **Incremental index per edit**, graph trong bộ nhớ luôn đồng bộ với editor.
- **Dry-run** cho các thao tác ghi (delete, query, rename, extract, inline) — đúng tinh thần speculative editing của `agent-lsp/pkg/session`.

IWE mạnh về Markdown và knowledge graph; yếu hơn `docgraph` ở định dạng nhị phân (PDF, DOCX). Nếu kho của bạn chủ yếu Markdown/Obsidian-style, IWE là tham khảo rất sát.

### 4.3. `StashBase` — local RAG layer, MCP server

StashBase giữ nguồn sự thật ở file local, xử lý định dạng khó đọc, index, rồi phơi bày qua MCP. Kiến trúc: **browse → make readable → index → retrieve in agent**; agent-written files quay lại vòng lặp đó thành context cho lần sau. Điểm đáng học: **MCP là giao diện chính**, không phải filesystem — agent không cần quyền đọc file trực tiếp, chỉ cần gọi tool.

---

## 5. Tối ưu token cho tài liệu: khác code ở đâu?

Với code, tiết kiệm token đến từ **precision** (chỉ đọc đúng symbol). Với tài liệu, tiết kiệm token đến từ **compilation + decision gate** — hai cơ chế khác hẳn.

### 5.1. Knowledge compilation giảm token bằng cây điều hướng claim–evidence

Nghiên cứu “Context as Infrastructure” đo được: một **navigation tree với lá là cặp claim–evidence** cắt token truy vấn **91% khi evidence đủ**, và chỉ **thêm 1,9% khi evidence không đủ** — trung bình giảm **38%**. Điểm hòa vốn là tỉ lệ evidence đủ chỉ **2%**, trong khi tỉ lệ đo được gần **43%**. Nghĩa là: nếu bạn xây được cây điều hướng tốt, lợi ích gần như chắc chắn dương trên mọi truy vấn.

Cơ chế hoạt động: agent không nhận cả tài liệu, mà nhận **cây tóm tắt**; khi cần bằng chứng, nó đi xuống lá claim–evidence và chỉ nhận đúng đoạn trích. Đây là tương đương của “chỉ đọc thân hàm khi cần” trong thế giới code.

### 5.2. Decision gate giảm latency

Một **decision gate** quyết định có cần đọc sâu hay không cắt latency từ **140 giây xuống 30 giây**. Khi không có evidence, gate từ chối deep read và giảm token khoảng **30%**. Đây là thứ tương đương với “dead-code pruning” trong mô hình code: **cắt những nhánh truy vấn không thay đổi câu trả lời**.

### 5.3. Bài học cho compactor của bạn

Compactor cho tài liệu không nên chỉ nén JSON thành dòng — nó nên:
- Trả về **cây điều hướng** thay vì danh sách chunk phẳng.
- Gắn **claim–evidence pair** cho mỗi kết quả.
- Có **gate** quyết định deep-read hay dừng.
- Cache theo **content hash của tài liệu nguồn**, không theo path.

---

## 6. Mô hình hoàn chỉnh: Go + TypeScript + Document Intelligence

| Khía cạnh | Code (agent-lsp) | Tài liệu (Document Intelligence) |
|---|---|---|
| **Lõi** | Go binary tĩnh | Go binary tĩnh |
| **Client** | TypeScript agent + VSCode | TypeScript agent + VSCode |
| **Backend engine** | `agent-lsp/pkg/lsp` → language server | `docgraph` / IWE / StashBase-style engine |
| **Operation đọc** | definition, references, implementation, hover | locate, retrieve, impact, provenance, metadata |
| **Graph** | call graph, reference graph | citation graph, governance graph, claim–evidence graph |
| **Token optimization** | GCF compaction, cache, dead-code pruning | navigation tree, decision gate, claim–evidence leaves |
| **Speculative** | `pkg/session` preview-before-apply | dry-run cho delete/rename/extract/inline |
| **Transport** | MCP stdio (agent), WebSocket (editor) | MCP stdio (agent), WebSocket (editor) |
| **Thư viện tham khảo** | `agent-lsp` (MIT, v0.30.x) | `docgraph` (Go, MCP), IWE, StashBase |

**Cách triển khai thực dụng nhất:**

1. **Bắt đầu bằng `docgraph` như MCP server độc lập** (tương đương Dạng B của agent-lsp). Nó đã có ingestion, SQLite FTS5, graph traversal, impact analysis, MCP tools, binary Go duy nhất. Bạn viết TypeScript agent kết nối qua MCP stdio và đo baseline token/latency.
2. **Khi cần kiểm soát schema và tối ưu sâu**, chuyển sang **Dạng A**: dựng Go backend riêng, dùng `docgraph` làm thư viện hoặc tham khảo kiến trúc, tự xây seam 4–6 operation, compactor với navigation tree và decision gate.
3. **Nếu kho chủ yếu Markdown**, IWE là tham khảo sát hơn về query language và incremental graph. **Nếu kho hỗn hợp PDF/DOCX/HTML**, `docgraph` phù hợp hơn vì ingestion đa định dạng và metadata extraction.

---

## 7. Tóm tắt

LSP không dùng được cho tài liệu vì nó dựa trên AST và symbol table — thứ tài liệu không có. Nhưng **vai trò của nó vẫn cần được thay thế**: một lớp knowledge compilation biến tài liệu thô thành cấu trúc agent tiêu thụ được. Mô hình Go + TypeScript vẫn đúng; lớp giữa đổi từ `agent-lsp` sang **Document Intelligence Engine** (tham khảo `docgraph`, IWE, StashBase). Tối ưu token đổi từ “chỉ đọc đúng symbol” sang “**cây điều hướng claim–evidence + decision gate**” — với bằng chứng đo được là giảm trung bình 38% token và cắt latency từ 140 giây xuống 30 giây. Cách đi nhanh nhất là dùng `docgraph` làm MCP server độc lập trước, rồi chuyển dần sang backend Go riêng khi cần kiểm soát schema và compactor.