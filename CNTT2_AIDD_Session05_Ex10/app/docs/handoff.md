# Tài liệu bàn giao (`docs/handoff.md`)

## 1. Hiện trạng mã nguồn
- Đã hoàn tất và commit **Việc 1** (commit `5496d01`: thêm ô tìm kiếm theo nội dung không phân biệt hoa/thường tại `src/MyBookings.jsx` và `src/styles.css`, hiển thị `"Không tìm thấy lịch phù hợp"` khi không khớp).
- Hai việc còn lại (**Việc 2** và **Việc 3**) **chưa triển khai** trên `starter-booking-app`, hoàn toàn độc lập với nhau và cần được thực hiện ở **hai hội thoại riêng**, kiểm tra và commit thành **hai commit tách biệt**.

---

## 2. Việc 2: Hiện số lịch của mỗi phòng theo ngày chọn được ở màn "Phòng họp"

- **Trạng thái hiện tại:** Chưa làm (`server/index.js` mới trả về `SELECT * FROM rooms` ở `GET /api/rooms`; `src/Rooms.jsx` chỉ hiển thị tên phòng, sức chứa và nút `"Đặt phòng này"`).
- **Phạm vi tệp được phép sửa:** `server/index.js`, `src/Rooms.jsx` (và `src/styles.css` nếu cần căn chỉnh bộ chọn ngày/nhãn số lịch). Không sửa `src/MyBookings.jsx`, `src/BookingForm.jsx`, `src/main.jsx`.
- **Yêu cầu đã chốt (bao gồm yêu cầu của chị Linh):**
  1. Ở màn `"Phòng họp"`, bổ sung ô chọn ngày (`<input type="date">`), **ngày mặc định là `2026-12-14` (`14/12/2026`)**.
  2. Mỗi thẻ phòng hiển thị thêm **số lịch đặt của phòng đó trong ngày đang chọn**.
  3. **Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm** vào số lịch.
  4. Mở rộng API trong `server/index.js` (ví dụ `GET /api/rooms?date=YYYY-MM-DD` trả thêm `bookingCount` theo ngày, hoặc giữ mặc định `2026-12-14` nếu thiếu tham số `date`), vẫn giữ tương thích cho các caller cũ chỉ đọc `id`, `name`, `capacity`.
  5. Khi đổi ngày trên giao diện, số lịch trên từng thẻ phòng phải cập nhật đúng theo dữ liệu API; giữ nguyên nút `"Đặt phòng này"` và luồng chuyển sang form đặt phòng.
- **Lời giao đề xuất cho hội thoại mới:**
  > Thực hiện Việc 2 trên dự án này: chỉ sửa `server/index.js` và `src/Rooms.jsx` (cùng `src/styles.css` nếu cần). Bổ sung bộ chọn ngày ở màn "Phòng họp" với ngày mặc định `2026-12-14` (`14/12/2026`), và hiển thị số lịch đặt của từng phòng trong ngày đang chọn lấy từ backend (`GET /api/rooms?date=...`). Tuyệt đối không đếm các lịch đã hủy (`cancelled_at IS NOT NULL`). Giữ nguyên chức năng `"Đặt phòng này"`, không sửa `MyBookings.jsx` hay tiêu đề ở `main.jsx`. Chạy `npm run build`, kiểm tra thử với ngày `2026-12-14`, `2026-12-15`, ngày trống, và sau khi hủy một lịch, rồi commit riêng việc này.
- **Cách kiểm trước khi commit:**
  - Chạy `npm run server` và `npm run dev`, mở tab `"Phòng họp"`: ngày mặc định là `2026-12-14` (`Phòng Sen`: 1, `Phòng Trúc`: 1, `Phòng Mai`: 0 theo dữ liệu seed).
  - Đổi sang `2026-12-15` (`Phòng Mai`: 1), hủy lịch `"Demo cho khách"` ở `Lịch của tôi` rồi quay lại `Phòng họp` kiểm tra `2026-12-15` thấy `Phòng Mai` giảm về `0`.
  - Chạy `npm run build` thành công rồi commit riêng cho Việc 2.

---

## 3. Việc 3: Đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới"

- **Trạng thái hiện tại:** Chưa làm (`src/main.jsx` dòng 10 đang đặt `TITLES.book = 'Đặt phòng họp'`).
- **Phạm vi tệp được phép sửa:** Chỉ `src/main.jsx` (`TITLES.book`). Không sửa `src/Rooms.jsx`, `src/MyBookings.jsx`, `src/BookingForm.jsx`, `server/index.js`.
- **Yêu cầu đã chốt:**
  1. Đổi tiêu đề `<h1>` hiển thị khi ở màn đặt phòng (`TITLES.book`) thành `'Đặt phòng mới'`.
  2. Giữ nguyên nhãn nút điều hướng, các tiêu đề màn khác (`Phòng họp`, `Lịch của tôi`) và toàn bộ hành vi form đặt phòng.
- **Lời giao đề xuất cho hội thoại mới:**
  > Thực hiện Việc 3 trên dự án này: chỉ sửa `TITLES.book` trong `src/main.jsx` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`. Không thay đổi các màn khác hoặc backend. Chạy `npm run build`, kiểm tra lại tiêu đề `<h1>` khi bấm tab `"Đặt phòng"` và khi bấm `"Đặt phòng này"` từ màn `"Phòng họp"`, rồi commit riêng việc này.
- **Cách kiểm trước khi commit:**
  - Bấm tab `"Đặt phòng"` và bấm `"Đặt phòng này"` từ màn `"Phòng họp"`, kiểm tra `<h1>` hiển thị `"Đặt phòng mới"` và vẫn đặt được phòng bình thường.
  - Chạy `npm run build` thành công rồi commit riêng cho Việc 3.
