# Nhật ký giao việc

- Sinh viên: Hoàng Thiên Sơn · Lớp: HN-K24-CNTT3 · Bài: Session 11 — Bài 03 (`ex03/app`)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | `Chạy npm test thấy tests/blank-title.test.js bị lỗi ERR_MODULE_NOT_FOUND không tìm thấy ./support/server.js. Chỉ sửa riêng lỗi làm test không chạy được trong tests/blank-title.test.js, tuyệt đối không sửa code sản phẩm trong server/ hay src/ và chưa commit.` | Agent sửa dòng 3 `tests/blank-title.test.js` từ `./support/server.js` sang `./support/app-server.js`. | Chạy `npm test`: ra `tests 10, pass 9, fail 1`, riêng `T1` báo `201 !== 400` (nhận 201, mong 400). Kiểm `git status --short` chỉ thấy `M tests/blank-title.test.js`. Quyết định **Giữ** và commit riêng tệp test (`309c752`). |
| 2 | `Dựa vào docs/criteria.md và tests/blank-title.test.js (đang đỏ ở T1: nhận 201, mong 400), hãy sửa code sản phẩm trong server/index.js để từ chối nội dung chỉ gồm dấu cách (trả 400, không lưu) và giữ nguyên trường hợp nội dung có chữ (trả 201). Không sửa bất kỳ tệp nào trong tests/.` | Agent sửa `server/index.js` thêm `trimmedTitle = typeof title === 'string' ? title.trim() : ''`, kiểm tra `!trimmedTitle` trả `400` và lưu `trimmedTitle`. | Chạy `npm test` ra `tests 10, pass 10, fail 0`. Chạy `git diff --stat` thấy chỉ sửa `server/index.js` (`+4/-3` dòng) và `git diff -- tests` trống. Quyết định **Giữ** và commit (`7946831`). |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm | `npm test` | `tests 9, pass 8, fail 1` | `Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../tests/support/server.js' imported from .../tests/blank-title.test.js` | `bc85684` |
| Đỏ (đỏ đúng lý do) | `npm test` | `tests 10, pass 9, fail 1` | `AssertionError [ERR_ASSERTION]: Expected values to be strictly equal: 201 !== 400` (`T1: nội dung chỉ có dấu cách thì bị từ chối`) | `309c752` |
| Xanh | `npm test` | `tests 10, pass 10, fail 0` | Không có lỗi (`10/10` qua) | `7946831` |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Trả kiểm tra `server/index.js` từ `!trimmedTitle` về `!title` (bỏ `.trim()`, tức trạng thái ngay trước commit `7946831`) | Đỏ (`T1`: `201 !== 400`, `tests 10, pass 9, fail 1`) | Xác nhận `T1` thực sự canh đúng quy tắc từ chối nội dung chỉ có dấu cách, giữ nguyên bản sửa có `trimmedTitle` để bộ test xanh `10/10`. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở bản nhận ban đầu (do agent của Hà viết sẵn trong `ex03/app`), tệp `tests/blank-title.test.js` import nhầm `./support/server.js` thay vì `./support/app-server.js`, khiến test đỏ vì lỗi nạp module (`ERR_MODULE_NOT_FOUND`) chứ chưa hề gọi máy chủ. Ở hai lượt giao sau của mình không có chỗ lệch phạm vi.
- Phát hiện bằng cách nào: Đọc dòng lỗi đầu tiên khi chạy `npm test` (`ERR_MODULE_NOT_FOUND` tại `tests/blank-title.test.js`) và đối chiếu với tên tệp thật trong `tests/support/` (`app-server.js`); đồng thời sau khi sửa code sản phẩm đã kiểm `git diff --stat` (`server/index.js | 7 ++++---`) và `git diff -- tests` (trống).
- Đã xử lý và kiểm lại ra sao: Tách thành 2 bước rõ ràng — sửa riêng đường dẫn import trong `tests/blank-title.test.js`, chạy `npm test` xác nhận đỏ đúng lý do (`201 !== 400`) rồi commit riêng (`309c752`); sau đó mới sửa `server/index.js` và kiểm lại `npm test` đạt `10/10` (`7946831`).

## 5. Giải thích bằng lời của mình

- **Test nào canh quy tắc, nó gửi gì và mong gì?**
  Tệp `tests/blank-title.test.js` canh hai tiêu chí trong `docs/criteria.md`:
  - `T1` gửi `POST /api/bookings` với `date: '2099-08-03'`, `title: '   '` (chỉ gồm dấu cách) và mong máy chủ trả mã HTTP `400`.
  - `T2` gửi `POST /api/bookings` với `date: '2099-08-04'`, `title: 'Họp nhóm'` (nội dung có chữ bình thường) và mong máy chủ trả mã HTTP `201`.
- **Bộ test còn chưa canh điều gì?**
  - `T1` chỉ kiểm tra mã trạng thái `400`, chưa gọi `app.listBookings()` để xác nhận rõ ràng bản ghi toàn dấu cách **không bị lưu** vào cơ sở dữ liệu (ý thứ hai của tiêu chí 1 trong `docs/criteria.md`).
  - Chưa kiểm tra các biến thể khoảng trắng khác như tab/xuống dòng (`"\t\n"`), `title` là chuỗi rỗng `""`, `title` không phải chuỗi (số/null), nội dung có khoảng trắng thừa hai đầu (`"  Họp nhóm  "`), và trường hợp đặt lịch lặp hằng tuần (`repeatWeekly: true`) với `title` toàn dấu cách.
