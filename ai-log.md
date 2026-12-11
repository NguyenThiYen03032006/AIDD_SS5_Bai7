# AI Log — Session 05 Ex07: Quy ước cho màn Lịch theo phòng

> **Lưu ý điền thông tin cá nhân:** Nếu mẫu `ai-log.md` của lớp có thêm trường Họ tên / MSSV / Lớp / Link GitHub, hãy bổ sung vào đầu tệp trước khi nộp trong thư mục `[TenLop]_AIDD_Session05_Ex07`.

---

## 1. Mục tiêu & Giải thích cách làm

- **Mục tiêu:** Rút ra bộ quy ước ngắn gọn (`AGENTS.md`, tối đa 15 dòng, mỗi dòng kiểm chứng được, lược bỏ những gì code đã nêu rõ) từ mã nguồn `starter-booking-app` và nhu cầu thực tế của lễ tân, sau đó dùng quy ước đó để triển khai màn `"Lịch theo phòng"` và kiểm chứng lại cả 4 màn.
- **Phân tích mã nguồn trước khi viết `AGENTS.md`:**
  - `server/index.js` đã lọc `cancelled_at IS NULL` và sắp xếp `date ASC, start_time ASC` ở `GET /api/bookings`.
  - `src/MyBookings.jsx` đang lọc cứng `?owner=Nam` và không hiển thị `owner` trên thẻ lịch, trong khi `server/db.js` có cả lịch của người khác (ví dụ `Hà` ở `Phòng Trúc`). Vì vậy `AGENTS.md` khóa rõ quy tắc: hiển thị mọi người đặt (không lọc `owner=Nam`) và hiển thị đủ `owner`, `title`, ngày giờ.
  - Hàm `formatDate` đang nằm cục bộ trong `src/MyBookings.jsx`, nên `AGENTS.md` yêu cầu tách helper dùng chung (`src/dateUtils.js`) để đồng bộ định dạng `Thứ X, DD/MM · HH:MM–HH:MM`.
  - Màn `"Lịch theo phòng"` chỉ phục vụ lễ tân tra cứu nhanh khi nghe điện thoại nên phải ở chế độ chỉ xem (không có form/nút thêm, sửa giờ, hủy lịch).

---

## 2. Các tệp đã tạo và chỉnh sửa

- `AGENTS.md`: Bộ quy ước 13 dòng (11 quy ước đánh số, kiểm chứng được).
- `src/dateUtils.js`: Tách hàm dùng chung `formatDate` và `formatBookingTime` (`Thứ X, DD/MM · HH:MM–HH:MM`).
- `src/RoomSchedule.jsx`: Màn `"Lịch theo phòng"` — nạp `/api/rooms` và `/api/bookings`, mặc định chọn phòng đầu tiên trong `<select>`, lọc các lịch chưa hủy của đúng phòng đang chọn (bao gồm mọi `owner`), xếp tăng dần theo `date` rồi `startTime`, tái dùng class trong `src/styles.css`, chỉ xem, có `.empty-state`, `.status-text`, `.error-text`.
- `src/MyBookings.jsx`: Dùng `formatBookingTime` từ `src/dateUtils.js`, giữ nguyên toàn bộ hành vi và giao diện cũ.
- `src/main.jsx`: Thêm tab `"Lịch theo phòng"` vào `.app-nav` và ánh xạ tiêu đề `<h1>` sang `"Lịch theo phòng"`.
- `evidence/`: Chứa 7 ảnh chụp màn hình kiểm chứng thực tế trên trình duyệt.

---

## 3. Bảng đối chiếu từng dòng quy ước (`AGENTS.md`)

