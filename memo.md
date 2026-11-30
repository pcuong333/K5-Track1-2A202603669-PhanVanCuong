# Teardown · Cursor

Họ tên: Phan Văn Cường · Mã học viên: 2A202603669 · Vì sao chọn sản phẩm này: Cursor là công cụ lập trình AI tôi sử dụng hằng ngày và là sản phẩm AI tăng trưởng nhanh nhất lịch sử (vượt $1B ARR tháng 11/2025), có đầy đủ nguồn công khai về sản phẩm, gọi vốn, bảng giá và review thật, đồng thời nằm ngay tâm điểm cạnh tranh trực tiếp với các hãng model nền (Claude Code, OpenAI Codex).

---

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| :--- | :--- | :--- | :--- | :--- |
| 06/2025 | Gọi vốn Series C ($900M, định giá $9.9B) và đẩy mạnh kiến trúc Agent / Bugbot | GitHub Copilot chiếm thị phần lớn và Anthropic vừa tung Claude Code; chỉ làm autocomplete không còn đủ giữ lợi thế. | Đưa Cursor từ trình soạn thảo hỗ trợ gõ code sang hệ thống agent tự chủ (lập kế hoạch, sửa nhiều file, chạy terminal, review PR với Bugbot). | [Cursor Series C](https://cursor.com/blog/series-c) |
| 11/2025 | Gọi vốn Series D ($2.3B, định giá $29.3B) khi vượt mốc $1B ARR | Các hãng model nền đẩy mạnh agent dòng lệnh riêng; chi phí suy luận cho agentic coding tăng nhanh. | Khẳng định vị thế dẫn đầu phân khúc AI-native IDE và tạo nguồn lực để tự huấn luyện model riêng, xây hạ tầng VM cho agent. | [Cursor Series D](https://cursor.com/blog/series-d) |
| 2026 | Ra mắt Composer 2.5 cùng Cloud Agents, Subagents và Automations | Việc phụ thuộc hoàn toàn vào API model biên bên ngoài làm chi phí token cao và biên lợi nhuận bị nén. | Giúp Cursor tự chủ hơn ở tầng model cho tác vụ coding dài (200k context), đồng thời mở rộng sang agent chạy nền trên VM cô lập gắn với GitHub PR và Slack. | [Cursor Changelog](https://cursor.com/changelog) |
| Cuối 2026 | Tái cấu trúc bảng giá sang hệ thống tier mới (*The X Subscription*: Plus $8, Premium $30, Super $100, Ultra $200) | Gói $20/tháng cũ bị quá tải khi người dùng chạy agent nặng, gây phản ứng trái chiều trên Reddit về slow pool và giới hạn token. | Tách riêng quỹ dùng model nội bộ (Composer, Grok) khỏi model bên thứ ba (Claude, GPT tính theo giá gốc API từ prepaid credit) để bảo vệ biên lợi nhuận. | [Cursor Pricing](https://cursor.com/pricing) |

---

## §2. JTBD và bốn lực

* **JTBD chính:** “Khi đang phát triển hoặc bảo trì một dự án phần mềm có nhiều file phụ thuộc lẫn nhau, tôi muốn giao trọn vẹn một đầu việc (từ tìm ngữ cảnh, sửa nhiều file, chạy test đến sửa lỗi) ngay trong trình soạn thảo quen thuộc, để hoàn thành tính năng nhanh gấp nhiều lần mà vẫn kiểm soát được từng dòng code thay đổi.”
* **Cách cũ người dùng từng làm:** Mở code trong VS Code, tự đọc tìm ngữ cảnh rồi copy-paste từng đoạn code sang ChatGPT/Claude trên trình duyệt, nhận câu trả lời rồi dán ngược lại vào từng file, tự chạy terminal kiểm tra và sửa lỗi thủ công; hoặc dùng autocomplete đời đầu chỉ gợi ý từng dòng đơn lẻ.

| Lực | Biểu hiện thực tế ở người dùng Cursor |
| :--- | :--- |
| **Đẩy** (phiền toái của cách cũ) | Copy-paste qua lại giữa IDE và trình duyệt làm đứt mạch tập trung; chatbot web không thấy toàn bộ cấu trúc repo nhiều file nên hay bịa tên hàm/biến hoặc sửa thiếu file liên quan. |
| **Kéo** (sức hút của Cursor) | Giữ nguyên giao diện/phím tắt VS Code; hiểu toàn bộ repo qua index ngữ nghĩa và file cấu hình (`AGENTS.md`, `.cursor/rules`); *Cursor Tab* dự đoán chính xác vị trí chỉnh sửa tiếp theo; *Cloud Agents* và *Bugbot* chạy song song trên cloud; tự do chuyển đổi giữa nhiều model (Claude, GPT, Grok, Composer). |
| **Thói quen** (giữ ở cách cũ) | Đã quen với hệ sinh thái thuần VS Code + GitHub Copilot hoặc workflow CLI cá nhân trong terminal; ngại phụ thuộc AI sinh code thiếu kiểm soát gây nợ kỹ thuật (*technical debt*). |
| **Nỗi lo** (khi chuyển sang / dùng lâu) | Lo chi phí phát sinh khó đoán khi gọi model bên thứ ba (trừ vào prepaid credit theo giá API, Teams/Enterprise có phụ phí token) hoặc bị bóp tốc độ ở *slow pool*; lo agent tự sửa lan sang file khác; lo bảo mật mã nguồn doanh nghiệp. |

* **Lực mạnh nhất:** **Lực kéo** (cộng hưởng trực tiếp với lực đẩy từ sự rời rạc của việc copy-paste), vì Cursor giữ nguyên thói quen VS Code nhưng tăng tốc hoàn thành công việc rõ rệt qua *Cursor Tab*, xem diff nhiều file và index codebase. Tuy nhiên, **nỗi lo về chi phí token khó đoán và độ tin cậy của agent** đang là lực cản lớn nhất khiến một số lập trình viên chuyên sâu cân nhắc dùng VS Code thuần kết hợp CLI của hãng model.

---

## §3. Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Có / Không | Bằng chứng |
| :--- | :--- | :--- |
| **Model nền** | Có (lai: thuê + tự làm) | Tích hợp model bên thứ ba (Claude, GPT, Gemini) đồng thời sở hữu/tối ưu model riêng **Composer 2.5** (200k context) và hệ sinh thái **Grok** ([Cursor Changelog](https://cursor.com/changelog), [Cursor Pricing](https://cursor.com/pricing)). |
| **Giao diện và prompt** | Có | Fork trực tiếp VS Code để kiểm soát toàn bộ bề mặt làm việc: *Cursor Tab* (dự đoán điểm nhảy & sửa đa dòng), giao diện diff từng hunk, *Plan mode*, và điều khiển từ xa trên web/iOS ([Cursor Changelog](https://cursor.com/changelog)). |
| **Quy trình** | Có | Đóng gói vòng lặp nhiều bước: lập kế hoạch → sửa đa file → đọc output terminal/linter để tự sửa lỗi; *Cloud Agents* chạy nền và *Bugbot* tự review PR kèm *Bugbot Autofix* ([Cursor Changelog](https://cursor.com/changelog)). |
| **Tích hợp vào việc hằng ngày** | Có | Nằm ngay trong IDE lập trình viên mở 8 tiếng/ngày; tích hợp extension VS Code, GitHub PR, Slack thread, MCP và Automations theo sự kiện ([Cursor Changelog](https://cursor.com/changelog)). |
| **Dữ liệu riêng của khách** | Có (mức vừa–khá) | Engine chunking & semantic embedding index toàn bộ codebase cục bộ; bộ quy tắc dự án (`.cursor/rules`, `AGENTS.md`); và vòng lặp phản hồi hành vi từ hàng triệu lượt nhấn `Tab` (chấp nhận) / `Esc` (từ chối) để tinh chỉnh Composer (tín hiệu telemetry). |
| **Cách đánh giá chất lượng** | Có (một phần) | Tự chạy test/linter trong VM cô lập và dùng *Bugbot* tự cập nhật rule từ phản hồi/downvote của team trên PR; bước duyệt diff cuối cùng vẫn do kỹ sư quyết định. |
| **Kênh và lòng tin** | Có | Tăng trưởng truyền miệng (PLG) cực mạnh trong cộng đồng dev giúp đạt $1B ARR vào 11/2025 ([Cursor Series D](https://cursor.com/blog/series-d)), dù niềm tin về giá từng bị ảnh hưởng bởi các đợt đổi billing theo token trên Reddit. |
| **Phụ thuộc model** | Có (đang giảm dần) | Trước đây phụ thuộc nặng vào Claude/GPT; nay đã có Composer 2.5 và tách riêng quỹ dùng model nội bộ khỏi model bên thứ ba ([Cursor Pricing](https://cursor.com/pricing)). |

### Bậc 2 · Thử “model ngày mai”

* **Model nền (Composer):** `Bù model yếu / phòng thủ chi phí` — Giúp giảm chi phí token và độ trễ cho tác vụ edit lặp lại, nhưng khó thắng các hãng model gốc về trí tuệ tổng quát ở bài toán kiến trúc khó.
* **Giao diện và prompt (chat/prompt tay):** `Bù model yếu` — Nếu model ngày mai tự hoàn thành tác vụ dài chính xác từ đầu đến cuối, nhu cầu prompt tay lắt nhắt sẽ giảm. Riêng phần UX *Cursor Tab + inline diff* vẫn giữ giá trị tiện dụng cao.
* **Quy trình (Cloud Agents, Bugbot, vòng lặp terminal/VM):** `Bền` — Model gốc chỉ có trọng số, không tự có luồng nhận sự kiện GitHub PR/Slack, chạy VM kiểm thử và mở PR sửa lỗi.
* **Tích hợp vào việc hằng ngày (IDE VS Code + extension + MCP):** `Bền` — Dù model mạnh đến đâu, lập trình viên vẫn cần một *System of Work* trực quan để đọc hiểu, debug và duyệt diff trước khi merge.
* **Dữ liệu riêng của khách (Codebase Index, `AGENTS.md`, telemetry `Tab`/`Esc`):** `Bền` — Ngữ cảnh repo, quy chuẩn đội ngũ và dữ liệu hành vi chỉnh sửa code thực tế tích lũy theo thời gian, không có sẵn trong model nền chung.
* **Cách đánh giá chất lượng (Test loop + Bugbot rule đội ngũ):** `Bền` — Định nghĩa thế nào là "code đạt chuẩn của công ty này" nằm ở bộ test và quy ước nội bộ, không nằm trong model chung.
* **Kênh và lòng tin:** `Bền (có điều kiện)` — Khi cả đội ngũ đã chuẩn hóa `AGENTS.md`, seat và Bugbot, chi phí chuyển đổi tăng lên, miễn là Cursor giữ minh bạch về giá.

### Bậc 3 · Thử “chép trong 6 tháng”

* **Hãng model đã bước vào mảng này chưa?** **Có.** Anthropic đã ra mắt **Claude Code** từ cuối tháng 02/2025 ([Claude Code Docs](https://code.claude.com), [Anthropic News](https://www.anthropic.com/news)) và OpenAI có **Codex CLI**, đánh thẳng vào tác vụ agentic coding nhiều file ngay trong terminal mà không cần đổi IDE.
* **Muốn chép lớp bền của Cursor cần gì?** Đối thủ không chỉ cần model giỏi mà phải xây lại hoặc tích hợp sâu trải nghiệm editor/diff mượt như VS Code, tốc độ *Cursor Tab* gần như tức thì, engine index codebase cục bộ, hạ tầng VM cho *Cloud Agents* và hệ thống tích hợp GitHub/Slack/rule đội ngũ.
* **Độ ghép khớp giữa các lớp:** Các lớp của Cursor **ghép khớp rất chặt**. Việc *Index codebase + `AGENTS.md` + Tab đa dòng + Inline Diff + chạy test trên VM + Bugbot review PR* nằm chung một vòng lặp làm việc khép kín. Chép rời từng mảnh (như một CLI agent) thì nhanh, nhưng chép trọn vẹn bề mặt làm việc liền mạch này trong 6 tháng là rất khó.

### Bậc 4 · Kết luận

* **Độ dày lớp bọc:** **Dày** (ở tầng *System of Work*: IDE, ngữ cảnh, quy trình và dữ liệu hành vi; nhưng chịu áp lực ở tầng *agent dòng lệnh thuần túy* trước các hãng model).
* **Câu kết luận *(Giả định)*:** “Lớp bọc của Cursor **dày**, vì Cursor chiếm giữ bề mặt làm việc chính của lập trình viên bằng cách fork VS Code, ghép khớp engine index codebase, quy chuẩn `AGENTS.md`, UX *Cursor Tab* và quy trình tự động gắn với GitHub PR/Slack (*Cloud Agents*, *Bugbot*) — những giá trị loại hai không tự biến mất khi model nền mạnh lên. Kết luận này sai nếu các hãng model nền tích hợp agent và trải nghiệm diff trực tiếp vào VS Code gốc/GitHub mượt ngang ngửa Cursor với chi phí rẻ hơn, hoặc chính sách giá token phức tạp tiếp tục đẩy lập trình viên rời Cursor sang dùng IDE thuần kèm CLI của hãng model.”

---

## §4. Dự đoán

1. **Dịch chuyển từ "IDE hỗ trợ gõ code" sang "Trạm điều phối tác nhân chạy nền (Background Agent Orchestrator)" (6–12 tháng tới) *(Giả định)*:** Tỷ trọng doanh thu và tính năng trọng tâm của Cursor sẽ chuyển mạnh từ gói cá nhân (*Plus/Premium*) sang gói công suất lớn (*Super $100*, *Ultra $200*) và *Teams/Enterprise* thông qua *Cloud Agents* và *Bugbot* tự động xử lý ticket/PR trước khi con người mở editor.
   * **Dựa trên lớp ở §3:** Đầu tư sâu vào lớp bền **Quy trình & Tích hợp hằng ngày** (GitHub PR, Slack, VM cô lập).
   * **Lập luận:** Trỏ về nước đi ra mắt **Cloud Agents / Bugbot** và tái cấu trúc gói **Super/Ultra** ở **§1** ([Cursor Changelog](https://cursor.com/changelog), [Cursor Pricing](https://cursor.com/pricing)) — khi model làm được việc dài, giá trị chuyển từ tốc độ gõ từng dòng sang khả năng điều phối nhiều agent chạy song song cho cả đội ngũ.

2. **Đẩy mạnh tự động định tuyến model nội bộ (*Model Routing*) để bảo vệ biên lợi nhuận *(Giả định)*:** Cursor sẽ tối ưu chế độ *Auto* để tự động định tuyến các tác vụ dễ và trung bình sang model nội bộ (*Composer* / *Grok*) và chỉ gọi model frontier bên ngoài (Claude, GPT) ở bước lập kế hoạch (*Plan mode*) hoặc debug phức tạp.
   * **Dựa trên lớp ở §3:** Giảm phụ thuộc vào lớp **Model nền thuê ngoài** và tận dụng dữ liệu hành vi `Tab`/`Esc` để nâng cấp model riêng.
   * **Lập luận:** Trỏ về nước đi **tách riêng quỹ dùng model nội bộ khỏi model bên thứ ba** ở **§1** ([Cursor Pricing](https://cursor.com/pricing)) và **nỗi lo chi phí token** ở **§2** — Cursor không thể trợ giá mãi cho API của đối thủ cạnh tranh trực tiếp (Claude Code, Codex), nên buộc phải điều hướng lưu lượng sang model tự chủ chi phí thấp.

---

## §5. AI log

* **Việc AI làm:**
  * Tìm kiếm và tổng hợp các mốc thời gian, vòng gọi vốn, cập nhật sản phẩm và cấu trúc bảng giá mới nhất của Cursor (cập nhật đến tháng 11/2026).
  * Đề xuất cấu trúc trình bày 5 phần theo đúng khung 4 bậc và rubric chấm điểm của Lab Ngày 16.
* **Việc tôi tự phán đoán & quyết định:**
  * Chọn **Cursor** làm đối tượng phân tích vì đây là công cụ tôi trực tiếp sử dụng hàng ngày trong khóa học, giúp đánh giá sát thực tế lực kéo/lực cản của lập trình viên.
  * Tự đánh giá và kết luận Cursor có lớp bọc **Dày** (Thick Wrapper) dựa trên trải nghiệm thực tế khi so sánh việc dùng thẳng CLI/chat với thao tác `Cursor Tab` + Index codebase trong IDE, thay vì chỉ dựa vào định nghĩa lý thuyết.
  * Chọn hướng dự đoán tập trung vào *Cloud Agents* và *Model Routing* vì nhận thấy sự thay đổi rõ rệt trong cơ chế tính phí prepaid credit cho model bên thứ ba ở bảng giá mới.
* **Cách tôi đã kiểm tra lại (Verification):**
  * Mở kiểm tra lại các link nguồn chính thức ở §1 và §3 (`cursor.com/blog/series-c`, `cursor.com/blog/series-d`, `cursor.com/changelog`, `code.claude.com`, `anthropic.com/news`) để xác nhận mốc thời gian và sự kiện có thật.
  * Đối chiếu lại bảng giá, tên các gói (`Plus`, `Premium`, `Super`, `Ultra`, `Teams`) và model nội bộ (`Composer 2.5`, `Grok`) trên trang chính thức [cursor.com/pricing](https://cursor.com/pricing) và [cursor.com/docs/models-and-pricing](https://cursor.com/docs/models-and-pricing).
  * Gắn nhãn rõ các nhận định mang tính suy luận chiến lược ở §3 và §4 là ***(Giả định)*** để tránh nhầm lẫn với số liệu công khai.
