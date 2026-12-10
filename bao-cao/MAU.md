# Báo cáo: [việc đã làm]

- Giao việc và quyết định đã duyệt: [liên kết]
- Nhánh, PR và SHA đã kiểm: [nhánh] · [PR] · [SHA]
- Thay đổi chính: [tệp và lý do]

## Đã chạy thử thật

| Mã tiêu chí | Trạng thái | Lệnh/thao tác và môi trường | Kết quả quan sát |
| --- | --- | --- | --- |
| TC-1 | [PASS hoặc FAIL] | [đã làm gì, ở đâu] | [kết quả; link bằng chứng đã bỏ thông tin nhạy cảm] |

## Chưa kiểm

| Mã tiêu chí | Trạng thái | Lý do | Cách kiểm tiếp |
| --- | --- | --- | --- |
| [mã] | NOT TESTED | [thiếu thiết bị, quyền hoặc dữ liệu mẫu] | [bước kiểm lại] |

Mỗi tiêu chí có một trạng thái. CI chưa chạy, lệnh dự kiến hoặc suy luận từ mã không tính là PASS. Nếu sửa sau phản hồi, ghi SHA mới và bài đã kiểm lại. Tiêu chí bắt buộc chưa kiểm phải được kiểm lại hoặc được người phụ trách chấp nhận rủi ro bằng văn bản trước khi gộp.

## Bàn giao

- Lỗi còn mở hoặc rủi ro: [mô tả]
- Cách quay lui: [bước hoặc ghi lý do không áp dụng]
- Cần người kiểm độc lập xem: [chỗ trọng tâm]

Không tự gộp `main`. Không đưa khóa hoặc bí mật lên Git. Không dùng dịch vụ trả phí khi chưa được duyệt.
