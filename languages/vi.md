# Telegram Bot ghi sổ · Hướng dẫn sử dụng

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · **Tiếng Việt** · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Ghi nhận thu nhập và chi phí theo tên. Xem sổ sách và quản lý quyền truy cập và cài đặt bot trong một bảng điều khiển dành riêng.

[Trang sản phẩm](https://krgbot.com/intl/vi/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_vi) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tất cả bot](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/vi.md)

## Tính năng

- Ghi nhận thu nhập, chi phí, tên và ghi chú. Đo lường số lượng trước khi ghi nếu cần thiết.
- Xem tất cả các mục nhập, từ 1 đến 7 ngày trước hoặc ghi chép cho một tên cụ thể.
- Hủy mục cuối cùng hoặc xoá một sổ sách nhóm đã chọn. Xem trước và xác nhận các hành động web trước.
- Chỉ định các nhà điều hành và kiểm soát truy cập và quyền truy cập theo nhóm.
- Sửa tên và lệnh của bot. Bot và trang web chia sẻ một sổ sách.

## Hướng dẫn sử dụng

### 1. Thao tác hằng ngày

Thêm bot vào nhóm với quyền gửi tin. Chủ sở hữu gửi 开始记账, người khác cần được cấp quyền. +100#货款 là thu, -50#运费 là chi, +1000 张三 ghi theo tên. +89\*6.3#货款 tính rồi ghi, 2+5\*3 chỉ tính. Kiểm tra số tiền, ghi chú và tổng bot trả về.

### 2. Tin nhắn và cài đặt

查账 xem tất cả, 查账3 xem ba ngày, 查账/张三 tìm tên hoặc ghi chú; số ngày 1–7. Nếu đổi lệnh trong cài đặt, dùng lệnh đã lưu. /start và /help hiện trong menu nếu đúng định dạng; lệnh tiếng Trung gửi trực tiếp không thêm dấu /. Điền lệnh trên web chỉ chuẩn bị, chưa thực thi.

### 3. Kiểm tra và phân quyền

Chọn nhóm hoặc nhập ID đã kiểm chứng, điền thu/chi, số tiền, ghi chú và hệ số tùy chọn, xem trước lệnh gốc rồi xác nhận. Kết quả web chỉ hiển thị trong quản trị, không gửi thêm vào nhóm. 撤回 xóa mục cuối, 清账 xóa sổ nhóm đã chọn. Người thao tác nhóm không được xóa sổ hay cấp quyền. Chỉ cấp khóa riêng cho người được phép; khóa đã thu hồi không hoạt động. Trạng thái chờ chưa phải đã hoàn tất.

## Câu hỏi thường gặp

### Lệnh web có gửi tin nhắn đến nhóm không?

Kết quả chỉ xuất hiện trong bảng điều khiển. Không có thông điệp bổ sung được gửi đến nhóm.

### Tại sao tôi không thấy sổ kế toán của nhóm?

Thêm bot vào nhóm. Người sở hữu hoặc người điều hành được ủy quyền phải bắt đầu ghi lại các mục nhập. Sau đó tải lại danh sách nhóm.

### Các nhà điều hành nhóm có thể quản lý mọi nhóm không?

Họ chỉ có thể truy cập các nhóm được chỉ định. Họ không thể xóa sổ sách, thay đổi cài đặt toàn cầu hoặc quản lý quyền truy cập.

### Dữ liệu có được chia sẻ với bot tất cả trong một không?

Không. Mỗi bot kế toán có sổ sách và quyền riêng của nó.
