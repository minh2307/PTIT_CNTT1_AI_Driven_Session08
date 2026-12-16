# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Nam
- Lớp: AIDD
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý (ai, muốn gì, để làm gì) và khớp yêu cầu chị Linh/Hà. | `sed -n '7p' docs/specs/sort-tasks.md` -> "Là người dùng app di động của nhóm, mình muốn xếp danh sách việc..." |
| spec dòng 12 (`sort=due_date`) | Dữ liệu | Sửa | Thiếu việc #4 (due_date null) trong kết quả mong đợi; dữ liệu có 6 việc nên phải nêu rõ vị trí null. Đã bổ sung #4 ở cuối và ghi đề xuất chờ chị Linh duyệt. | `node -e "const t=require('./data/tasks.json'); console.log(t.map(x=>x.id+':'+x.due_date))"` -> `1:2026-12-08,2:2026-12-10,3:2026-12-14,4:null,5:2026-12-13,6:2026-12-18` |
| spec dòng 13 (`sort=-due_date`) | Dữ liệu | Sửa | Cũng thiếu việc #4 (null). Đã bổ sung #4 ở cuối và ghi rõ thứ tự đầy đủ 6 việc. | `node -e "const t=require('./data/tasks.json').filter(x=>x.due_date); console.log(t.length)"` -> `5` (còn 1 việc null bị bỏ sót) |
| spec dòng 14 (`sort=title`) | Dữ liệu | Sửa | Thứ tự kỳ vọng sai/thiếu #4. Với locale `vi`, "Đặt..." đứng trước "Gửi..." nên thứ tự đúng là #2,#1,#4,#3,#5,#6. | `node -e "const t=require('./data/tasks.json'); console.log([...t].sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id).join(','))"` -> `2,1,4,3,5,6` |
| spec dòng 11-16 (thiếu case sort sai) | Mã | Sửa | Spec bỏ sót lỗi khi `sort` sai; Hà yêu cầu báo lỗi như `done=maybe`. Mã hiện có đã dùng `INVALID_QUERY` cho query sai. | `grep -n "INVALID_QUERY" src/routes/tasks.js` -> `11: ... sendError(res, 400, 'INVALID_QUERY', 'Tham số done chỉ nhận true hoặc false.');` |
| spec (thiếu case kết hợp done+sort) | Yêu cầu | Sửa | Hà nói "App hay gọi kèm done=false" nhưng spec không có tiêu chí kết hợp. Đã thêm tiêu chí `done=false&sort=due_date`. | `sed -n '1,40p' ../linh-request.txt` (không có), `sed -n '1,40p' ../agent-session.txt` -> "App hay gọi kèm done=false." |
| plan Task 2 Step 3 (dòng 52) | Đối chiếu | Sửa | Bước kiểm tra mơ hồ "danh sách đã được xếp theo hạn, chạy ổn là xong" và không có `Expected:` cụ thể; không so được kết quả. Đã thay bằng lệnh + Expected có thứ tự id rõ ràng. | `sed -n '50,58p' docs/plans/sort-tasks.md` (bản cũ) -> `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` |
| plan Task 3 (dòng 59-66) | Đối chiếu | Sửa | Task 3 không có lệnh trong backtick và không có Expected, lại "kiểm tra lại toàn bộ" (quá mơ hồ/to). Đã đổi thành task kiểm tra kết hợp `done+sort`, kiểm `git status --short data/`, và `npm run check` với Expected cụ thể. | `sed -n '59,70p' docs/plans/sort-tasks.md` (bản cũ) -> `- [ ] **Step 2: Kiểm tra: đảm bảo mọi thứ hoạt động đúng, không có lỗi gì**` (không có Run/Expected) |
| plan Task 1 (thiếu xử lý null due_date) | Đối chiếu | Sửa | Plan chỉ nói "So hai chuỗi due_date..." nhưng không nói việc null xếp đâu; spec ban đầu cũng thiếu case này. Đã bổ sung rule null xếp cuối và lệnh kiểm trả đủ 6 id. | `node -e "const t=require('./data/tasks.json'); console.log(t.filter(x=>!x.due_date).map(x=>x.id))"` -> `[ 4 ]` |
| plan Global Constraints (dòng 18-22) | Mã | Giữ | Ràng buộc khớp AGENTS.md (không sửa data/test, không cài gói, không commit, sendError/mã có sẵn). | `sed -n '1,40p' AGENTS.md` -> "Không sửa data/...", "Lỗi trả bằng sendError...", "Không cài gói npm", "Không git commit..." |
