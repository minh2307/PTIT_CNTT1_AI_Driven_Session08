# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nam
- Lớp: AIDD
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Tôi đã đọc AGENTS.md, docs/api.md, src/routes/tasks.js và data/tasks.json. Hà và chị Linh cần tìm kiếm và lọc danh sách việc để làm gì trên app? | Câu mở | Chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks." Hà: "App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó." | Lời Hà |
| 2 | Ô tìm kiếm nên tìm theo trường nào và người dùng có thể gõ kiểu gì (có dấu/không dấu, hoa/thường, khoảng trắng thừa)? Tôi đề xuất: tìm theo `title`, không phân biệt hoa thường và dấu, bỏ khoảng trắng thừa đầu/cuối và gộp khoảng trắng giữa. | Lựa chọn | Hà: "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu (\"dang nhap\"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." Chị Linh: "Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời Hà |
| 3 | Các bộ lọc cần hỗ trợ là gì, và khi người dùng bật nhiều bộ lọc cùng lúc thì kết quả xử lý ra sao? Tôi đề xuất: hỗ trợ `assignee_id`, `due_from`, `due_to` và giữ `done` hiện có; các bộ lọc kết hợp theo kiểu AND. | Lựa chọn | Hà: "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn \"từ ngày ... đến ngày ...\". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." Chị Linh: "Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời Hà |
| 4 | Khi ô tìm bị xóa hết (app gửi tham số tìm rỗng), không có kết quả, hoặc người dùng gửi tham số sai/tên tham số không hỗ trợ thì API nên phản hồi thế nào? Tôi đề xuất: `q` rỗng coi như không lọc; không có kết quả trả `[]`; tham số không hỗ trợ hoặc giá trị sai trả 400 `INVALID_QUERY`. | Lựa chọn | Hà: "Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." Hà: "Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ \"Không tìm thấy việc nào\"." Hà: "App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 5 | Agent đề xuất hai cách làm: (1) mở rộng `handleListTasks` trong `src/routes/tasks.js`, thêm hàm chuẩn hóa chuỗi trong `src/utils/input.js` (hoặc hàm nhỏ cùng route) và cập nhật `docs/api.md`; (2) tạo endpoint mới riêng cho tìm kiếm. Đề xuất chọn cách 1 vì yêu cầu là thêm cho GET /tasks và giữ phản hồi hiện nay. | Cách làm | Chọn Cách 1. | Đồng ý đề xuất |
| 6 | Agent trình bày lại phần tìm kiếm: thêm `q` cho GET /tasks, tìm trong `title`, so khớp không phân biệt hoa/thường và dấu, bỏ khoảng trắng thừa; `q` rỗng trả như chưa tìm; không có kết quả trả `[]`. Điều gì sai hoặc còn thiếu? | Trình bày lại | Đúng rồi. | Đồng ý đề xuất |
| 7 | Agent trình bày lại phần lọc và lỗi: giữ `done`, thêm `assignee_id`, `due_from`, `due_to`; lọc kết hợp AND; việc không có `due_date` bị loại khi lọc theo khoảng hạn; tham số không hỗ trợ hoặc giá trị sai trả 400 `INVALID_QUERY`; phản hồi giữ nguyên dạng mảng việc; chưa làm sắp xếp/chia trang. Điều gì sai hoặc còn thiếu? | Trình bày lại | Đúng rồi. | Đồng ý đề xuất |
| 8 | Agent báo đã ghi spec vào `docs/specs/task-search-filter.md` gồm User story, Tiêu chí chấp nhận, Ngoài phạm vi và dừng, chưa lập plan. | Khác | Mình duyệt spec. Dừng ở đây, chưa lập plan. | Mình quyết (theo đúng quy trình lab) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tìm kiếm dùng tham số `q`, chỉ tìm trong `title` (tên việc), khớp một phần tên (lời Hà, lời chị Linh).
- So khớp `q` không phân biệt hoa/thường, bỏ dấu tiếng Việt, bỏ khoảng trắng thừa đầu/cuối và gộp khoảng trắng giữa các từ (lời Hà; mình quyết chọn cách chuẩn hóa đơn giản, nhất quán).
- Giữ `done`, thêm `assignee_id`, `due_from`, `due_to`; khi có nhiều bộ lọc thì kết quả phải thỏa tất cả (AND) (lời Hà, đề xuất của agent mình đồng ý).
- `due_from`/`due_to` lọc theo `due_date` dạng YYYY-MM-DD, so sánh bao gồm biên; việc không có `due_date` không nằm trong kết quả khi có lọc khoảng hạn (lời chị Linh; mình quyết chọn so sánh bao gồm biên).
- `q` rỗng hoặc chỉ khoảng trắng được coi như không tìm kiếm; không có kết quả trả `200` với mảng rỗng `[]` (lời Hà).
- Tham số không được hỗ trợ, hoặc giá trị sai định dạng/ngoài miền hợp lệ, trả `400` với mã `INVALID_QUERY`; phản hồi thành công giữ nguyên dạng mảng việc như hiện nay (lời Hà).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): 7/7 mục đạt (19 tiêu chí, đủ 7 loại biên).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự rà soát (AI-0), đối chiếu với requester-notes.md và data/tasks.json; không cần sửa nội dung.
- `node check.mjs spec <tệp spec>` sau khi sửa: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan <tệp plan>`: 7/7 mục đạt (4 task, 14/17 tiêu chí có lệnh kiểm trong plan).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Lần kiểm đầu fail vì Task 4 tên "Kiểm tra toàn bộ..." bị coi là làm/kiểm cả tính năng một lần; đã đổi tên thành "Rà docs và chạy kiểm tra tự động". Các task còn lại có Run/Expected cụ thể, thứ tự phụ thuộc hợp lý.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 6 | 0 | Không |
| Plan | 1 | 0 | Không |
