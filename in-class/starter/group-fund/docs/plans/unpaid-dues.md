# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` có hàm `unpaidLines(entries, members, month)` trả các dòng cần in. `src/app.js` chỉ đọc đối số, gọi hàm, in và đặt mã thoát. Dữ liệu chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES` có sẵn.
- Không sửa `data/`; không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task.
- Agent không tự commit.

---

### Task 1: Tạo hàm tính người chưa nộp đủ trong `src/dues.js`

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` từ `src/ledger.js`; `monthLabel` từ `src/month.js`; `vnd` từ `src/format.js`; `samePerson` từ `src/people.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Tạo `src/dues.js` và export `unpaidLines(entries, members, month)`**
- [ ] **Step 2: Lọc khoản của tháng bằng `entriesOfMonth(entries, month)`; nếu không có khoản nộp nào (amount > 0) thì trả về `['Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.']`**
- [ ] **Step 3: Duyệt `members` theo thứ tự mảng, chỉ lấy `active === true`; cộng dồn các khoản dương của tháng theo `samePerson`; khoản âm bỏ qua; tính thiếu = `MONTHLY_DUES - đã nộp` (nếu > 0)**
- [ ] **Step 4: Nếu không ai thiếu: trả `['Tháng <MM/YYYY>: mọi người đã nộp đủ.']`. Nếu có người thiếu: trả dòng đầu + các dòng `- <tên>: còn thiếu <vnd(số)>` theo thứ tự members**
- [ ] **Step 5: Kiểm tra bằng lệnh (sau khi có Task 2 nối lệnh sẽ chạy thực tế; ở task này kiểm tra hàm bằng node -e)**

Run: `node -e "const {unpaidLines}=require('./src/dues'); const {loadEntries,loadMembers}=require('./src/ledger'); const {parseMonth}=require('./src/month'); console.log(unpaidLines(loadEntries(),loadMembers(),parseMonth('2026-10')).join('\n'))"`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.`

- [ ] **Step 6: Dừng để Nam đọc diff**

### Task 2: Nối lệnh `unpaid` vào `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` từ `src/dues.js` (Task 1); `parseMonth`, `loadEntries`, `loadMembers`.
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>` in dòng/danh sách và đặt mã thoát.

- [ ] **Step 1: Thêm `require` cho `unpaidLines` và `loadMembers` trong `src/app.js`**
- [ ] **Step 2: Thêm nhánh `command === 'unpaid'`: nếu thiếu tháng thì `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và `return 1`**
- [ ] **Step 3: Nếu tháng sai dạng (`parseMonth` trả null) thì `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và `return 1`**
- [ ] **Step 4: Gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log`, trả `0`**
- [ ] **Step 5: Kiểm tra trường hợp có người thiếu**

Run: `node src/app.js unpaid 2026-11`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
(mã thoát 0)

- [ ] **Step 6: Kiểm tra trường hợp mọi người đã nộp đủ**

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` (mã thoát 0)

- [ ] **Step 7: Dừng để Nam đọc diff**

### Task 3: Kiểm tra các trường hợp biên và lỗi

**Files:**
- Modify: `src/dues.js` (chỉ nếu cần sửa lỗi phát hiện khi kiểm)
- Modify: `src/app.js` (chỉ nếu cần sửa lỗi phát hiện khi kiểm)

**Interfaces:**
- Consumes: Task 1, Task 2.
- Produces: hành vi đúng cho tháng chưa có khoản nộp, thiếu tháng, tháng sai dạng.

- [ ] **Step 1: Kiểm tra tháng chưa có khoản nộp nào trong sổ quỹ**

Run: `node src/app.js unpaid 2026-09`
Expected: `Tháng 09/2026 chưa có khoản nộp nào trong sổ quỹ.` (mã thoát 0)

- [ ] **Step 2: Kiểm tra thiếu tham số tháng**

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` (mã thoát 1)

- [ ] **Step 3: Kiểm tra tháng sai dạng**

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` (mã thoát 1)

- [ ] **Step 4: Dừng để Nam đọc diff**

### Task 4: Kiểm tra không ảnh hưởng phần cũ

**Files:**
- (Không sửa file)

**Interfaces:**
- Consumes: Task 2, Task 3.
- Produces: xác nhận `total`, test, và `data/` không bị ảnh hưởng.

- [ ] **Step 1: Kiểm tra lệnh total vẫn như trước**

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` (mã thoát 0)

- [ ] **Step 2: Kiểm tra test hiện có**

Run: `npm test`
Expected: (mã thoát 0)

- [ ] **Step 3: Kiểm tra sổ quỹ thật không bị đổi**

Run: `git status --short data/`
Expected: (mã thoát 0)
