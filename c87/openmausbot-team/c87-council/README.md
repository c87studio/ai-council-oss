# Gói đội C87 cho OpenMausBot (`c87-council`)

> **Trạng thái:** Bản nháp theo định dạng **BotMRR Markdown v2** (`FORMAT.md` của [`milind-soni/openmausbot-teams`](https://github.com/milind-soni/openmausbot-teams/blob/main/FORMAT.md)). **Chưa nhập thử thật trong ứng dụng OpenMausBot** và **chưa gửi PR** lên `openmausbot-teams`.

## Trong thư mục này có gì?

```text
c87-council/
├── team.md                        # Định nghĩa 3 vai: Thư ký, Phản biện, C87 (Nghe)
├── skills/
│   └── c87-listen-log/
│       └── SKILL.md               # Kỹ năng nghe & ghi sổ của C87 Cấp 1
└── README.md                      # File này
```

## Hai cách dùng

1. **Dùng ngay bằng tay (không cần cài OpenMausBot):**
   - Mở [`team.md`](team.md) và [`skills/c87-listen-log/SKILL.md`](skills/c87-listen-log/SKILL.md).
   - Dán phần vai tương ứng vào AI bạn đang dùng (hoặc chạy lần lượt từng vai trên GitHub Issue).
2. **Thử nhập vào OpenMausBot (đang cần cộng đồng kiểm thử — xem Issue 1 trong `CAN-NGUOI-GIUP.md`):**
   - Tải bản chính thức từ [OpenMausBot Releases](https://github.com/milind-soni/OpenMausBot/releases).
   - Dùng tính năng nhập đội và chỉ thử bằng dữ liệu giả ("App Ghi Chú").
   - Báo lại nếu phát hiện lỗi schema hoặc bot đọc nhầm bộ nhớ giữa các phòng.

## Lưu ý an toàn

- Gói này **không** chứa lịch sử chat, **không** chứa sổ thật, **không** chứa khóa API và **không** bật tác vụ chạy tự động (`routines: []`).
- Chỉ dẫn link tới OpenMausBot (Apache 2.0, không dùng phần `enterprise/`), không chép mã nguồn của họ.
