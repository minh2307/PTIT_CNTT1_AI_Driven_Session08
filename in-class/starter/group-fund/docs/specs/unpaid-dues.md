# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.

1. Tháng có người nộp thiếu (cộng dồn nhiều lần trong tháng, so tên bằng `samePerson`, không tính khoản chi số âm, chỉ xét thành viên `active: true` lúc chạy lệnh; mức quỹ `MONTHLY_DUES` = 100.000 đ; tên in như trong `data/members.json`, thứ tự theo `data/members.json`): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ: `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ (không nhắn nhầm cả nhóm): `node src/app.js unpaid 2026-09` → `Tháng 09/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Thiếu tham số tháng (báo lỗi như lệnh `total`, câu cách dùng đổi `total` thành `unpaid`): `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
5. Tháng sai dạng (báo lỗi như lệnh `total`): `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
6. Phần cũ không đổi - lệnh `total` vẫn in như trước và test hiện có vẫn qua hết: `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`; `npm test` → mã thoát 0.
7. Sổ quỹ thật không bị đổi (lệnh chỉ in ra màn hình): `git status --short data/` → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc.
- Ghi hay sửa sổ quỹ (`data/`).
- Chuyển tiền nộp dư sang tháng sau.
- Tính theo ngày vào, rời nhóm (chỉ xét `active: true` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm.
