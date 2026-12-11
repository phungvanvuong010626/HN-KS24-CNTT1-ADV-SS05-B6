# Bàn giao: đổi giờ lịch đặt phòng

> Bản cũ chỉ ghi "Đang làm dở chức năng đổi giờ, giao diện ổn rồi. Làm tiếp nhé." nên hội thoại sau đã
> làm phần lưu bằng cách **sửa thẳng dòng cũ**. Màn hình chạy đúng nhưng mất lịch sử: lễ tân không còn
> thấy lịch 09:00 đã đặt ban đầu. Bản này bổ sung quyết định mà code không thể hiện.

## Mục tiêu

Người dùng đổi giờ một lịch ở màn "Lịch của tôi"; giờ mới được lưu, **và lịch cũ vẫn tra lại được**
trong cơ sở dữ liệu (ai đặt, giờ nào, bị đổi lúc nào).

## Đã xong (đã kiểm ngày 11/12/2026)

- Giao diện đổi giờ ở "Lịch của tôi" (nút "Đổi giờ", ô Từ/Đến, "Lưu giờ"/"Đóng"); thiếu giờ hoặc giờ kết thúc
  ≤ giờ bắt đầu → báo lỗi trên form.
- API `PATCH /api/bookings/:id/reschedule` body `{startTime, endTime}`: 400 dữ liệu sai, 404 không có lịch đang
  hiệu lực, 409 trùng giờ (cùng phòng, cùng ngày, không tính chính nó, không tính lịch đã hủy). Giao diện hiện
  lỗi 409 "Phòng đã có người đặt trong giờ này" (`evidence/ex06-05`).
- Tải lại trang vẫn thấy giờ mới.

## Còn lại

- ~~API đổi giờ ghi đè dòng cũ~~ → **đã sửa 11/12/2026** (hội thoại mới, chỉ đọc bản bàn giao này): nhánh `reschedule`
  hủy dòng cũ + tạo dòng mới trong một transaction. Đã kiểm trên giao diện: 3 → 4 dòng, dòng 09:00 còn và có
  `cancelled_at`; đổi sang giờ trùng báo lỗi, không thêm dòng (`evidence/ex06-10` → `ex06-16`).
- Không còn việc dở của chức năng đổi giờ. Danh sách chưa sắp lại theo giờ ngay sau khi đổi (chỉ sau khi tải lại) – nhỏ, chưa làm.

## Quyết định đã chốt (chị Linh – trước đây chưa ai ghi lại)

1. **Đổi giờ không được sửa dòng cũ.** Đánh dấu hủy lịch cũ: `cancelled_at = thời điểm đổi` (ISO), các cột khác
   của dòng cũ giữ nguyên.
2. **Tạo lịch mới** cùng `room_id`, `owner`, `title`, `date`, với giờ mới, `cancelled_at = NULL`.
3. Bước 1 và 2 trong **một transaction**: hoặc cả hai, hoặc không gì cả.
4. Giờ mới **trùng** → 409, **không thay đổi dữ liệu** (dòng cũ không bị hủy, không có dòng mới).
5. Trùng chỉ tính với lịch đang hiệu lực (`cancelled_at IS NULL`); không tính chính lịch đang đổi
   (đổi 09:00–10:00 sang 09:30–10:30 được).
6. API trả `200 {ok: true, booking}` với `booking` là **lịch mới** (id mới); giao diện thay lịch cũ bằng lịch này.
7. Danh sách và kiểm trùng đã lọc `cancelled_at IS NULL` → lịch cũ không hiện, giờ cũ đặt lại được. Không đổi phần này.

## Bước tiếp

Sửa nhánh `reschedule` trong `server/index.js` theo quyết định 1–6. Giao diện (`src/MyBookings.jsx`) đã dùng
`result.booking` nên không cần sửa, chỉ cần kiểm lại. Không làm thêm chức năng khác.

## Cách kiểm (bắt đầu từ dữ liệu mẫu: tắt server, xóa `server/data.db`, chạy lại)

1. `npm run show:bookings` → 3 dòng.
2. Đổi "Họp nhóm tuần" (id 1, Phòng Sen, 14/12, 09:00–10:00) sang 10:00–11:00 trên giao diện.
   - Màn hình hiện 10:00–11:00; F5 vẫn vậy.
   - `show:bookings` → **4 dòng**: id 1 vẫn 09:00–10:00 và có `cancelled_at`; id 4 là 10:00–11:00, `cancelled_at` null,
     cùng phòng/ngày/người/nội dung.
3. **Trùng giờ**: đặt Phòng Sen 14/12 11:00–12:00 (id 5), rồi đổi id 4 sang 10:30–11:30.
   - Giao diện báo "Phòng đã có người đặt trong giờ này".
   - `show:bookings` → vẫn 5 dòng, id 4 **không** bị hủy.
4. Đổi id 4 về 09:00–10:00 (chỉ trùng với id 1 đã hủy) → thành công, thêm dòng mới.
5. `npm run build` sạch.
