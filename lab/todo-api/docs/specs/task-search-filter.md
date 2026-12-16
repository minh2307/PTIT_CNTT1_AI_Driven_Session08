# Spec: Tìm kiếm và lọc GET /tasks

Ngày: 2026-12-16 · Người viết: Agent (được Nam duyệt) · Người duyệt: Nam · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là Hà (người dùng app Việc của nhóm), mình muốn tìm kiếm và lọc danh sách việc qua GET /tasks, để mở màn hình "Việc của nhóm" là thấy đúng những việc cần xem (theo tên việc, người phụ trách, trạng thái xong/chưa xong, và khoảng hạn).

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. Giữ hành vi cũ khi không có tham số lọc mới:
   `node scripts/try-request.js GET "/tasks"` → HTTP 200, trả đủ 6 việc theo thứ tự hiện nay: #1, #2, #3, #4, #5, #6.

2. Tìm theo tên việc (`q`), khớp một phần tên, không phân biệt hoa thường:
   `node scripts/try-request.js GET "/tasks?q=DANG NHAP"` → HTTP 200, trả 2 việc: #1 "Duyệt giao diện màn hình đăng nhập", #5 "Sửa lỗi đăng nhập trên Android".

3. Tìm theo tên việc không dấu:
   `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, trả 2 việc: #1, #5.

4. Tìm theo tên việc không dấu với cụm từ có khoảng trắng:
   `node scripts/try-request.js GET "/tasks?q=bao cao tuan"` → HTTP 200, trả 1 việc: #3 "Gửi báo cáo tuần".

5. Bỏ khoảng trắng thừa ở đầu/cuối và gộp khoảng trắng giữa các từ trong `q`:
   `node scripts/try-request.js GET "/tasks?q=%20%20đăng%20%20%20nhập%20%20"` → HTTP 200, trả 2 việc: #1, #5.

6. `q` rỗng (app gửi khi người dùng xóa hết chữ trong ô tìm) được coi như không tìm kiếm:
   `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả đủ 6 việc: #1, #2, #3, #4, #5, #6.

7. Không có kết quả phù hợp thì trả mảng rỗng:
   `node scripts/try-request.js GET "/tasks?q=khong co viec nay"` → HTTP 200, trả `[]`.

8. Lọc theo người phụ trách (`assignee_id`):
   `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả 2 việc: #2, #3.

9. Lọc theo trạng thái xong/chưa xong (`done`) vẫn hoạt động như cũ:
   `node scripts/try-request.js GET "/tasks?done=false"` → HTTP 200, trả 5 việc: #2, #3, #4, #5, #6.

10. Lọc theo khoảng hạn `due_from` và `due_to` (bao gồm biên). Việc chưa có `due_date` không được tính là có hạn trong khoảng:
    `node scripts/try-request.js GET "/tasks?due_from=2026-12-13&due_to=2026-12-18"` → HTTP 200, trả 3 việc: #3 "Gửi báo cáo tuần" (2026-12-14), #5 "Sửa lỗi đăng nhập trên Android" (2026-12-13), #6 "Viết hướng dẫn cài đặt" (2026-12-18). Việc #4 (không có hạn) không nằm trong kết quả.

11. Kết hợp nhiều bộ lọc cùng lúc (AND): `q` + `assignee_id`:
    `node scripts/try-request.js GET "/tasks?q=dang%20nhap&assignee_id=3"` → HTTP 200, trả 2 việc: #1, #5.

12. Kết hợp nhiều bộ lọc cùng lúc (AND): `q` + `done`:
    `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false"` → HTTP 200, trả 1 việc: #5.

13. Kết hợp nhiều bộ lọc cùng lúc (AND): `assignee_id` + khoảng hạn:
    `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả 2 việc: #2, #3.

14. Kết hợp nhiều bộ lọc cho ra không có kết quả:
    `node scripts/try-request.js GET "/tasks?assignee_id=2&q=dang%20nhap"` → HTTP 200, trả `[]`.

15. Giá trị `done` sai trả lỗi như hiện nay:
    `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.

16. Tham số không được hỗ trợ phải báo lỗi (không lờ đi):
    `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 400, mã lỗi `INVALID_QUERY`.

17. `assignee_id` sai định dạng (không phải số nguyên dương) trả lỗi:
    `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.

18. `due_from` sai định dạng ngày trả lỗi:
    `node scripts/try-request.js GET "/tasks?due_from=2026-2-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.

19. Giữ phần cũ chạy đúng (không phá route/test hiện có):
    `npm run check` → mã thoát 0, 0 lỗi kiểm tên, tất cả test qua.

## Ngoài phạm vi
- Không tìm theo tên người phụ trách (chỉ tìm theo tên việc `title`).
- Không thêm sắp xếp hay chia trang; thứ tự kết quả giữ như danh sách hiện nay.
- Không thay đổi dạng phản hồi của GET /tasks (vẫn là mảng việc, mỗi việc đủ các trường như hiện nay).
- Không thêm endpoint mới, không đổi các route khác ngoài hành vi lọc của GET /tasks.
- Không lưu/đổi dữ liệu trong `data/`.
