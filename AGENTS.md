# Quy ước dự án (starter-booking-app)

1. Giữ nguyên giao diện, hành vi và API hiện có của 3 màn cũ (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`).
2. Thêm tab `"Lịch theo phòng"` vào `.app-nav` trong `src/main.jsx`; khi mở tab này, `<h1>` hiển thị `"Lịch theo phòng"`.
3. Màn `"Lịch theo phòng"` chọn phòng qua `<select>` (mặc định phòng đầu tiên) và tự cập nhật lịch ngay khi đổi phòng.
4. Chỉ hiển thị lịch chưa hủy của đúng phòng đang chọn cho mọi người đặt (không lọc `owner=Nam`), xếp tăng dần theo `date` rồi `startTime`.
5. Mỗi thẻ lịch hiển thị đủ: người đặt (`owner`), nội dung (`title`), ngày và giờ.
6. Định dạng ngày giờ đúng mẫu `Thứ X, DD/MM · HH:MM–HH:MM` (tách helper dùng chung với `MyBookings.jsx`).
7. Tái dùng class trong `src/styles.css` (`.booking-list`, `.booking-card`, `.empty-state`, `.status-text`, `.error-text`), toàn bộ nhãn tiếng Việt.
8. Màn này chỉ để xem: không hiển thị nút hoặc form đặt phòng, đổi giờ hay hủy lịch.
9. Khi phòng không có lịch chưa hủy, hiện khung `.empty-state` với lời nhắn tiếng Việt (ví dụ: `"Phòng này chưa có lịch đặt nào."`).
10. Hiển thị trạng thái đang tải khi chờ API và thông báo lỗi tiếng Việt nếu gọi API thất bại.
11. Trước khi báo hoàn tất, chạy `npm run build` không lỗi và kiểm tra hoạt động của cả 4 màn.
