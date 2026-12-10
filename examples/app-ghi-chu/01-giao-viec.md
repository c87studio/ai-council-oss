# Giao việc: Tìm ghi chú theo tiêu đề

**Mục tiêu:** Người dùng tìm nhanh ghi chú ngay trong danh sách, nhập có dấu hay không dấu đều được.

**Phạm vi:** Sửa giao diện danh sách và hàm tìm; không đổi nơi lưu dữ liệu, không thêm tài khoản hay dịch vụ. Làm trên nhánh minh họa `demo/tim-tieu-de`; mở PR, không tự gộp `main`.

**Duyệt phạm vi trước khi làm (giả lập):** Người phụ trách cho phép mở PR cho đúng thay đổi trên trình duyệt máy tính. Điện thoại không nằm trong tiêu chí bắt buộc vòng này; chưa duyệt gộp PR.

**Nghiệm thu:**
- `bua sang` tìm được “Bữa sáng”; `di bo` tìm được “Đi bộ”.
- Xóa từ khóa thì danh sách hiện đầy đủ. Từ khóa không khớp thì hiện “Không có ghi chú phù hợp”.
- Sau khi tìm và xóa từ khóa, ghi chú gốc vẫn nguyên; bộ lọc chỉ thay đổi cách hiển thị.

Dùng ghi chú giả trong hồ sơ thử. Báo rõ mốc mã, cách chạy, kết quả và phần chưa kiểm; không đưa khóa lên Git. Không dùng dịch vụ trả phí khi chưa được duyệt.
