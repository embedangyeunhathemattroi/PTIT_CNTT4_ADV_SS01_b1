# C1. Việc đến hạn hôm nay

- `const today = now.toISOString().slice(0, 10);`: `toISOString()` đổi thời điểm sang UTC, nên ngày thu được có thể khác ngày theo giờ máy vào sáng sớm hoặc tối muộn. Khi đó hàm chọn việc của ngày trước hoặc ngày sau; cần dùng `todayLocal(now)`.
- `return tasks.filter(t => t.due === today);`: Dòng này chỉ so ngày hạn, chưa kiểm tra việc đã xong. Vì vậy việc đã hoàn thành như T5 vẫn xuất hiện; cần thêm điều kiện `!t.done`.
