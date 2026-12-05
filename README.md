# Đà Lạt cả nhà · 7–11/12/2026

Lịch trình 5 ngày (thứ 2 – thứ 6) đi Đà Lạt cho gia đình nhỏ: ba, mẹ và bé 3 tuổi.

**Xem trang:** https://sangle18.github.io/dalat-family-dec2026/

## Trang có gì

- **Lịch từng ngày**: giờ, quán ăn, chỗ chơi, giờ mở cửa và thông tin đậu ô tô cho mỗi điểm; ô tick để đánh dấu chỗ đã đi (lưu trên từng máy).
- **Tùy chọn thay thế**: các điểm dự phòng nếu muốn đổi lịch.
- **Danh sách Google Maps "Da Lat"**: các địa điểm còn hoạt động, có số sao và giờ mở cửa.
- **Mang theo & lưu ý**: thời tiết, khách sạn, đồ cho bé, dị ứng lông thú, đậu ô tô.

## Nguyên tắc khi lên lịch

- Mỗi ngày 1–2 điểm chơi, trưa về khách sạn cho bé ngủ.
- Tránh nơi có thú cưng / vườn thú (nhà có người dị ứng lông thú).
- Ưu tiên chỗ có bãi đỗ ô tô, tránh các phố cấm đỗ ở trung tâm.
- Không trùng quán ăn uống giữa các ngày.

Khách sạn: Pine View Dalat, 23E Hoàng Văn Thụ (nhận phòng 14:00, trả phòng 12:00).

## Sửa nội dung

Toàn bộ trang nằm trong một file `index.html`, không cần build.

- Lịch trình: mảng `D` trong thẻ `<script>` cuối file. Mỗi điểm có dạng
  `['giờ', 'loại', 'tên', 'ghi chú', 'từ khóa Google Maps', 'giờ mở cửa', 'đậu xe']`
  với `loại` là `''` (tham quan), `'food'`, `'cafe'` hoặc `'rest'`.
- Tùy chọn thay thế: mảng `O`.
- Danh sách Google Maps: mảng `LS`.

Sửa xong, commit lên nhánh `main`, GitHub Pages tự cập nhật sau 1–2 phút.

> Giờ mở cửa và thông tin đậu xe lấy từ Google Maps ngày 5/12/2026, có thể thay đổi. Nên gọi trước với quán nhỏ.
