# Trả lời Bài tập 03 (Session 11): Đỏ nhưng đỏ sai lý do

- Họ tên: Hoàng Thiên Sơn
- Lớp: HN-K24-CNTT3

## 1. Chạy `npm test` ban đầu — Đỏ vì môi trường hay đỏ vì hành vi?

- **Dòng lỗi đầu tiên:**
  ```text
  Error [ERR_MODULE_NOT_FOUND]: Cannot find module '/Users/boizi/Desktop/Code/AI DRIVEN/Session 11/homework-session-11-bank/ex03/app/tests/support/server.js' imported from /Users/boizi/Desktop/Code/AI DRIVEN/Session 11/homework-session-11-bank/ex03/app/tests/blank-title.test.js
  ```
- **Tổng kết lần chạy đầu (`evidence/01-red-wrong-reason.txt`):** `tests 9, pass 8, fail 1` (cả tệp `tests/blank-title.test.js` bị văng lỗi lúc nạp module nên hai test `T1` và `T2` thậm chí chưa được đăng ký chạy).
- **Máy chủ đã được gọi chưa?**
  **Chưa.** Node.js báo lỗi `ERR_MODULE_NOT_FOUND` ngay ở bước phân giải câu lệnh `import {startTestServer} from './support/server.js'` (tệp thật là `./support/app-server.js`). Hàm `before()` chưa hề chạy, `startTestServer()` chưa được gọi, và không có bất kỳ request `POST /api/bookings` nào được gửi tới máy chủ. Do đó đây là **đỏ sai lý do** (lỗi đường dẫn import của test), chưa được phép viết code sản phẩm.

## 2. Sửa riêng lỗi làm test không chạy được (không sửa code sản phẩm)

- Chỉ sửa đúng dòng 3 trong `tests/blank-title.test.js`:
  - Trước: `import {startTestServer} from './support/server.js';`
  - Sau: `import {startTestServer} from './support/app-server.js';`
- Không sửa bất kỳ tệp nào trong `server/` hay `src/`.

## 3. Chạy lại `npm test` — Đỏ đúng lý do & Commit riêng tệp test

- **Tổng kết (`evidence/02-red-right-reason.txt`):** `tests 10, pass 9, fail 1` (`T2` và 8 test cũ đều qua; riêng `T1` đỏ).
- **Dòng lỗi nhận / mong của `T1`:**
  ```text
  AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
  201 !== 400
  ```
  (Nhận `201`, mong `400`: máy chủ đã thực sự nhận request `POST /api/bookings` với `title: '   '` nhưng vì kiểm tra `!title` vẫn coi chuỗi toàn dấu cách là hợp lệ nên trả `201` thay vì `400`.)
- **Commit riêng tệp test:** `309c752` — `test: sửa import app-server để test đỏ đúng lý do (201 !== 400)` (chỉ đổi `tests/blank-title.test.js`: `+1/-1` dòng).

## 4. Viết code sản phẩm để cả bộ qua (không sửa tệp test) & Kiểm `git diff --stat`

- Sửa `server/index.js`: chuẩn hóa `const trimmedTitle = typeof title === 'string' ? title.trim() : '';`, kiểm tra `!trimmedTitle` để trả `400` (`Thông tin chưa hợp lệ`) khi nội dung chỉ gồm dấu cách, và lưu `trimmedTitle` khi thêm lịch đơn lẫn lịch lặp hằng tuần.
- **Kết quả `npm test` (`evidence/03-green-all-pass.txt`):** `tests 10, pass 10, fail 0`.
- **Kiểm tra bằng `git diff --stat` (`evidence/04-git-diff-stat.txt`) và `git diff -- tests`:**
  ```text
   server/index.js | 7 ++++---
   1 file changed, 4 insertions(+), 3 deletions(-)
  ```
  `git diff -- tests` không in gì — xác nhận không sửa tệp test.
- **Commit phần code sản phẩm:** `7946831` — `feat: từ chối nội dung cuộc họp chỉ gồm dấu cách`.

## 5. Kiểm tra trên trình duyệt & Ảnh chụp màn hình

| Trường hợp thử trên trình duyệt (`http://localhost:5191`) | Đầu vào ô `Nội dung` | Kết quả mong đợi | Bằng chứng trong `evidence/` |
|---|---|---|---|
| 1. Nội dung toàn dấu cách | `   ` (3 dấu cách) | Từ chối đặt, hiện thông báo lỗi `Vui lòng nhập nội dung cuộc họp` | `evidence/05-browser-blank-title.png` *(chụp khi mở trình duyệt tại `http://localhost:5191`)* |
| 2. Nội dung bình thường | `Họp nhóm tuần này` | Đặt thành công, hiện thông báo `Đã đặt phòng` | `evidence/06-browser-normal-title.png` *(chụp khi mở trình duyệt tại `http://localhost:5191`)* |
