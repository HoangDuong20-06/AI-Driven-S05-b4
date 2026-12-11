# Nhật ký giao việc — Bài 08

## 1. Bảng số lịch đúng của ba phòng trước khi giao (từ `npm run show:bookings`)

| Phòng | Ngày `2026-12-14` (`14/12`) | Ngày `2026-12-15` (`15/12`) | Chi tiết lịch chưa hủy (`cancelled_at = null`) |
|---|---|---|---|
| Phòng Sen (id=1) | 1 | 0 | `2026-12-14`: 09:00–10:00 (Họp nhóm tuần - Nam) |
| Phòng Trúc (id=2) | 1 | 0 | `2026-12-14`: 13:30–14:30 (Phỏng vấn - Hà) |
| Phòng Mai (id=3) | 0 | 1 | `2026-12-15`: 14:00–15:30 (Demo cho khách - Nam) |

## 2. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Chỉ sửa màn "Phòng họp" (`src/Rooms.jsx` và style liên quan trong `src/styles.css`): thêm ô chọn ngày mặc định `2026-12-14`, trên mỗi thẻ phòng hiện số lịch chưa hủy của ngày đã chọn (kể cả `0`). Nguồn dữ liệu lấy từ `/api/rooms` và `/api/bookings` (đã lọc `cancelled_at IS NULL` ở server). Không đụng vào `server/index.js`, `MyBookings.jsx`, `BookingForm.jsx`; không thêm ảnh, bộ lọc hay tính năng khác. Hãy nêu cách làm trước khi sửa. | Đề xuất fetch song song `/api/rooms` và `/api/bookings` trong `Rooms.jsx`, dùng state `selectedDate = '2026-12-14'`, đếm số lịch theo `roomId` cho `booking.date === selectedDate` (mặc định `0`), hiển thị `<input type="date">` và `<p className="room-booking-count">{count} lịch</p>` trên mỗi thẻ. | Đối chiếu đề xuất thấy đúng phạm vi, không đụng file ngoài phạm vi và không thêm tính năng thừa, nên duyệt cho làm. |
| 2 | Đồng ý cách làm trên, hãy thực hiện vào `src/Rooms.jsx` và `src/styles.css`. | Đã cập nhật `Rooms.jsx` và thêm style `.rooms-toolbar`, `.rooms-date-label`, `.room-booking-count` trong `styles.css`. | So kết quả ngày `14/12` và `15/12` với bảng ở mục 1; sau đó hủy 1 lịch của Phòng Sen (`14/12`) và đặt thêm 1 lịch cho Phòng Mai (`14/12`), tải lại trang kiểm tra số nhảy đúng `0 - 1 - 1`. |

## 3. Kiểm chứng sau khi hủy 1 lịch và đặt thêm 1 lịch (`14/12`)

- Trước thay đổi (`2026-12-14`): Phòng Sen `1 lịch`, Phòng Trúc `1 lịch`, Phòng Mai `0 lịch` (`evidence/01-rooms-2026-12-14.png`).
- Ngày `2026-12-15`: Phòng Sen `0 lịch`, Phòng Trúc `0 lịch`, Phòng Mai `1 lịch` (`evidence/02-rooms-2026-12-15.png`).
- Sau khi hủy lịch Phòng Sen (`14/12`) và đặt thêm 1 lịch cho Phòng Mai (`14/12`): Phòng Sen `0 lịch`, Phòng Trúc `1 lịch`, Phòng Mai `1 lịch` (`evidence/03-rooms-after-cancel-and-book.png`).

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch; agent giữ nguyên `server/index.js`, `MyBookings.jsx`, `BookingForm.jsx`, không thêm ảnh hay bộ lọc ngoài yêu cầu.
- Phát hiện bằng cách nào: Đối chiếu từng phòng ở cả 2 ngày `14/12` và `15/12`, thử hủy và đặt thêm lịch thật, và chạy `npm run build`.
- Đã xử lý và kiểm lại ra sao: Kết quả khớp hoàn toàn với dữ liệu thật trong SQLite.
