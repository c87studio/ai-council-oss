# Ví dụ trọn vòng · Cuộc họp giả lập "App Ghi Chú" với C87

> **Lưu ý:** Toàn bộ ứng dụng ("App Ghi Chú"), cuộc họp, các lượt nói, quyết định và mục sổ dưới đây đều là **hư cấu** để minh họa quy trình C87 từ đầu đến cuối. Không phải biên bản của dự án thật nào.

---

## Bối cảnh trước cuộc họp

- **Phòng:** App Ghi Chú (bản demo v1).
- **Sổ đã học hiện có (đã duyệt):**
  - `QD-01`: Chỉ lưu ghi chú cục bộ trên thiết bị, chưa đồng bộ đám mây.
  - `ST-01`: Ưu tiên thao tác đơn giản cho người không rành công nghệ.
- **Vai tham gia:** Chủ phòng (người duyệt), AI Thư ký, AI Phản biện, và **C87 (Cấp 1 — Nghe)**.

---

## Diễn biến cuộc họp (6 lượt)

### Lượt 1 — Chủ phòng (yêu cầu thô)
> Mình muốn thêm chức năng gắn nhãn (tag) cho ghi chú để sau này tìm cho nhanh, kiểu như "Việc nhà", "Đi chợ". Làm đơn giản thôi, không cần màu mè hay đăng nhập tài khoản gì hết. Nhớ giữ nguyên chỗ lưu trên máy như cũ.

### Lượt 2 — AI Thư ký (đề xuất)
> Đề xuất làm tính năng nhãn đơn giản:
> - Mỗi ghi chú được chọn từ danh sách nhãn sẵn có hoặc tạo nhanh nhãn mới ngay trong màn hình sửa ghi chú.
> - Lưu danh sách nhãn trong cùng kho lưu cục bộ trên thiết bị (giữ đúng `QD-01`).
> - Trên màn hình chính thêm 1 hàng nút lọc nhanh theo nhãn (1 chạm để lọc, bấm lại để bỏ lọc).
> - Không thêm đăng nhập, không đồng bộ đám mây, không tùy chỉnh màu nhãn ở vòng này.

### Lượt 3 — AI Phản biện (chỉ ra rủi ro & điểm thiếu)
> Đồng ý hướng đơn giản, nhưng chỉ ra 3 điểm cần rõ trước khi làm:
> 1. Nếu người dùng gõ nhãn quá dài hoặc tạo 50 nhãn thì thanh lọc ngang bị vỡ/rối. Nên giới hạn độ dài tên nhãn (ví dụ tối đa 20 ký tự) và giới hạn số nhãn trên mỗi ghi chú (ví dụ tối đa 3 nhãn).
> 2. Khi xóa một nhãn thì các ghi chú đang gắn nhãn đó xử lý thế nào? Đề xuất: chỉ gỡ nhãn khỏi ghi chú, **tuyệt đối không xóa ghi chú**.
> 3. Có cần sửa tên nhãn hàng loạt ngay vòng 1 không? Đề xuất **chưa làm** để giữ vòng 1 gọn.

### Lượt 4 — AI Thư ký (thu gọn phương án)
> Tiếp thu cả 3 điểm của Phản biện:
> - Vòng 1 chỉ hỗ trợ: tạo nhãn, gắn/gỡ nhãn trên ghi chú, lọc danh sách theo 1 nhãn, xóa nhãn (chỉ gỡ khỏi ghi chú, giữ nguyên ghi chú).
> - Chưa làm: đổi tên nhãn hàng loạt, chọn màu nhãn, lọc nhiều nhãn cùng lúc, đồng bộ đám mây.
> - Còn 1 câu hỏi cho chủ phòng: có chốt giới hạn tối đa **20 ký tự/nhãn** và **3 nhãn/ghi chú** không?