| STT | Quy ước trong `AGENTS.md` | Kết quả | Đã bấm / kiểm gì & Minh chứng |
| :-: | :--- | :-: | :--- |
| 1 | Giữ nguyên giao diện, hành vi và API hiện có của 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`). | **Đạt** | Mở cả 3 màn cũ: bấm `"Đặt phòng này"` trên `Phòng Sen` -> tạo lịch `"Họp kiểm thử"` -> vào `Lịch của tôi` bấm `"Đổi giờ"` (`11:30–12:30` -> `"Lưu giờ"`) và bấm `"Hủy lịch"` -> `"Chắc chắn hủy"` trên `"Demo cho khách"`. Tất cả hoạt động bình thường (`evidence/01-phong-hop.png`, `evidence/02-dat-phong.png`, `evidence/03-lich-cua-toi.png`). |
| 2 | Thêm tab `"Lịch theo phòng"` vào `.app-nav` trong `src/main.jsx`; khi mở tab này, `<h1>` hiển thị `"Lịch theo phòng"`. | **Đạt** | Quan sát thanh `.app-nav` có đủ 4 nút; bấm tab `"Lịch theo phòng"` -> nút được tô active đỏ và `<h1>` hiển thị `"Lịch theo phòng"` (`evidence/04-lich-theo-phong-sen.png`). |
| 3 | Màn `"Lịch theo phòng"` chọn phòng qua `<select>` (mặc định phòng đầu tiên) và tự cập nhật lịch ngay khi đổi phòng. | **Đạt** | Vào tab `"Lịch theo phòng"` thấy `<select id="room-schedule-select">` mặc định là `Phòng Sen` và hiện lịch ngay; đổi `<select>` sang `Phòng Trúc` rồi `Phòng Mai` -> danh sách cập nhật tức thì không cần nút bấm lọc (`evidence/04-lich-theo-phong-sen.png`, `evidence/05-lich-theo-phong-truc-ha.png`, `evidence/06-lich-theo-phong-trong.png`). |
| 4 | Chỉ hiển thị lịch chưa hủy của đúng phòng đang chọn cho mọi người đặt (không lọc `owner=Nam`), xếp tăng dần theo `date` rồi `startTime`. | **Đạt** | Chọn `Phòng Sen` thấy 2 lịch chưa hủy xếp đúng thứ tự `09:00–10:00` rồi `11:30–12:30`; chọn `Phòng Trúc` thấy lịch của `Hà` (`Phỏng vấn`, chứng minh không lọc `owner=Nam`); chọn `Phòng Mai` sau khi đã hủy `"Demo cho khách"` thấy lịch đã hủy không xuất hiện (`evidence/04`, `05`, `06`). |
| 5 | Mỗi thẻ lịch hiển thị đủ: người đặt (`owner`), nội dung (`title`), ngày và giờ. | **Đạt** | Kiểm tra từng thẻ trên `Phòng Sen` và `Phòng Trúc`: đều hiển thị đủ tiêu đề (`Họp nhóm tuần`, `Phỏng vấn`), dòng `Người đặt: Nam` / `Người đặt: Hà`, và dòng ngày giờ (`evidence/04`, `05`). |
| 6 | Định dạng ngày giờ đúng mẫu `Thứ X, DD/MM · HH:MM–HH:MM` (tách helper dùng chung với `MyBookings.jsx`). | **Đạt** | Kiểm tra hiển thị trên cả `Lịch của tôi` và `Lịch theo phòng` đều ra dạng `Thứ Hai, 14/12 · 09:00–10:00`; kiểm tra mã nguồn `src/MyBookings.jsx` và `src/RoomSchedule.jsx` đều import `formatBookingTime` từ `src/dateUtils.js`. |
| 7 | Tái dùng class trong `src/styles.css` (`.booking-list`, `.booking-card`, `.empty-state`, `.status-text`, `.error-text`), toàn bộ nhãn tiếng Việt. | **Đạt** | Kiểm tra giao diện thẻ lịch, khung trống, chữ báo lỗi khớp hoàn toàn về font, viền, màu sắc với các màn cũ; toàn bộ nhãn (`Chọn phòng`, `Người đặt`, thông báo trống, thông báo lỗi) đều bằng tiếng Việt (`evidence/04`, `06`, `07`). |
| 8 | Màn này chỉ để xem: không hiển thị nút hoặc form đặt phòng, đổi giờ hay hủy lịch. | **Đạt** | Kiểm tra DOM và quan sát trực quan màn `"Lịch theo phòng"`: không có `<form>`, không có nút `"Đổi giờ"`, `"Hủy lịch"` hay `"Đặt phòng"` (`evidence/04-lich-theo-phong-sen.png`, `evidence/05-lich-theo-phong-truc-ha.png`). |
| 9 | Khi phòng không có lịch chưa hủy, hiện khung `.empty-state` với lời nhắn tiếng Việt (ví dụ: `"Phòng này chưa có lịch đặt nào."`). | **Đạt** | Hủy lịch duy nhất ở `Phòng Mai` rồi chọn `Phòng Mai` ở màn `"Lịch theo phòng"` -> hiện khung `.empty-state` với nội dung `"Phòng này chưa có lịch đặt nào."` (`evidence/06-lich-theo-phong-trong.png`). |
| 10 | Hiển thị trạng thái đang tải khi chờ API và thông báo lỗi tiếng Việt nếu gọi API thất bại. | **Đạt** | Kiểm tra `src/RoomSchedule.jsx` có `<p className="status-text">Đang tải lịch phòng...</p>` khi `loading=true`; tắt backend (`npm run server`) rồi chuyển sang tab `"Lịch theo phòng"` -> hiển thị `<p className="error-text">Không tải được danh sách phòng</p>` (`evidence/07-loi-api.png`). |
| 11 | Trước khi báo hoàn tất, chạy `npm run build` không lỗi và kiểm tra hoạt động của cả 4 màn. | **Đạt** | Chạy `npm run build` thoát với mã `0` (`vite build` thành công `dist/assets/index-DfznuIjH.js` trong `1.01s`) và đã bấm kiểm thử trực tiếp cả 4 màn qua trình duyệt tại `http://localhost:5190`. |

