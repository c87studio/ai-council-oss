# Báo cáo của AI thực hiện

> Báo cáo giả lập. Các lệnh và kết quả là ví dụ, không phải bằng chứng từ một dự án thật.

**Mốc đầu `DEMO-A`:** Thêm ô tìm và trạng thái không có kết quả; chỉ lọc danh sách hiển thị. PR minh họa chứa ba tệp: `src/tim-tieu-de.js`, `src/danh-sach.js`, `test/tim-tieu-de.test.js`.

- **Đã chạy thử thật trong kịch bản:** `node --test` (3/3 ca: “Bữa sáng”, từ khóa trống, không có kết quả). Trên trình duyệt máy tính với hai ghi chú giả, tìm rồi xóa từ khóa; cả hai ghi chú xuất hiện trở lại. Bằng chứng minh họa: đầu ra lệnh và ghi chép thao tác tại `DEMO-A`.
- **Chưa kiểm:** riêng ca `di bo` / “Đi bộ” chưa có trong bộ kiểm. Chưa thử trên điện thoại vì không có thiết bị.

**Cập nhật sau phản hồi, `DEMO-B`:** Chuẩn hóa thêm `đ` thành `d`, bổ sung ca lỗi và chạy lại `node --test` (4/4 theo kịch bản). Không đổi phạm vi hay dữ liệu lưu trữ. Chuyển mốc mới cho AI rà soát lại; điện thoại vẫn chưa kiểm.