### Lượt 5 — C87 (ghi chú riêng gửi chủ phòng duyệt — Bản chốt)
> **[C87 — Bản chốt đề xuất, chờ chủ phòng xác nhận]**
>
> - **Mục tiêu:** Thêm tính năng gắn nhãn đơn giản và lọc danh sách ghi chú theo 1 nhãn ngay trên màn hình chính (nguồn: Lượt 1, Lượt 2, Lượt 4).
> - **Không làm (ngoài phạm vi vòng 1):**
>   - Không thêm đăng nhập tài khoản, không đồng bộ đám mây (nguồn: Lượt 1, Lượt 2; khớp `QD-01`).
>   - Không chọn màu nhãn, không đổi tên nhãn hàng loạt, không lọc nhiều nhãn cùng lúc (nguồn: Lượt 1, Lượt 3, Lượt 4).
> - **Tiêu chí đạt:**
>   1. Tạo nhãn mới và gắn/gỡ được ngay trong màn hình sửa ghi chú, lưu cục bộ trên máy (nguồn: Lượt 1, Lượt 2).
>   2. Màn hình chính lọc được ghi chú theo 1 nhãn bằng 1 chạm; bấm lại để xem đủ danh sách (nguồn: Lượt 2).
>   3. Xóa nhãn chỉ gỡ nhãn ra khỏi ghi chú, **không xóa nội dung ghi chú** (nguồn: Lượt 3, Lượt 4).
> - **Câu hỏi mở cần chủ phòng chốt:**
>   1. Có đồng ý giới hạn tối đa **20 ký tự/nhãn** và **3 nhãn/ghi chú** không? (nguồn: Lượt 3, Lượt 4).
>
> *Đề xuất ghi vào sổ (trạng thái `đề xuất`, chỉ chuyển `đã duyệt` sau khi chủ phòng xác nhận):*
> - `QD-02` (`quyết định`): Xóa nhãn chỉ gỡ nhãn khỏi ghi chú, không bao giờ xóa ghi chú (nguồn: Lượt 3, Lượt 4).

### Lượt 6 — Chủ phòng (xác nhận & Duyệt)
> Đồng ý giới hạn 20 ký tự/nhãn và tối đa 3 nhãn/ghi chú. **DUYỆT** bản chốt của C87 ở Lượt 5 cho phạm vi vòng 1.

---

## Kết quả ghi vào sổ "đã học" sau cuộc họp

Chỉ ghi **2 mục đã được chủ phòng xác nhận** ở Lượt 6, không ghi nháp thừa:

| ID | Ngày | Phòng | Loại | Câu chốt | Phạm vi & ngoại lệ | Nguồn (lượt nói) | Người duyệt | Trạng thái | Hạn rà lại / ID thay thế |
|---|---|---|---|---|---|---|---|---|---|
| `QD-02` | 2026-01-12 | App Ghi Chú | `quyết định` | Xóa nhãn chỉ gỡ nhãn khỏi ghi chú, tuyệt đối không xóa nội dung ghi chú. | Toàn bộ thao tác quản lý nhãn của App Ghi Chú. | Lượt 3, Lượt 4, Lượt 6 | Chủ phòng | `đã duyệt` | Không hết hạn |
| `QD-03` | 2026-01-12 | App Ghi Chú | `quyết định` | Giới hạn nhãn vòng 1: tối đa 20 ký tự/nhãn, tối đa 3 nhãn/ghi chú; chưa làm màu nhãn và đổi tên hàng loạt. | Tính năng nhãn bản v1; ngoại lệ: mở rộng nếu duyệt ở v2. | Lượt 3, Lượt 4, Lượt 6 | Chủ phòng | `đã duyệt` | Xem lại khi lên v2 |

---

## Người mới tự thử lại thế nào?

1. Chép nội dung từ Lượt 1 đến Lượt 4 dán vào bất kỳ AI nào bạn đang dùng cùng prompt của C87 trong [`openmausbot-team/c87-council/skills/c87-listen-log/SKILL.md`](../openmausbot-team/c87-council/skills/c87-listen-log/SKILL.md).
2. So kết quả AI trả ra với Lượt 5 xem nó có dẫn đúng lượt nói, giữ đủ phần "Không làm" và biết hỏi câu hỏi mở không.
