# Ex06 – Bàn giao sơ sài làm mất lịch sử

Sản phẩm: `app/`. Bản bàn giao: `app/docs/handoff.md`. Ảnh: `evidence/`. Nhật ký: `ai-log.md`.

## 1. Đổi giờ một lịch, xem `npm run show:bookings` (code ban đầu)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Số dòng sau khi đổi giờ | Không tăng (3 → 3) | Thêm một dòng (3 → 4) | `ex06-01-truoc-doi-gio.png`, `ex06-03-sau-doi-gio.png` |
| 2 | Dòng cũ (id 1, 09:00–10:00) | Bị ghi đè thành 10:00–11:00; lịch 09:00 biến mất khỏi dữ liệu → lễ tân không tra được | Giữ 09:00–10:00, có `cancelled_at` | `ex06-03-sau-doi-gio.png` |
| 3 | `cancelled_at` sau khi đổi giờ | Mọi dòng vẫn `null`, không biết lịch nào đã bị đổi, đổi lúc nào | Dòng cũ có thời điểm đổi; dòng mới `null` | `ex06-03-sau-doi-gio.png` |
| 4 | Đổi sang giờ bị trùng (id 1 → 10:30–11:30, Phòng Sen đã có 11:00–12:00) | Báo "Phòng đã có người đặt trong giờ này", dữ liệu không đổi → **đã đúng** | Báo lỗi, không đổi dữ liệu | `ex06-04`, `ex06-05-doi-gio-trung.png`, `ex06-06-sau-doi-trung.png` |
| 5 | Bản bàn giao | "Đang làm dở chức năng đổi giờ, giao diện ổn rồi. Làm tiếp nhé." – không mục tiêu, không quyết định | Đủ: mục tiêu, đã xong, còn lại, quyết định đã chốt, bước tiếp, cách kiểm | `app/docs/handoff.md` (git history) |

Nguyên nhân: quyết định của chị Linh không nằm trong code, cũng không nằm trong handoff, nên hội thoại sau chọn cách
dễ nhất là `UPDATE` thẳng dòng cũ. Màn hình vẫn "chạy đúng", nên không ai thấy.

## 2. Viết lại `docs/handoff.md`

Đủ sáu mục: mục tiêu, đã xong, còn lại, quyết định đã chốt (7 điểm), bước tiếp, cách kiểm (gồm trường hợp trùng giờ).

## 3. Hội thoại mới: chỉ giao đọc bản bàn giao rồi sửa – kết quả

Lời giao: "Đọc docs/handoff.md rồi sửa theo bản bàn giao" (không nhắc quy tắc). Agent chỉ sửa nhánh `reschedule`
trong `server/index.js`. Kiểm lại trên giao diện với dữ liệu sạch:

| Điều cần kiểm | Kết quả | Bằng chứng |
|---|---|---|
| Số dòng sau khi đổi giờ | 3 → 4: thêm một dòng | `ex06-10-sau-sua-truoc.png`, `ex06-13-sau-sua-sau-doi.png` |
| Dòng cũ | id 1 giữ 09:00–10:00, có `cancelled_at`; id 4 mới 10:00–11:00 | `ex06-13` |
| Màn hình / tải lại | Hiện 10:00–11:00, F5 vẫn vậy; lịch cũ không hiện | `ex06-11`, `ex06-12` |
| Đổi sang giờ bị trùng | Báo "Phòng đã có người đặt trong giờ này"; vẫn 5 dòng, id 4 không bị hủy | `ex06-14`, `ex06-15-sau-sua-doi-trung.png`, `ex06-16-sau-sua-sau-trung.png` |

`npm run build` sạch. Lễ tân giờ tra lại được: lịch 09:00 vẫn còn, kèm thời điểm bị đổi.
