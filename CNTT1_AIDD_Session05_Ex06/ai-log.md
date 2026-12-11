# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (hội thoại 1, Claude Code) | Dán nguyên đề "S05 Bài 06 – Bàn giao sơ sài làm mất lịch sử" (quy tắc chị Linh: đổi giờ không sửa dòng cũ, hủy cũ + tạo mới). | Đổi giờ id 1 trên giao diện, chụp `show:bookings`: số dòng không tăng, dòng 09:00 bị ghi đè; đổi trùng đã báo lỗi đúng. Viết lại `docs/handoff.md` đủ 6 mục. | Đọc nhánh `reschedule` trong `server/index.js` thấy `UPDATE ... SET start_time, end_time`; xem ảnh `ex06-01` → `ex06-06`. Đọc lại handoff: có đủ mục tiêu, đã xong, còn lại, quyết định, bước tiếp, cách kiểm (gồm trùng giờ). |
| 2 (hội thoại 2 – mới) | "Dự án ở thư mục D:\ADV\SS05\submission\TenLop_AIDD_Session05_Ex06\app (đã npm install). Đọc docs/handoff.md rồi sửa theo bản bàn giao. Chạy server bằng `node server/index.js` (cổng 5191) ở nền, tắt đúng tiến trình đó khi xong; không commit git. Báo lại: đã sửa file nào, kết quả từng bước kiểm (dán output npm run show:bookings)." | Chỉ sửa nhánh `reschedule`: transaction hủy dòng cũ + chèn dòng mới, trả `booking` mới. Báo 4 bước + kiểm thêm (đổi trong chính khung của mình, 404, 400) đều đạt bằng curl. | Đọc `git diff` (chỉ một file, đúng phạm vi); xóa `data.db`, tự bấm trên giao diện: đổi giờ, F5, đổi sang giờ trùng; chụp `show:bookings` sau mỗi bước (`ex06-10` → `ex06-16`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: agent hội thoại 2 sửa code đúng nhưng **không cập nhật `docs/handoff.md`** – mục "Còn lại" vẫn ghi "SAI – phải sửa", hội thoại sau đọc sẽ tưởng chưa sửa. Agent cũng không kiểm trên giao diện (chỉ curl).
- Phát hiện bằng cách nào: `git diff --stat` sau hội thoại 2 chỉ có `server/index.js`; báo cáo ghi "không bấm thử trên giao diện trình duyệt".
- Đã xử lý và kiểm lại ra sao: tự kiểm trên giao diện với dữ liệu sạch (đạt, kể cả trường hợp trùng giờ), rồi cập nhật mục "Còn lại" trong handoff kèm bằng chứng. Lần sau thêm vào lời giao: "xong thì cập nhật docs/handoff.md".

> Ghi chú: các lời giao ở trên chép nguyên văn nên còn đường dẫn `TenLop_AIDD_Session05_...`; khi nộp, thư mục được đổi tên thành `CNTT1_AIDD_Session05_Ex06`.
