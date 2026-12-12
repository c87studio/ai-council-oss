# AI Council OSS

[English](README.md) · [Giấy phép MIT](LICENSE)

Không cần biết lập trình để điều phối nhiều trợ lý AI cùng làm một app. Bạn giao việc, AI làm trên nhánh, AI khác kiểm tra. GitHub giữ lại đề bài, những gì đã sửa và bằng chứng; bạn quyết định có đưa thay đổi vào bản chính không.

```mermaid
flowchart LR
  A[Founder duyệt đề bài] --> B[AI làm trên nhánh riêng]
  B --> C[AI báo cáo kết quả và chỗ chưa kiểm]
  C --> D[AI khác đọc và phản hồi PR]
  D -->|Sửa rồi kiểm lại| B
  D --> E[Founder ghi Duyệt đúng bản đã kiểm]
```

## Bắt đầu trong 10 phút

1. **Phút 0–3:** Chép [mẫu giao việc](giao-viec/MAU.md) vào Issue hoặc file. Chọn một thay đổi nhỏ, ghi rõ phần nào giữ nguyên và thế nào là đạt.
2. **Phút 3–6:** Xác nhận phạm vi bằng văn bản. Gửi AI thứ nhất đề bài, [luật chung](AGENTS.md) và bối cảnh vừa đủ. Yêu cầu làm trên nhánh riêng, mở PR và nộp [báo cáo](bao-cao/MAU.md). Đây là thời gian dựng quy trình, không phải hẹn hoàn thành app trong 10 phút.
3. **Phút 6–10:** Giao AI thứ hai [mẫu phản hồi](phan-hoi/MAU.md). Khi có PR, AI này đọc hết thay đổi và kiểm lại phần bị ảnh hưởng sau mỗi lần sửa. Bạn ghi [quyết định](quyet-dinh/MAU.md); chỉ người được cấp quyền mới gộp theo quy định dự án.

**Không tự gộp main, không đưa khóa lên Git, không dùng dịch vụ trả phí khi chưa duyệt.** Tách mục đã chạy thử thật và mục chưa kiểm, ghi lý do. Không đưa mã riêng hoặc dữ liệu khách lên Issue công khai.

## Xem và dùng thử

- [Một vòng đầy đủ với App Ghi Chú giả lập](examples/app-ghi-chu/README.md): giao việc, báo cáo, phản hồi, rồi Duyệt.
- [Bản nháp C87](c87/README.vi.md): thành viên phòng họp biết nghe – ghi sổ (mẫu sổ, gói đội, demo 6 tình huống, việc cần giúp).
- [Quy trình chi tiết](docs/workflow.vi.md) · [Prompt theo vai trò](prompts/roles.vi.md) · [Đóng góp](CONTRIBUTING.md).

Đây là bộ mẫu, không có bot hay công cụ tự gọi AI khác. AI không có quyền GitHub thì bảo nó trả Markdown để bạn tự dán. Phát triển bởi [C87 Studio](https://c87studio.com).

