# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Nguyễn Sơn Minh
Lớp: CNTT1

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua các tham số không biết (`q`, `assignee`) và vẫn trả về HTTP 200 cùng toàn bộ danh sách việc như khi gọi `GET /tasks` không có tham số.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Thành tiêu chí chấp nhận: ô tìm khớp theo chuỗi con (substring) trong trường `title` của việc. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Thành tiêu chí chuẩn hóa chuỗi tìm kiếm: bỏ dấu tiếng Việt, không phân biệt hoa/thường, bỏ khoảng trắng thừa đầu/cuối và gộp khoảng trắng giữa hai chữ trước khi so khớp `title`. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Ghi vào mục Ngoài phạm vi: tìm kiếm theo tên người phụ trách (ô tìm hiện tại chỉ tìm trong `title`). |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Thành tiêu chí bộ lọc: hỗ trợ lọc theo người phụ trách, trạng thái `done`, khoảng `due_date` từ ngày đến ngày và kết hợp các bộ lọc đang bật theo điều kiện AND. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Thành tiêu chí biên cho bộ lọc hạn ngày: mọi việc có `due_date` là `null` đều bị loại khi lọc theo khoảng ngày. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Thành tiêu chí xử lý giá trị rỗng: khi tham số tìm kiếm rỗng (hoặc chỉ có khoảng trắng), coi như không tìm và trả về danh sách bình thường. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Thành tiêu chí phản hồi khi không có kết quả khớp: trả về HTTP 200 với mảng JSON rỗng `[]`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Thành tiêu chí xử lý lỗi: nếu query có tham số không nằm trong danh sách được hỗ trợ thì trả về HTTP 400 với mã lỗi `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Thành tiêu chí định dạng phản hồi: giữ nguyên cấu trúc mảng các object việc với đầy đủ các trường như `GET /tasks` hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Ghi vào mục Ngoài phạm vi: sắp xếp và phân trang kết quả, giữ nguyên thứ tự danh sách như hiện nay. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua, không đưa vào spec vì đây là tin nhắn trao đổi cá nhân không liên quan đến tính năng `GET /tasks`. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các query parameter mới trong `GET /tasks` là gì (ví dụ: `q` hay `search` cho ô tìm, `assignee` hay `assignee_id` cho người phụ trách, `from`/`to` hay `due_from`/`due_to` cho khoảng ngày)?
- Bộ lọc hạn theo khoảng "từ ngày ... đến ngày ..." có tính cả hai ngày biên (inclusive) không, hỗ trợ chỉ truyền một đầu (chỉ từ ngày hoặc chỉ đến ngày) không, và nếu "từ ngày" lớn hơn "đến ngày" thì trả về lỗi `400 INVALID_QUERY` hay mảng rỗng?
- Khi tham số lọc người phụ trách không phải số nguyên hợp lệ (ví dụ `assignee=abc`) hoặc là ID không tồn tại trong `members.json` (ví dụ `assignee=999`), hoặc tham số ngày sai định dạng `YYYY-MM-DD`, server trả về lỗi `400 INVALID_QUERY` hay mảng rỗng?
- Khi các tham số lọc (`assignee`, `done`, `from`, `to`) được gửi với giá trị rỗng (ví dụ `?done=`), server bỏ qua như ô tìm rỗng hay trả về lỗi `400 INVALID_QUERY`?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): ...

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [x] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [x] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [x] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
