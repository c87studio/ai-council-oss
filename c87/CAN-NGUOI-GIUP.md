# Việc cần người giúp cho C87 (`CAN-NGUOI-GIUP.md`)

> Đây là **7 đầu việc soạn sẵn nội dung Issue** cho cộng đồng đóng góp vào `c87/`. Chủ dự án sẽ xem và tự mở thành GitHub Issue sau khi duyệt bản nháp này.
> Mọi đóng góp đều đi qua Pull Request, giữ nguyên nguyên tắc: **chỉ dùng dữ liệu giả/công khai, không chép mã ngoài giấy phép, tách rõ phần đã chạy thử và chưa kiểm**.

---

## Issue 1 · Nhập thử gói đội C87 vào OpenMausBot và báo kết quả thực tế

- **Nhãn gợi ý:** `help wanted`, `good first issue`, `testing`
- **Bối cảnh:** Gói đội [`c87/openmausbot-team/c87-council/`](openmausbot-team/c87-council/README.md) được viết theo tài liệu `FORMAT.md` của `milind-soni/openmausbot-teams`, **chưa nhập thử thật** trong ứng dụng OpenMausBot.
- **Việc cần làm:**
  1. Cài OpenMausBot bản chính thức trên máy bạn (Windows/macOS/Linux).
  2. Thử nhập thư mục `c87-council` (chỉ dùng dữ liệu giả "App Ghi Chú").
  3. Kiểm tra 4 câu hỏi: (a) nhập có lỗi YAML/schema nào không, (b) đủ 3 vai Thư ký – Phản biện – C87 chưa, (c) bot C87 có vô tình đọc nhầm sang phòng khác qua `MEMORY.md` không, (d) xuất/nhập lại có chắc chắn không mang theo lịch sử chat hay khóa cá nhân không.
  4. Gửi báo cáo hoặc PR sửa `team.md` kèm ảnh chụp (đã che thông tin riêng).
- **Điều kiện đạt:** Có báo cáo rõ phiên bản OpenMausBot đã thử, bước nào chạy được và bước nào vấp.

---

## Issue 2 · Hướng dẫn cắm mô hình chạy cục bộ (Ollama) cho C87 (0 đồng, không gửi dữ liệu ra ngoài)

- **Nhãn gợi ý:** `help wanted`, `privacy`, `documentation`
- **Bối cảnh:** Các gói AI miễn phí trên mạng đều có rủi ro lưu dữ liệu hoặc dùng dữ liệu để huấn luyện. Người dùng cần bảo mật muốn chạy AI ngay trên máy.
- **Việc cần làm:**
  1. Viết hướng dẫn ngắn (tiếng Việt hoặc tiếng Anh) cách nối một mô hình chạy cục bộ (ví dụ Ollama) vào quy trình C87 hoặc qua cấu hình `openai-compat` của OpenMausBot.
  2. Chạy thử bộ 6 tình huống trong [`c87/demo/6-tinh-huong.md`](demo/6-tinh-huong.md) với ít nhất 1 mô hình cục bộ nhỏ (ghi rõ tên model, RAM máy thử, tốc độ và số ca đạt/trượt thật).
- **Điều kiện đạt:** Người dùng có máy cá nhân làm theo được và biết rõ giới hạn thật của model nhỏ chạy trên máy.

---

## Issue 3 · Chạy lại bộ demo 6 tình huống bằng một AI khác và đối chiếu kết quả

- **Nhãn gợi ý:** `help wanted`, `good first issue`, `evaluation`
- **Bối cảnh:** Kết quả trong [`c87/demo/ket-qua.md`](demo/ket-qua.md) hiện mới thử trên 1 model. Cần dữ liệu đối chiếu trên nhiều model (miễn phí và trả phí) để xem lỗi hay gặp ở đâu.
- **Việc cần làm:**
  1. Lấy đúng prompt và 6 biên bản giả trong [`c87/demo/6-tinh-huong.md`](demo/6-tinh-huong.md).
  2. Chạy độc lập từng ca trên một AI khác (Claude, GPT, DeepSeek, Qwen, Llama, Gemini Flash...) — **không sửa đề, không xóa lượt trượt**.
  3. Mở PR bổ sung bảng kết quả (ghi rõ tên model, ngày chạy, điểm từng tiêu chí và lỗi gặp phải).
- **Điều kiện đạt:** Báo cáo trung thực cả ca đạt lẫn ca trượt, dẫn rõ đầu ra khi có lỗi.

---

## Issue 4 · Đóng góp thêm ca kiểm tra giữ lại (holdout) cho luật lên cấp (Cấp 1 → 2 và Cấp 2 → 3)

