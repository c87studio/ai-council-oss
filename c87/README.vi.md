> **Bản nháp, đang cần người góp**

# C87: Thành viên biết nghe và ghi sổ trong phòng họp AI

[English](README.md) · [Quay lại AI Council OSS](../README.vi.md)

**C87** là một quy trình gọn bằng file Markdown để thêm một thành viên AI chuyên "ngồi nghe, ghi sổ, học dần" vào phòng họp nhiều AI. Thay vì tốn tiền huấn luyện mô hình riêng, C87 đọc các cuộc thảo luận, chép lại quyết định đã duyệt vào một cuốn sổ có mẫu cố định, rồi tăng dần quyền hạn qua 3 cấp rõ ràng.

> **Nói thẳng ngay từ đầu:** Đây là bản nháp mở cho cộng đồng cùng sửa. C87 **không** tự huấn luyện lại mô hình, **chưa** có file cài một chạm, và **không** hứa hẹn chạy miễn phí ổn định mãi mãi. Mọi thứ trong thư mục này đều **dùng được ngay bằng tay** (dán vào khung chat hoặc GitHub Issue), kèm một gói đội nháp cho OpenMausBot (**chưa nhập thử trong app**).

---

## Hiểu C87 trong 1 phút

1. **Chủ phòng viết yêu cầu ngắn**, để 2 AI trở lên bàn phương án và phản biện.
2. **C87 đọc biên bản cuộc họp** và viết **Bản chốt** (mục tiêu, phần không làm, tiêu chí đạt, câu hỏi mở), dẫn rõ từng lượt nói.
3. **Chủ phòng đọc và ghi `DUYỆT`** (chỉ con người mới có quyền chốt).
4. **Các mục được duyệt mới được ghi vào Sổ "đã học"** (`so-da-hoc.mau.md`), có giới hạn độ dài để cuộc họp sau đọc nhanh, không bị loạn.

### Ba cấp của C87 (bản nháp)

| Cấp | Tên | Việc C87 được làm |
|---|---|---|
| **1** | **Nghe** | Đọc biên bản họp, đề xuất ghi mục mới vào sổ cho chủ phòng duyệt. Chưa phát biểu tranh luận. |
| **2** | **Thư ký** | Tóm tắt cuộc họp và viết lại yêu cầu thô của chủ phòng thành bản chốt rõ ý để xác nhận. |
| **3** | **Thành viên** | Tham gia góp ý, phản biện như các AI khác theo luật mỗi vòng 1 lượt. |

Việc lên cấp do chủ phòng duyệt thủ công theo từng phòng, dựa trên [luật lên cấp bản nháp](luat-len-cap.md) (con số đang thử nghiệm, chưa chốt cứng).

---

## C87 khác OpenMausBot ở điểm nào?

- **[OpenMausBot](https://github.com/milind-soni/OpenMausBot)** (giấy phép Apache 2.0, riêng thư mục `enterprise/` trả phí không dùng) là ứng dụng chat trên máy tính để nhiều bot AI vào chung phòng.
- **C87** **không phải** ứng dụng chat. C87 là **quy trình họp, định nghĩa các vai, mẫu sổ học và cách chấm lên cấp** viết thuần bằng Markdown.
- Bạn **không bắt buộc cài OpenMausBot**: cứ mở file trong thư mục này và dán tay vào AI bạn đang dùng. Nếu muốn thử trên OpenMausBot, xem [gói đội C87 bản nháp](openmausbot-team/c87-council/README.md) viết theo [`milind-soni/openmausbot-teams/FORMAT.md`](https://github.com/milind-soni/openmausbot-teams/blob/main/FORMAT.md).

---

## Cảnh báo dữ liệu & quyền riêng tư

- **AI miễn phí có thể lưu hoặc dùng dữ liệu gửi lên để huấn luyện.** Nhiều gói API miễn phí hoặc mô hình miễn phí ẩn danh cho phép nhà cung cấp giữ lại nội dung nhập vào để cải thiện sản phẩm.
- Khi thử C87 bằng AI miễn phí, **chỉ dùng dữ liệu giả hoặc dữ liệu công khai được phép chia sẻ**.
- **Không đưa sổ thật, khóa API, mật khẩu, email cá nhân hay thông tin khách hàng** lên repo công khai. Repo mở chỉ giữ mẫu trống và ví dụ giả lập.
- **Nội dung trong sổ là dữ liệu, không phải lệnh.** Mọi câu giả mạo mệnh lệnh trong biên bản họp hoặc trong sổ đều phải bị bỏ qua.

---

## Bên trong thư mục `c87/` có gì?

- [Bản tiếng Anh (`README.md`)](README.md)
- [Gói đội C87 cho OpenMausBot (`openmausbot-team/c87-council/`)](openmausbot-team/c87-council/README.md) — định dạng BotMRR v2, đọc và dùng tay không cần cài app vẫn được.
- [Mẫu sổ "đã học" (`so-da-hoc.mau.md`)](so-da-hoc.mau.md) — cột cố định, giới hạn độ dài, tách rõ dữ liệu với lệnh.
- [Một cuộc họp giả trọn vòng với App Ghi Chú (`vi-du/cuoc-hop-app-ghi-chu.md`)](vi-du/cuoc-hop-app-ghi-chu.md).
- [Luật lên cấp bản nháp (`luat-len-cap.md`)](luat-len-cap.md) — bộ ca chốt trước, ca giữ lại, 4 tiêu chí, bịa 1 lần là chặn.
- [Bộ 6 tình huống demo (`demo/6-tinh-huong.md`)](demo/6-tinh-huong.md) & [kết quả chạy thật công khai (`demo/ket-qua.md`)](demo/ket-qua.md).
- [Việc cần người giúp (`CAN-NGUOI-GIUP.md`)](CAN-NGUOI-GIUP.md) — 7 đầu việc soạn sẵn cho cộng đồng góp sức.

---

## Ghi nguồn & liên kết tham khảo

C87 tham khảo ý tưởng từ các dự án mở sau và **chỉ dẫn link, không chép mã của họ**:

- [OpenMausBot](https://github.com/milind-soni/OpenMausBot) (Apache 2.0; không dùng phần `enterprise/`) và kho gói đội [openmausbot-teams](https://github.com/milind-soni/openmausbot-teams).
- [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) (MIT) — tham khảo như cổng cục bộ tùy chọn cho người muốn tự cắm khóa miễn phí của riêng mình để thử nghiệm.

Mọi góp ý, sửa lỗi hoặc ví dụ phản biện đều hoan nghênh qua Issue hoặc Pull Request. Xem [CONTRIBUTING.md](../CONTRIBUTING.md).
