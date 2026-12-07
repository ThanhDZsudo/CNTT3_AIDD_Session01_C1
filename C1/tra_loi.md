# Trả lời bài C1: Việc đến hạn hôm nay

Phân tích từng dòng sai trong diff của agent:

1. **Dòng `const today = now.toISOString().slice(0, 10);`**
   - **Lỗi:** `toISOString()` chuyển thời điểm `now` sang múi giờ UTC thay vì dùng giờ máy (hoặc hàm `todayLocal(now)` có sẵn trong mã nền).
   - **Hậu quả:** Ở múi giờ Việt Nam (UTC+7), từ 00:00 đến 06:59 sáng, giờ UTC vẫn đang là ngày hôm trước (ví dụ 06:30 ngày 08/12 giờ máy tương ứng 23:30 ngày 07/12 UTC), nên danh sách hiển thị nhầm các việc của hôm qua thay vì việc đến hạn hôm nay.

2. **Dòng `return tasks.filter(t => t.due === today);`**
   - **Lỗi:** Điều kiện lọc thiếu kiểm tra `!t.done` (trạng thái chưa xong) theo đúng định nghĩa của bài.
   - **Hậu quả:** Các công việc đã hoàn thành nhưng có hạn là hôm nay (như `T5` ngày 07/12 hoặc `T3` nếu rơi vào ngày trùng `today` theo UTC) vẫn bị liệt kê vào mục "Hôm nay cần xong", làm màn hình buổi sáng hiện thừa việc đã làm xong.
