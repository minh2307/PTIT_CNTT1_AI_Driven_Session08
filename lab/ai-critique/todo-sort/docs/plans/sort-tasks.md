# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa hàm so sánh; `handleListTasks` đọc `sort`, kiểm tra giá trị hợp lệ, xếp danh sách trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn và theo tên

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Consumes: cấu trúc task hiện có (`due_date`, `title`) trong `data/tasks.json`
- Produces: `compareByDueDate(a, b) -> number` (hạn sớm trước; `due_date` null xếp cuối); `compareByTitle(a, b) -> number` (A-Z theo tiếng Việt/locale `vi`)

- [ ] **Step 1: Viết `compareByDueDate(a, b)` trong `src/utils/sort.js`**
  - Nếu cả hai có `due_date`: so sánh chuỗi YYYY-MM-DD.
  - Nếu một bên null: null xếp sau.
- [ ] **Step 2: Viết `compareByTitle(a, b)` trong `src/utils/sort.js` bằng `localeCompare` với locale `vi`**
- [ ] **Step 3: Export cả hai hàm**
- [ ] **Step 4: Kiểm bằng lệnh**

Run: `node -e "const { compareByDueDate } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort(compareByDueDate).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4`

Run: `node -e "const { compareByTitle } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort(compareByTitle).map(x => x.id).join(','))"`
Expected: `2,1,4,3,5,6`

Run: `npm run check`
Expected: exit code 0, output chứa `Kiểm tên: 0 lỗi.` và `pass 6` và `fail 0`

- [ ] **Step 5: Dừng để Nam đọc diff** (không commit)

### Task 2: Thêm tham số sort vào GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `compareByDueDate`, `compareByTitle` (Task 1); `sendError` mã `INVALID_QUERY` hiện có
- Produces: `GET /tasks` hỗ trợ `sort=due_date|-due_date|title`; giá trị sai trả 400 `INVALID_QUERY`; không gửi `sort` giữ nguyên thứ tự

- [ ] **Step 1: Trong `handleListTasks`, đọc `query.get('sort')` khi `query.has('sort')`**
- [ ] **Step 2: Nếu `sort` có giá trị không thuộc `due_date`, `-due_date`, `title` thì trả `sendError(res, 400, 'INVALID_QUERY', 'Tham số sort không hợp lệ.')`**
- [ ] **Step 3: Sau khi lọc `done` (nếu có), áp dụng sort: `due_date` dùng `compareByDueDate`; `-due_date` dùng đảo ngược `compareByDueDate`; `title` dùng `compareByTitle`**
- [ ] **Step 4: Không gửi `sort` thì không đổi thứ tự danh sách**
- [ ] **Step 5: Cập nhật dòng `GET /tasks` trong `docs/api.md` thêm `sort=due_date|-due_date|title` và lỗi `INVALID_QUERY` khi sort sai**
- [ ] **Step 6: Kiểm tra bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200 và body JSON có các id theo thứ tự 1,2,5,3,6,4

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200 và body JSON có các id theo thứ tự 6,3,5,2,1,4

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200 và body JSON có các id theo thứ tự 2,1,4,3,5,6

Run: `node scripts/try-request.js GET "/tasks?sort=created_at"`
Expected: HTTP 400 và body JSON có `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200 và body JSON có các id theo thứ tự 1,2,3,4,5,6

- [ ] **Step 7: Dừng để Nam đọc diff** (không commit)

### Task 3: Kiểm tra kết hợp với done và kiểm tra tự động

**Files:**
- Modify: `src/routes/tasks.js` (chỉ nếu cần sửa lỗi phát hiện ở bước kiểm tra)
- (Không sửa test có sẵn, không sửa data/)

**Interfaces:**
- Consumes: Task 2
- Produces: hành vi sort kết hợp đúng với `done`; kiểm tự động hiện có vẫn qua

- [ ] **Step 1: Kiểm tra sort kết hợp với filter `done=false`**
- [ ] **Step 2: Kiểm tra dữ liệu không bị đổi**
- [ ] **Step 3: Chạy kiểm tra tự động**

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200 và body JSON có các id theo thứ tự 2,5,3,6,4

Run: `git status --short data/`
Expected: không in gì (exit code 0, output rỗng)

Run: `npm run check`
Expected: exit code 0, output chứa `Kiểm tên: 0 lỗi.` và `pass 6` và `fail 0`
