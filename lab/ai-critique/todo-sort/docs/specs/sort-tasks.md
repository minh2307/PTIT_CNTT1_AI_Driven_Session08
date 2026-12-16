# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam (đã phản biện/chỉnh sửa) · Trạng thái: đã chỉnh sửa sau phản biện
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự (hoặc mã lỗi).

1. Xếp theo hạn gần nhất trước (`sort=due_date`). Việc không có `due_date` (null) xếp cuối (đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, trả 6 việc theo thứ tự id: #1, #2, #5, #3, #6, #4.
2. Xếp theo hạn muộn nhất trước (`sort=-due_date`). Việc không có `due_date` (null) xếp cuối (đề xuất, chờ chị Linh duyệt): `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, trả 6 việc theo thứ tự id: #6, #3, #5, #2, #1, #4.
3. Xếp theo tên tăng dần (`sort=title`): `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, trả 6 việc theo thứ tự id: #2, #1, #4, #3, #5, #6.
4. Không gửi `sort` thì giữ thứ tự như hiện nay: `node scripts/try-request.js GET /tasks` → HTTP 200, trả 6 việc theo thứ tự id: #1, #2, #3, #4, #5, #6.
5. Kết hợp với bộ lọc cũ `done` (Hà: "App hay gọi kèm done=false"): `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, trả 5 việc theo thứ tự id: #2, #5, #3, #6, #4.
6. Giá trị `sort` không được hỗ trợ phải báo lỗi như `done=maybe` (Hà): `node scripts/try-request.js GET "/tasks?sort=created_at"` → HTTP 400, mã lỗi `INVALID_QUERY`.
7. Không ảnh hưởng phần cũ (kiểm tên + test): `npm run check` → mã thoát 0, `Kiểm tên: 0 lỗi.`, test pass 6 fail 0.
8. Không sửa dữ liệu: `node -e "console.log(require('child_process').execSync('git status --short data/',{encoding:'utf8'}))"` → không in gì (output rỗng), mã thoát 0.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận ba giá trị: `due_date`, `-due_date`, `title` (dấu trừ là xếp ngược, lời Hà).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).
- `sort` sai giá trị trả 400 `INVALID_QUERY` (lời Hà).
- Đề xuất (chờ chị Linh duyệt): việc không có `due_date` xếp cuối khi `sort=due_date` và cuối khi `sort=-due_date` (vì "chưa đặt hạn thì không tính là việc gấp").

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
