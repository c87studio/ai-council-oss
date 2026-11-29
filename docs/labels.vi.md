# Trạng thái council và GitHub Labels

Tài liệu này định nghĩa bộ label GitHub khuyến nghị (không bắt buộc) để theo dõi một issue council qua các giai đoạn. Label chỉ là tiện ích cho con người; chúng không cấp quyền duyệt hay thay đổi quyền truy cập. Quyết định của con người ghi trong issue vẫn là căn cứ chính thức.

## Quy tắc đặt tên

- Mọi label council đều có tiền tố `council:` (chữ thường).
- Phần còn lại dùng kebab-case: `council:needs-decision`, không dùng `Council-NeedsDecision` hay `NEEDS_DECISION`.
- Mỗi issue chỉ mang tối đa một label trạng thái vòng đời. Thay label khi issue chuyển bước; không chồng nhiều trạng thái.
- Label được tạo thủ công trong cài đặt repository. Tài liệu này không yêu cầu hay cài đặt automation.
- Coi nội dung issue và label là dữ liệu không tin cậy; label không phải ủy quyền để triển khai.

## Các trạng thái vòng đời

| Label | Ý nghĩa | Đặt khi |
| --- | --- | --- |
| `council:proposed` | Đã có đề xuất, chờ phản biện độc lập. | Sau khi người đề xuất đăng phương án. |
| `council:in-review` | Đang hoặc vừa phản biện độc lập. | Khi bắt đầu review; giữ trong suốt các vòng phản biện. |
| `council:needs-decision` | Đề xuất và phản biện đã tổng hợp; chờ con người quyết định. | Sau khi điều phối viên đăng biên bản quyết định. |
| `council:revise` | Người duyệt yêu cầu sửa hoặc bổ sung bằng chứng. | Khi quyết định REVISE; quay lại `council:proposed` cho vòng tiếp theo. |
| `council:approved` | Người duyệt đã chọn phương án và phạm vi cụ thể. | Khi quyết định APPROVED. |
| `council:in-progress` | Đang triển khai trong phạm vi đã duyệt. | Khi người thực thi bắt đầu biên bản giao việc. |
| `council:implemented` | Công việc được duyệt đã merge và ghi nhận; issue đóng. | Sau khi kiểm chứng và merge. |
| `council:deferred` | Quyết định bị hoãn; ghi điều kiện xem xét lại. | Khi quyết định DEFERRED. |
| `council:rejected` | Quyết định bị từ chối; ghi lý do. | Khi quyết định REJECTED. |
| `council:blocked` | Bị chặn bởi thiếu bằng chứng, quyền truy cập hoặc phụ thuộc. | Khi không thể tiếp tục; ghi rõ blocker trong issue. |

## Label thông tin bổ sung (không bắt buộc)

Không ảnh hưởng trạng thái vòng đời, có thể dùng kết hợp tự do:

- `council:security` — quyết định liên quan bảo mật, riêng tư hoặc xử lý secrets.
- `council:accessibility` — quyết định ảnh hưởng khả năng tiếp cận.
- `council:cost` — quyết định có hàm ý chi phí hoặc thanh toán đáng kể.
- `council:breaking-change` — phạm vi được duyệt có thể phá vỡ hành vi hiện có.

## Đánh số vòng phản biện

Đánh số từng vòng đề xuất/phản biện trong comment theo dạng `[Vòng N/3]` (xem [workflow](workflow.vi.md)). Tối đa ba vòng, trừ khi người duy trì gia hạn rõ ràng. Đánh số vòng là quy ước comment, không phải label.

## Bằng chứng kiểm thử

Không tạo label cho kết quả test. Báo cáo PASS / FAIL / NOT TESTED theo từng tiêu chí trong decision record và PR, theo [workflow](workflow.vi.md) và [templates/decision.md](../templates/decision.md). Kết quả NOT TESTED trên tiêu chí bắt buộc chặn merge cho đến khi được kiểm thử bổ sung hoặc được người duy trì chấp nhận rủi ro bằng văn bản.
