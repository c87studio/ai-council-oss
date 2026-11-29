# Quy trình AI Council

## 1. Mở cuộc họp

Mỗi Issue chỉ giải quyết một quyết định. Ghi vấn đề, bối cảnh được phép chia sẻ, phạm vi, việc không làm, ngân sách và tiêu chí nghiệm thu. Chỉ định người duyệt và từng vai trò AI.

## 2. Đề xuất

AI đề xuất đưa tối đa ba phương án khả thi, khuyến nghị một phương án, giải thích chi phí, rủi ro và điều chưa biết. Tách bằng chứng đã kiểm tra với giả định. Chưa tự sửa mã.

## 3. Phản biện

AI thứ hai (ưu tiên khác nhà cung cấp) tìm lỗi logic, trường hợp biên, rủi ro và phương án thay thế. Đề xuất cách kiểm thử. Không chỉ trả lời đồng ý.

## 4. Tổng hợp

AI điều phối tóm tắt lựa chọn, bằng chứng, bất đồng và câu hỏi còn thiếu. Đánh số từng vòng đề xuất/phản biện trong comment theo dạng `[Vòng N/3]` để theo dõi được tiến trình. Sau tối đa ba vòng đề xuất/phản biện, chuyển người duy trì dự án quyết định nếu chưa thống nhất; nếu bất đồng không giải quyết được, trình bày bất đồng đó một cách trung thực. Có thể theo dõi trạng thái vòng đời bằng các label tùy chọn trong [labels](labels.vi.md).

## 5. Người duyệt quyết định

Người có thẩm quyền ghi DUYỆT / APPROVED kèm lựa chọn và phạm vi; hoặc SỬA LẠI / REVISE, HOÃN / DEFERRED, TỪ CHỐI / REJECTED cùng lý do. Kiểm tra đúng quyền của người duyệt; chữ DUYỆT đơn thuần không thay thế kiểm soát truy cập.

## 6. Giao việc và kiểm tra

AI thực thi chỉ làm đúng phạm vi đã duyệt. Tạo PR, dẫn Issue quyết định, ghi file thay đổi, lệnh test và kết quả thật, giới hạn chưa kiểm tra, rủi ro và phương án quay lại. Người có thẩm quyền duyệt PR theo quy định của dự án. Ghi lại quyết định và việc tiếp theo.

## Bằng chứng kiểm thử

Báo cáo từng tiêu chí nghiệm thu với đúng một trạng thái:

- **PASS** — tiêu chí đã được kiểm tra và kết quả quan sát được đáp ứng. Kèm lệnh hoặc thao tác kiểm tra và output liên quan.
- **FAIL** — tiêu chí đã được kiểm tra nhưng kết quả quan sát được không đáp ứng. Kèm bằng chứng và coi là blocker.
- **NOT TESTED** — tiêu chí chưa được kiểm chứng. Ghi rõ lý do (thiếu quyền, môi trường, thời gian). Tuyên bố không có trạng thái được coi là NOT TESTED.

Trước khi merge, mọi kết quả NOT TESTED trên tiêu chí nghiệm thu bắt buộc phải được kiểm thử bổ sung hoặc được người duy trì dự án chấp nhận rủi ro bằng văn bản. Các kiểm tra bắt buộc của dự án (CI, review bắt buộc, rà soát bảo mật) không thể bị bỏ qua bởi báo cáo của AI.

Không báo cáo PASS khi chưa có bằng chứng quan sát được. Không chạy dịch vụ trả phí hoặc lệnh phá hủy khi chưa được ủy quyền.

## Giới hạn

Bản này điều phối thủ công hoặc qua kết nối GitHub được cấp quyền. Chưa có AI tự gọi nhau, bot hoặc API điều phối. Không công khai dữ liệu riêng tư, bí mật, mã nguồn hoặc kế hoạch nội bộ. Nếu không có quyền truy cập, AI trả kết quả Markdown để người dùng đăng.