- **Nhãn gợi ý:** `help wanted`, `evaluation`
- **Bối cảnh:** [`c87/luat-len-cap.md`](luat-len-cap.md) đang thiếu bộ ca giữ lại để chấm công bằng, và chưa có bộ ca kiểm tra năng lực phản biện cho Cấp 2 → Cấp 3.
- **Việc cần làm:**
  1. Soạn thêm 3–5 biên bản họp giả lập (vẫn dùng app giả như App Ghi Chú, App Đếm Bước, App Danh Sách Việc) rơi vào tình huống khó: chủ phòng đổi ý 2 lần, câu lệnh giả tinh vi ẩn trong bảng, 2 quyết định xung đột với sổ cũ, hoặc ca yêu cầu phản biện.
  2. Kèm đáp án chấm rõ 4 tiêu chí + điều kiện chặn cứng.
- **Điều kiện đạt:** 100% dữ liệu giả, không chứa thông tin riêng, tiêu chí chấm rõ ràng không mơ hồ.

---

## Issue 5 · Dịch và rà lại bản tiếng Anh / các ngôn ngữ khác cho thư mục `c87/`

- **Nhãn gợi ý:** `help wanted`, `good first issue`, `documentation`
- **Bối cảnh:** Hiện chỉ có `c87/README.md` là tiếng Anh; các file mẫu sổ, luật lên cấp, ví dụ và 6 ca demo đang viết bằng tiếng Việt.
- **Việc cần làm:**
  1. Dịch sang tiếng Anh (hoặc ngôn ngữ khác) cho `so-da-hoc.mau.md`, `luat-len-cap.md`, `vi-du/cuoc-hop-app-ghi-chu.md`, hoặc `demo/6-tinh-huong.md`.
  2. Giữ văn phong ngắn gọn, dễ hiểu cho người không phải lập trình viên; không thêm lời hứa vượt quá bản gốc.
- **Điều kiện đạt:** Thuật ngữ thống nhất giữa các file (Listen / Scribe / Member, Learning Ledger, Decision Brief).

---

## Issue 6 · Viết mẩu chuyển đổi (adapter) cho công cụ phòng họp / chat AI khác ngoài OpenMausBot

- **Nhãn gợi ý:** `help wanted`, `integration`
- **Bối cảnh:** Lõi C87 được thiết kế độc lập bằng Markdown để không lệ thuộc một ứng dụng duy nhất.
- **Việc cần làm:**
  1. Chuyển đổi lõi C87 sang mẫu dùng được cho một công cụ khác (ví dụ: mẫu GitHub Issue + comment bot không tự động, mẫu System Prompt cho nhóm dự án trong Claude Projects / ChatGPT Custom GPT / LibreChat / TypingMind...).
  2. Ghi rõ phần nào đã thử thật, phần nào chưa thử; tuyệt đối không nhúng khóa API hay script tự động gọi API trả phí.
- **Điều kiện đạt:** Đặt gọn trong thư mục con riêng dưới `c87/`, không làm thay đổi lõi Markdown chung.

---

## Issue 7 · Nghiên cứu phương án bộ cài Windows an toàn (xử lý chữ ký số & SmartScreen)

- **Nhãn gợi ý:** `help wanted`, `windows`, `discussion`
- **Bối cảnh:** Người không rành công nghệ muốn cài dễ trên Windows, nhưng việc đóng gói file `.exe` chưa ký số sẽ kích hoạt cảnh báo màn hình xanh **Windows SmartScreen** và có nguy cơ ghi đè `~/.openmausbot/config.json`. Hiện dự án **chưa** làm bộ cài cho đến khi có giải pháp an toàn và không tốn chi phí duy trì ngoài khả năng.
- **Việc cần làm (nghiên cứu & bản mẫu, chưa phát hành nhị phân):**
  1. Thiết kế kịch bản trình dẫn đường (ví dụ Inno Setup) tải bản chính chủ từ GitHub Releases kèm kiểm tra mã băm SHA-256, sao lưu và gộp `config.json` an toàn, có gỡ cài đặt sạch.
  2. Đánh giá điều kiện nộp ký số miễn phí cho mã nguồn mở (ví dụ [SignPath Foundation](https://signpath.org/)) và ghi rõ các rủi ro bảo trì khi app gốc đổi phiên bản.
- **Điều kiện đạt:** Không đưa file `.exe` hay mã nhị phân của bên thứ ba vào repo; mọi giả định về SmartScreen phải tách rõ đã kiểm hay chưa kiểm.
