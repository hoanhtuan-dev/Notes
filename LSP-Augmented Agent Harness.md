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