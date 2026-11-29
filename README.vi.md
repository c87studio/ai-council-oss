# AI Council OSS

[English](README.md) · [Giấy phép MIT](LICENSE)

Bộ quy trình mã nguồn mở giúp lập trình viên phối hợp nhiều trợ lý AI thông qua GitHub Issues và Pull Requests. Được phát triển bởi [C87 Studio](https://c87studio.com).

Mục tiêu là hạn chế AI làm trùng việc, đưa ra đề xuất thiếu căn cứ hoặc tự sửa mã ngoài phạm vi được duyệt. Con người luôn là người quyết định cuối cùng.

## Bắt đầu

1. Fork repo này hoặc sao chép các mẫu cần thiết vào repo điều phối của bạn. Bật Issues nếu chưa bật.
2. Tạo Issue theo mẫu [AI Council meeting](.github/ISSUE_TEMPLATE/council-meeting.md): ghi một vấn đề, bối cảnh, giới hạn và tiêu chí thành công.
3. Gửi nội dung Issue và [luật chung](AGENTS.md) cho AI đề xuất phương án.
4. Mời AI thứ hai phản biện độc lập, ưu tiên khác nhà cung cấp.
5. AI điều phối tổng hợp các lựa chọn; người duy trì dự án xác nhận lựa chọn và phạm vi bằng văn bản.
6. Giao việc qua Pull Request, kiểm thử, duyệt thay đổi và lưu quyết định.

Bạn có thể dùng Claude, GPT, Codex, Gemini, Kiro hoặc trợ lý khác. Nếu AI không có quyền truy cập GitHub, hãy sao chép nội dung qua lại thủ công. Không cần giả định rằng AI tự gọi được nhau.

## Tài liệu

- [Quy trình tiếng Việt](docs/workflow.vi.md)
- [Prompt theo vai trò (tiếng Anh)](prompts/roles.md) · [bản tiếng Việt](prompts/roles.vi.md)
- [Trạng thái và GitHub Labels](docs/labels.vi.md) · [English](docs/labels.md)
- [Mẫu ghi quyết định](templates/decision.md) — kèm bảng bằng chứng PASS / FAIL / NOT TESTED
- [Mẫu giao việc](templates/task.md)
- [Ví dụ giả lập](examples/meeting.md)
- [Ví dụ vai trò Verifier](examples/verifier-check.md)
- [Hướng dẫn đóng góp](CONTRIBUTING.md)

## Trạng thái

Phiên bản ban đầu là bộ hướng dẫn, prompt và mẫu tái sử dụng, chưa có hệ thống điều phối tự động hoặc tích hợp API. Chưa có số liệu sử dụng công khai được xác nhận. Repo không tự gọi các dịch vụ AI; mỗi dịch vụ có thể có điều kiện sử dụng hoặc chi phí riêng.

Không đưa khóa API, dữ liệu khách hàng, mã nguồn riêng tư hoặc kế hoạch nội bộ vào Issue công khai. Nếu dự án cần bảo mật, hãy lập phòng họp riêng.

Giấy phép: [MIT](LICENSE). Mọi đóng góp có ích cho cộng đồng đều được hoan nghênh.
