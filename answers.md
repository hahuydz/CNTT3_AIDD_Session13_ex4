# S13 Bài 04 — Tám phát hiện, không phải cái nào cũng đúng

- **Sinh viên:** Hoàng Thiên Sơn
- **Lớp:** HN-K24-CNTT3
- **Dự án:** `ex04/app`

---

## 1. Tổng hợp phân loại 8 phát hiện

Chi tiết cách thử, phân loại và quyết định cho từng phát hiện được lập đầy đủ trong [`docs/reviews/review-report.md`](docs/reviews/review-report.md) (bằng chứng chạy thật lưu tại [`evidence/02-verify-8-findings.txt`](evidence/02-verify-8-findings.txt)).

| Phân loại | Số lượng | Các phát hiện |
|---|---:|---|
| **đã xác nhận** | 2 | `#1` (không giới hạn kích thước body `POST /api/bookings`), `#6` (đặt được lịch cho ngày đã qua) |
| **đúng nhưng đã biết** | 2 | `#4` (không có đăng nhập/phân quyền — ghi ở `AGENTS.md` mục 6), `#5` (`MyBookingsView` chưa có nút đổi giờ — `docs/reschedule-plan.md` Task 4 ghi để đợt sau) |
| **tùy bối cảnh** | 1 | `#7` (hủy lại lịch đã hủy trả `200` với `cancelledIds: []` — hành vi idempotent hợp lý) |
| **sai** | 3 | `#2` (`weeks=100` thực tế đã bị chặn `400`), `#3` (`?owner=...` đã dùng `?` parameterized query, không bị SQLi), `#8` (`roomId: 9999` thực tế đã bị chặn `400` và có test xanh) |
| **chưa kiểm** | 0 | — |

---

## 2. Lỗi đã xác nhận đáng sửa nhất và lý do chọn

- **Chọn sửa:** Phát hiện **#1** — `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên.
- **Lý do chọn #1 thay vì #6:**
  1. **Rủi ro an toàn cao nhất đã được xác nhận:** Khi thử gửi `title` dài 2 MB (`2.097.152` ký tự), máy chủ chấp nhận `HTTP 201` và lưu nguyên chuỗi 2 MB vào SQLite, dễ bị khai thác làm đầy RAM/đĩa hoặc làm chậm mọi lệnh `GET /api/bookings`.
  2. **Sửa gọn, không phá hành vi cũ:** Giới hạn body `16 KB` (`MAX_BODY_BYTES = 16 * 1024`) cho `POST /api/bookings` và trả `413 Payload Too Large` kèm test tự động trong `tests/safety.api.test.js` hoàn toàn không xung đột với 27 test hiện có.
  3. **Vì sao chưa sửa #6 ở đợt này:** Bộ test `tests/booking.api.test.js` đang chủ động gọi `POST /api/bookings` với ngày quá khứ (`localIsoDate(-2)`, `localIsoDate(-7)`) để dựng dữ liệu kiểm tra quy tắc cấm hủy/đổi giờ lịch đã qua; cần chốt rõ spec và đổi cách seed dữ liệu test trước khi chặn ngày quá khứ.

---

## 3. Kiểm tra phạm vi thay đổi (`git diff --stat`)

Lệnh kiểm tra cho commit sửa lỗi `746469b` (lưu tại [`evidence/04-fix-git-diff-stat.txt`](evidence/04-fix-git-diff-stat.txt)):

```text
 server/index.js          | 36 ++++++++++++++++++++++++++++++++++--
 tests/safety.api.test.js | 10 ++++++++++
 2 files changed, 44 insertions(+), 2 deletions(-)
```

- **Kết luận phạm vi:** **Không có tệp nào đổi ngoài phạm vi.** Chỉ sửa đúng `server/index.js` (thêm `readRequestBody` giới hạn `16 KB` và trả `413` cho `POST /api/bookings`) và thêm 1 ca test mới trong `tests/safety.api.test.js`. Tất cả 7 phát hiện còn lại (`#2`–`#8`) được giữ nguyên.

---

## 4. Kết quả chạy `npm test` trước và sau khi sửa

| Thời điểm | Tổng số test | Pass | Fail | Bằng chứng |
|---|---:|---:|---:|---|
| Trước khi sửa (`cb1b72f`) | 27 | 27 | 0 | `evidence/01-baseline-npm-test.txt` |
| Sau khi sửa lỗi #1 (`746469b`) | 28 | 28 | 0 | `evidence/03-after-fix-npm-test.txt` |

Ca test mới thêm trong `tests/safety.api.test.js`:
- `rejects oversized booking payload with 413 and stays alive`: gửi `title` dài `200 KB` tới `POST /api/bookings`, kiểm tra mã trả về `413`, có trường `error`, không lưu vào `GET /api/bookings`, và `/api/health` vẫn trả `200`.

---

## 5. Danh sách bằng chứng trong `evidence/`

- `evidence/01-baseline-npm-test.txt`: kết quả `npm test` ban đầu (`27/27 pass`).
- `evidence/02-verify-8-findings.txt`: kết quả gửi yêu cầu thật kiểm chứng đủ 8 phát hiện trong `docs/agent-review.md`.
- `evidence/03-after-fix-npm-test.txt`: kết quả `npm test` sau khi sửa lỗi #1 (`28/28 pass`).
- `evidence/04-fix-git-diff-stat.txt`: kết quả `git diff --stat` của phần sửa lỗi #1.