---

## 4. Kiểm tra lại 3 màn cũ (Hồi quy)

1. **Phòng họp (`Rooms.jsx`):** Hiển thị đủ 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`) cùng sức chứa; bấm `"Đặt phòng này"` chuyển đúng sang màn `"Đặt phòng họp"` với phòng đã chọn sẵn (`evidence/01-phong-hop.png`).
2. **Đặt phòng (`BookingForm.jsx`):** Điền nội dung `"Họp kiểm thử"`, ngày `2026-12-14`, `11:00`–`12:00`, bấm `"Đặt phòng"` trả về `"Đã đặt phòng"` (`evidence/02-dat-phong.png`).
3. **Lịch của tôi (`MyBookings.jsx`):** Hiển thị đúng các lịch của `Nam`, đổi giờ thành công từ `11:00–12:00` sang `11:30–12:30`, hủy lịch `"Demo cho khách"` thành công (`evidence/03-lich-cua-toi.png`).

---

## 5. Danh sách ảnh minh chứng (`evidence/`)

- `evidence/01-phong-hop.png` — Màn cũ `Phòng họp` với thanh điều hướng 4 tab.
- `evidence/02-dat-phong.png` — Màn cũ `Đặt phòng họp` đặt lịch thành công (`"Đã đặt phòng"`).
- `evidence/03-lich-cua-toi.png` — Màn cũ `Lịch của tôi` sau khi đổi giờ và hủy lịch.
- `evidence/04-lich-theo-phong-sen.png` — Màn mới `Lịch theo phòng`: mặc định `Phòng Sen`, xếp tăng dần theo giờ, hiển thị `Người đặt`, không có nút sửa/hủy.
- `evidence/05-lich-theo-phong-truc-ha.png` — Đổi `<select>` sang `Phòng Trúc`: tự cập nhật và hiển thị lịch của `Hà`.
- `evidence/06-lich-theo-phong-trong.png` — Chọn `Phòng Mai` (sau khi lịch đã hủy): ẩn lịch hủy và hiện `.empty-state` `"Phòng này chưa có lịch đặt nào."`.
- `evidence/07-loi-api.png` — Trạng thái lỗi tiếng Việt `.error-text` khi API không phản hồi.
