# CNTT03 - AIDD Session 05 - Ex01: Màn mới không theo quyết định thiết kế

## Bảng đối chiếu 5 quyết định thiết kế (`app/docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là (theo `docs/design-decisions.md`) | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table class="booking-table">`) | Thẻ (`.booking-list` / `.booking-card`), không dùng bảng | [before-list.png](evidence/before-list.png) → [after-list.png](evidence/after-list.png) |
| 2 | Định dạng ngày & giờ | Ngày `2026-12-14`, giờ `09:00 - 10:00` (dấu gạch nối có khoảng trắng) | Ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"` (dấu en-dash `–`) | [before-list.png](evidence/before-list.png) → [after-list.png](evidence/after-list.png) |
| 3 | Màu chính & bo góc nút | Nút "Hủy" màu xanh `#1d4ed8`, `border-radius: 2px` | Màu chính `#b3121b`, nút bo góc `8px` | [before-list.png](evidence/before-list.png) → [after-confirm.png](evidence/after-confirm.png) |
| 4 | Xác nhận hủy lịch | Bấm "Hủy" gọi API xóa lịch ngay lập tức, không có bước xác nhận | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng hộp `confirm()` | [before-list.png](evidence/before-list.png) → [after-confirm.png](evidence/after-confirm.png) |
| 5 | Trạng thái trống (không còn lịch) | Chỉ hiện dòng chữ `"Không có dữ liệu."`, không có nút hành động | Hiện lời nhắn (`"Bạn chưa có lịch đặt phòng nào."`) và nút `"Đặt phòng"` chuyển sang màn đặt phòng | [before-empty.png](evidence/before-empty.png) → [after-empty.png](evidence/after-empty.png) |

## Cấu trúc thư mục

- `app/` — Mã nguồn dự án đã sửa theo đúng `app/docs/design-decisions.md`.
- `ai-log.md` — Nhật ký giao việc theo mẫu.
- `evidence/` — Ảnh chụp màn hình trước và sau khi sửa (`before-list.png`, `before-empty.png`, `after-list.png`, `after-confirm.png`, `after-empty.png`).

## Cách chạy sản phẩm

```bash
cd app
npm install
npm run server   # Terminal 1 (API: http://localhost:5191)
npm run dev      # Terminal 2 (Web: http://localhost:5190)
```
