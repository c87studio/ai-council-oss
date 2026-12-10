# Phản hồi kiểm độc lập: [việc cần kiểm]

- Người kiểm: [vai trò; AI/model thực tế nếu biết]
- Đối chiếu: [giao việc] · [báo cáo] · [PR] · [nhánh đích ← nhánh làm]
- SHA đã xem: [base SHA] · [head SHA]

## Phạm vi đã kiểm

Xác nhận đúng repo, nhánh đích, nhánh làm và SHA đang ở đầu PR. Xem toàn bộ thay đổi của PR, kể cả tệp sinh tự động và cấu hình nếu có. Nếu không xem được toàn bộ, ghi rõ phần thiếu và chưa kết luận đạt.

| Mã tiêu chí hoặc tệp:dòng | Trạng thái | Bằng chứng hoặc lý do chưa kiểm | Việc cần làm |
| --- | --- | --- | --- |
| [mã/vị trí] | [PASS / FAIL / NOT TESTED] | [lệnh/kết quả thực tế, hoặc lý do] | [bước sửa/kiểm lại] |

## Kết luận

- [Có lỗi chặn / Không thấy lỗi chặn trong phần đã kiểm / Chưa đủ bằng chứng]
- Sau khi sửa: [SHA mới, lỗi nào đã kiểm lại, kết quả; kiểm thêm phần mới đổi]
- Việc cần người phụ trách quyết: [tiêu chí bắt buộc chưa kiểm hoặc rủi ro còn lại]

Nhận xét của AI không phải phê duyệt. Không tự gộp `main`. Không đưa khóa lên Git. Không dùng dịch vụ trả phí khi chưa được duyệt.
