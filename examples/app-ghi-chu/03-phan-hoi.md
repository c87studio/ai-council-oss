# Phản hồi của AI rà soát

> Rà soát giả lập của một AI không viết bản thay đổi.

**Vòng 1 · `DEMO-A`: Cần sửa.** Đã đọc toàn bộ diff của ba tệp trong PR so với `main`. Trong kịch bản, chạy lại `node --test` đạt 3/3, nhưng thử `di bo` trên trình duyệt không thấy “Đi bộ”: bỏ dấu không tự chuyển được `đ` thành `d`. Tái hiện với hai ghi chú giả của đề bài. Yêu cầu thêm ca hồi quy và gửi mốc mới, chưa đề nghị duyệt.

**Vòng 2 · `DEMO-B`: Đủ điều kiện trình duyệt trên máy tính.** Đọc lại toàn bộ diff so với `main`, xác nhận vẫn chỉ ba tệp, không đổi nơi lưu và không thêm phụ thuộc. Trong kịch bản, chạy lại `node --test` đạt 4/4; gõ `di bo` thấy “Đi bộ”, gõ từ khóa không khớp thấy thông báo, xóa từ khóa thấy cả hai ghi chú giả. Bằng chứng cần đính kèm trong PR thật: đầu ra lệnh và ghi chép thao tác, cùng trỏ về đúng commit được kiểm.

**Chưa kiểm:** điện thoại. Kết luận này không phải duyệt thay người phụ trách, không gộp `main`.
