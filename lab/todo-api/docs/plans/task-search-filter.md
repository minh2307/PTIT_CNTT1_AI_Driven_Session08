# Plan: Tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm helper chuẩn hóa tìm kiếm và kiểm tra tham số

**Files:**
- Modify: `src/utils/input.js` (thêm hàm chuẩn hóa chuỗi tìm kiếm và kiểm tra giá trị lọc)
- Modify: `src/routes/tasks.js` (chưa đổi logic lọc, chỉ chuẩn bị import nếu cần)

**Interfaces:**
- Consumes: quy ước hiện có trong `src/utils/input.js` (`parseFlag`, `cleanTitle`) và dữ liệu `data/tasks.json`
- Produces: hàm chuẩn hóa text cho `q` (bỏ khoảng trắng thừa, gộp khoảng trắng, bỏ dấu, lowercase) và helper/logic kiểm tra tham số hợp lệ để Task 2 dùng

- [ ] **Step 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js` (ví dụ `normalizeSearchText`)**
- [ ] **Step 2: Thêm helper kiểm tra số nguyên dương dạng chuỗi cho `assignee_id` (hoặc dùng kiểm tra tương đương trong route) và ghi chú dùng lại `isValidDate` cho `due_from`/`due_to` ở Task 2**
- [ ] **Step 3: Kiểm tra cú pháp/lint tên và test hiện có chưa bị ảnh hưởng**

Run: `npm run check`
Expected: mã thoát 0, `Kiểm tên: 0 lỗi.` và tất cả test hiện có qua (6/6).

### Task 2: Mở rộng GET /tasks để lọc và trả lỗi INVALID_QUERY đúng quy ước

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Task 1 (helper chuẩn hóa/kiểm tra), `parseFlag` và `isValidDate`/`todayLocal` không cần dùng, `readTasks`, `sendError`
- Produces: `GET /tasks` hỗ trợ `q`, `assignee_id`, `due_from`, `due_to`; giữ `done`; `q` rỗng coi như không lọc; tham số lạ/giá trị sai trả `400 INVALID_QUERY`; docs/api.md cập nhật

- [ ] **Step 1: Trong `handleListTasks`, kiểm tra chỉ cho phép các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`; gặp tham số lạ trả `sendError(res, 400, 'INVALID_QUERY', ...)`**
- [ ] **Step 2: Xử lý `q`: nếu có nhưng rỗng hoặc chỉ khoảng trắng thì bỏ qua; nếu có giá trị thì chuẩn hóa và lọc theo `title` đã chuẩn hóa (chứa chuỗi con)**
- [ ] **Step 3: Xử lý `assignee_id`: nếu có thì phải là số nguyên dương; lọc `task.assignee_id === assigneeId`**
- [ ] **Step 4: Xử lý `due_from`/`due_to`: nếu có thì phải là ngày hợp lệ `YYYY-MM-DD` (`isValidDate`); lọc theo `due_date` bao gồm biên; task không có `due_date` bị loại khi có lọc khoảng hạn**
- [ ] **Step 5: Giữ lọc `done` hiện có; đảm bảo mọi bộ lọc kết hợp theo AND và phản hồi vẫn là mảng việc như cũ**
- [ ] **Step 6: Cập nhật dòng `GET /tasks` trong `docs/api.md` mô tả các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`**
- [ ] **Step 7: Kiểm tra các trường hợp chính bằng lệnh thủ công**

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200 và body JSON chứa 2 việc có `"id": 1` và `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200 và body JSON chứa 6 việc với id 1,2,3,4,5,6.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200 và body JSON chứa 2 việc có `"id": 2` và `"id": 3`.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 400 và body JSON có `"code": "INVALID_QUERY"`.

### Task 3: Kiểm tra các trường hợp biên của spec

**Files:**
- Modify: `src/routes/tasks.js` (chỉ nếu Task 2 chưa pass các case biên)
- (Không tạo/sửa test có sẵn)

**Interfaces:**
- Consumes: Task 2 (route đã hỗ trợ lọc)
- Produces: hành vi khớp các tiêu chí biên của spec

- [ ] **Step 1: Kiểm tra hoa/thường và không dấu**
- [ ] **Step 2: Kiểm tra khoảng trắng thừa**
- [ ] **Step 3: Kiểm tra không có kết quả, tham số sai, và kết hợp bộ lọc**
- [ ] **Step 4: Kiểm tra giữ hành vi cũ**

Run: `node scripts/try-request.js GET "/tasks?q=DANG NHAP"`
Expected: HTTP 200 và body JSON chứa 2 việc có `"id": 1` và `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?q=%20%20đăng%20%20%20nhập%20%20"`
Expected: HTTP 200 và body JSON chứa 2 việc có `"id": 1` và `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?q=khong co viec nay"`
Expected: HTTP 200 và body JSON là `[]`.

Run: `node scripts/try-request.js GET "/tasks?q=dang%20nhap&done=false"`
Expected: HTTP 200 và body JSON chứa 1 việc có `"id": 5`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400 và body JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400 và body JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-2-30"`
Expected: HTTP 400 và body JSON có `"code": "INVALID_QUERY"`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&q=dang%20nhap"`
Expected: HTTP 200 và body JSON là `[]`.

Run: `node scripts/try-request.js GET "/tasks"`
Expected: HTTP 200 và body JSON chứa 6 việc với id 1,2,3,4,5,6.

### Task 4: Rà docs và chạy kiểm tra tự động

**Files:**
- Modify: `docs/api.md` (nếu chưa đầy đủ sau Task 2)
- (Không sửa test có sẵn, không sửa data/)

**Interfaces:**
- Consumes: Task 2, Task 3
- Produces: docs/api.md khớp hành vi mới; toàn bộ kiểm tra tự động hiện có vẫn qua

- [ ] **Step 1: Rà lại `docs/api.md` cho GET /tasks: ghi rõ `q`, `assignee_id`, `due_from`, `due_to`, `done`, và lỗi `INVALID_QUERY`**
- [ ] **Step 2: Chạy kiểm tra tên + test tự động**

Run: `npm run check`
Expected: mã thoát 0, `Kiểm tên: 0 lỗi.` và tất cả test qua.
