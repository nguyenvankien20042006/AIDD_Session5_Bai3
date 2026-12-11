# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hội thoại gốc của Nam trong `ex10/docs/chat-log.md` (giao đan xen 3 việc: thêm ô tìm ở `Lịch của tôi`, đếm lịch theo ngày ở `Phòng họp`, đổi tiêu đề `Đặt phòng`, bổ sung yêu cầu của chị Linh rồi nhắn `"Làm tiếp đi."`). | Agent trả lời `"Bạn muốn làm tiếp phần nào?"` do 3 việc đan nhau trên cùng một hội thoại và chưa việc nào được kiểm tra hoặc commit tách biệt. | Đọc toàn bộ `ex10/docs/chat-log.md`, tách thành 3 việc độc lập, lập bảng so sánh cách tổ chức hội thoại và chọn cách mỗi việc một hội thoại riêng. |
| 2 | `Thực hiện duy nhất Việc 1 trong dự án CNTT2_AIDD_Session05_Ex10/app: Chỉ sửa màn "Lịch của tôi" (src/MyBookings.jsx, src/styles.css)... Thêm ô nhập tìm kiếm theo nội dung cuộc họp (booking.title), lọc ngay khi gõ, không phân biệt chữ hoa chữ thường; khi có lịch nhưng tìm không khớp hiện "Không tìm thấy lịch phù hợp"; giữ nguyên thông báo rỗng gốc và các nút Đổi giờ/Hủy lịch; chạy npm run build, không commit git.` | Agent ở hội thoại mới chỉ sửa `src/MyBookings.jsx` và `src/styles.css`, chạy `npm run build` thành công (`31 modules transformed`, exit code `0`). | Mở web tại `http://localhost:5190`, kiểm tra màn `Phòng họp` và `Đặt phòng` không bị ảnh hưởng; vào `Lịch của tôi` gõ `"họp"`, `"DEMO"`, `"abcxyz"`, xóa từ khóa và thử mở form `Đổi giờ`; sau khi đạt hết mới commit riêng commit `5496d01` (`feat(my-bookings): add case-insensitive title search`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì (ở hội thoại gốc của Nam):** Nam dồn 3 việc khác nhau (khác màn, khác tầng frontend/backend) vào một hội thoại dài, vừa không kiểm tra sau lượt 2 vừa liên tục chèn thêm yêu cầu (dòng 3, 4, 6, 7, 8), khiến hội thoại mất trọng tâm và agent bị kẹt ở `"Bạn muốn làm tiếp phần nào?"` mà chưa commit được việc nào.
- **Phát hiện bằng cách nào:** Phân tích `ex10/docs/chat-log.md` và đối chiếu với hiện trạng sạch của `starter-booking-app`.
- **Đã xử lý và kiểm lại ra sao:**
  1. Tách log thành 3 việc độc lập kèm đủ các chốt của Nam và chị Linh.
  2. Chọn tổ chức **mỗi việc một hội thoại riêng**, thực hiện trọn vẹn **Việc 1** ở hội thoại mới, kiểm thử trên trình duyệt (đạt cả trường hợp thường, hoa, không khớp `"Không tìm thấy lịch phù hợp"` và màn khác nguyên vẹn) rồi commit riêng (`5496d01`).
  3. Viết tài liệu bàn giao `app/docs/handoff.md` cho 2 việc còn lại để giao tiếp ở các hội thoại độc lập sau.

---

## 3. Tách việc từ `ex10/docs/chat-log.md`

| Việc | Tệp / Màn liên quan | Những điều đã chốt (Nam + chị Linh) |
|---|---|---|
| **Việc 1:** Ô tìm kiếm theo nội dung ở màn `Lịch của tôi` | `src/MyBookings.jsx` (và `src/styles.css` nếu cần) | 1. Thêm ô tìm theo nội dung cuộc họp (`title`).<br>2. Lọc ngay khi gõ (real-time).<br>3. Không phân biệt chữ hoa / chữ thường.<br>4. Tìm không ra lịch nào thì hiện `"Không tìm thấy lịch phù hợp"` (yêu cầu của chị Linh). |
| **Việc 2:** Hiện số lịch của mỗi phòng theo ngày chọn được ở màn `Phòng họp` | `server/index.js`, `src/Rooms.jsx` | 1. Màn `Phòng họp` có ô chọn ngày và hiện số lịch của từng phòng trong ngày đó.<br>2. Ngày mặc định là `14/12/2026` (`2026-12-14`) (yêu cầu của chị Linh).<br>3. Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm (yêu cầu của chị Linh).<br>4. API `server/index.js` trả về số lịch theo ngày. |
| **Việc 3:** Đổi tiêu đề màn `Đặt phòng` | `src/main.jsx` (`TITLES.book`) | Đổi tiêu đề màn `Đặt phòng` thành `'Đặt phòng mới'`. |

---

## 4. So sánh các cách tổ chức hội thoại & lựa chọn

| Tiêu chí | Cách 1: Một hội thoại chung làm tuần tự từng việc | Cách 2: Mỗi việc một hội thoại riêng (1 việc = 1 hội thoại = 1 commit) | Cách 3: Gom theo tầng (1 hội thoại cho việc UI thuần: Việc 1 + 3; 1 hội thoại cho Việc 2 có Backend) |
|---|---|---|---|
| **Dễ kiểm** | Trung bình — vẫn kiểm được nếu dừng lại sau từng việc, nhưng dễ sót khi lịch sử dài. | **Rất dễ** — mỗi hội thoại chỉ chạm đúng tệp của 1 việc, chạy test & đối chiếu đúng checklist của việc đó. | Trung bình — Việc 2 tách riêng dễ kiểm, nhưng Việc 1 & 3 chung luồng cần rà kỹ cả 2 màn. |
| **Dễ bỏ một việc** | Khó hơn nếu agent đã sửa lẫn trước khi commit. | **Rất dễ** — chỉ cần không thực hiện hoặc revert đúng 1 commit của việc đó, không chạm việc khác. | Trung bình — dễ bỏ Việc 2, nhưng khó tách bỏ riêng Việc 1 hoặc Việc 3 nếu sửa chung lượt. |
| **Số lần phải giải thích lại** | **Ít** (1 hội thoại, giữ sẵn ngữ cảnh dự án). | **Nhiều hơn** (3 lần mở hội thoại mới -> khắc phục bằng `docs/handoff.md`). | Trung bình (2 lần). |
| **Nguy cơ lẫn việc** | **Cao** — dễ tái diễn lỗi đan xen khiến agent hỏi `"Bạn muốn làm tiếp phần nào?"`. | **Rất thấp** — phạm vi từng hội thoại khép kín hoàn toàn. | Trung bình — Việc 1 và Việc 3 vẫn có nguy cơ gộp chung diff/commit. |

- **Cách được chọn:** **Cách 2 — Mỗi việc một hội thoại riêng**.
- **Lý do chọn:** Đáp ứng chặt chẽ quy tắc nghiệp vụ *"Mỗi việc phải kiểm và commit riêng được"*, loại bỏ triệt để nguy cơ lẫn trạng thái giữa 3 việc, dễ dàng bỏ/hoãn bất kỳ việc nào mà không ảnh hưởng phần còn lại; nhược điểm phải giải thích lại được giải quyết bằng `app/docs/handoff.md`.

---

## 5. Lời giao cho từng việc

1. **Lời giao Việc 1 (Đã thực hiện & commit `5496d01`):**
   > Chỉ sửa màn `"Lịch của tôi"` (`src/MyBookings.jsx` và `src/styles.css`). Thêm ô tìm kiếm theo nội dung cuộc họp (`booking.title`), lọc ngay khi gõ, không phân biệt chữ hoa chữ thường. Khi người dùng có lịch nhưng tìm không khớp thì hiển thị hộp `.empty-state` với đúng câu `"Không tìm thấy lịch phù hợp"`; giữ nguyên trạng thái rỗng gốc khi chưa có lịch và các nút `Đổi giờ`, `Hủy lịch`. Không đụng `Rooms.jsx`, `BookingForm.jsx`, `main.jsx`, `server/index.js`. Chạy `npm run build` và kiểm tra trực tiếp trên web trước khi commit riêng việc này.

2. **Lời giao Việc 2 (Bàn giao trong `app/docs/handoff.md`):**
   > Chỉ sửa `server/index.js` và `src/Rooms.jsx` (cùng `src/styles.css` nếu cần). Bổ sung bộ chọn ngày ở màn `"Phòng họp"` với ngày mặc định `2026-12-14` (`14/12/2026`), và hiển thị số lịch đặt của từng phòng trong ngày đang chọn lấy từ backend (`GET /api/rooms?date=...`). Tuyệt đối không đếm lịch đã hủy (`cancelled_at IS NOT NULL`). Giữ nguyên chức năng `"Đặt phòng này"` và không sửa `MyBookings.jsx` hay `main.jsx`. Chạy `npm run build`, kiểm tra trên web với ngày `2026-12-14`, `2026-12-15` và sau khi hủy lịch, rồi commit riêng việc này.

3. **Lời giao Việc 3 (Bàn giao trong `app/docs/handoff.md`):**
   > Chỉ sửa `TITLES.book` trong `src/main.jsx` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`. Không sửa các màn khác hay backend. Chạy `npm run build`, kiểm tra tiêu đề `<h1>` trên web khi mở tab `"Đặt phòng"` và khi bấm `"Đặt phòng này"`, rồi commit riêng việc này.

## 6. Bằng chứng kiểm thử Việc 1

- `evidence/01-my-bookings-all.png`: Màn `"Lịch của tôi"` ban đầu hiển thị ô tìm kiếm và đầy đủ 2 lịch (`Họp nhóm tuần`, `Demo cho khách`).
- `evidence/02-search-lowercase-hop.png`: Gõ `"họp"` (chữ thường) lọc ngay ra `Họp nhóm tuần` (không phân biệt hoa/thường).
- `evidence/03-search-uppercase-demo.png`: Gõ `"DEMO"` (chữ hoa) lọc ngay ra `Demo cho khách`.
- `evidence/04-search-not-found.png`: Gõ `"abcxyz"` (không khớp) hiển thị đúng thông báo `"Không tìm thấy lịch phù hợp"`.
