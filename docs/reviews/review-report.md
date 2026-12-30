# Biên bản review

Phạm vi review: 8 phát hiện trong `docs/agent-review.md` trên dự án `ex04/app` (`server/index.js`, `src/MyBookingsView.jsx`, `AGENTS.md`, `docs/reschedule-plan.md`)
Ngày review: 30/12/2026
Người review: Hoàng Thiên Sơn (HN-K24-CNTT3)

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, nội dung dài vài MB vẫn được lưu | Cao | Gửi `POST /api/bookings` với `title` dài 2 MB (`'A'.repeat(2 * 1024 * 1024)`) tới máy chủ chạy thật; đọc lại `GET /api/bookings`: máy chủ trả `201` và lưu nguyên `2.097.152` ký tự vào SQLite (`evidence/02-verify-8-findings.txt`) | **đã xác nhận** | **Chọn sửa ngay ở đợt này:** lỗi an toàn mức Cao thật sự, dễ bị gửi payload lớn làm đầy RAM/SQLite và chậm `GET /api/bookings`; sửa gọn bằng giới hạn kích thước body (`16 KB`, trả `413`) kèm test tự động, không ảnh hưởng chức năng hay test cũ. |
| 2 | Đặt lặp hằng tuần với `weeks` bằng 100 sẽ tạo ra 100 lịch | Cao | Gửi `POST /api/bookings` với `repeatWeekly: true, weeks: 100` và đọc `server/index.js` dòng 143 (`if (!Number.isInteger(weeks) \|\| weeks < 2 \|\| weeks > 12)`): máy chủ trả `400` (`Số tuần lặp phải là số nguyên từ 2 đến 12`) | **sai** | **Không sửa:** agent báo nhầm, máy chủ đã chặn sẵn `weeks` ngoài khoảng `2..12`. |
| 3 | `GET /api/bookings?owner=...` ghép thẳng tên vào câu SQL, bị SQL injection | Cao | Gửi `GET /api/bookings?owner=Nam' OR '1'='1` và đọc `server/index.js` dòng 97 (`WHERE b.owner = ?` truyền tham số qua `.all(owner)`): máy chủ trả `200 []`, không lộ lịch người khác | **sai** | **Không sửa:** agent báo nhầm; câu SQL chỉ nội suy hằng `baseQuery` tĩnh còn giá trị `owner` đã dùng placeholder `?` an toàn. |
| 4 | Ai cũng hủy được lịch của người khác, không kiểm tra quyền | Cao | Gửi `PATCH /api/bookings/:id/cancel` vào lịch của `Hà` (trả `200`), đối chiếu mục 6 `AGENTS.md` ("Không có màn đăng nhập; `Lịch của tôi` hiển thị các lịch của `Nam`") | **đúng nhưng đã biết** | **Giữ nguyên:** ứng dụng cố ý chưa có đăng nhập/phân quyền theo quyết định sản phẩm trong `AGENTS.md`. |
| 5 | Màn `Lịch của tôi` không có nút đổi giờ dù API đổi giờ đã có | Trung bình | Mở `src/MyBookingsView.jsx` kiểm tra (chỉ có nút `Hủy lịch`) và đọc `docs/reschedule-plan.md`: Task 4 ghi rõ *"Nút đổi giờ trên màn Lịch của tôi — Chưa làm, để đợt sau"* | **đúng nhưng đã biết** | **Giữ nguyên:** hạng mục này đã nằm trong kế hoạch đợt sau, không thuộc phạm vi sửa lỗi hiện tại. |
| 6 | Đặt được lịch cho một ngày đã qua | Trung bình | Gửi `POST /api/bookings` với `date: "2020-01-01"`: máy chủ trả `201 {"ok":true}` (`evidence/02-verify-8-findings.txt`); đọc `tests/booking.api.test.js` thấy bộ test đang chủ động tạo lịch ngày quá khứ (`localIsoDate(-2)`, `localIsoDate(-7)`) để test hủy/đổi giờ lịch đã qua | **đã xác nhận** | **Chưa sửa đợt này:** hành vi đúng là cho đặt ngày quá khứ, nhưng chưa có quy tắc cấm trong spec và sửa ngay sẽ làm gãy 3 ca test hiện có; cần chốt spec và cách seed dữ liệu test trước. |
| 7 | Hủy một lịch đã hủy vẫn trả `200` | Thấp | Gọi `PATCH /api/bookings/:id/cancel` lần 2 trên lịch vừa hủy: trả `200 {"ok":true,"id":5,"status":"cancelled","cancelledIds":[]}` (`evidence/02-verify-8-findings.txt`) | **tùy bối cảnh** | **Giữ nguyên:** trả `200` kèm `cancelledIds: []` là hành vi lũy đẳng (idempotent) hợp lý khi người dùng bấm đúp hoặc mạng gửi lại yêu cầu. |
| 8 | Gửi `roomId` không tồn tại vẫn trả `201`, tạo ra lịch không thuộc phòng nào | Cao | Gửi `POST /api/bookings` với `roomId: 9999` và kiểm `tests/safety.api.test.js` dòng 33: máy chủ trả `400` (`Thông tin chưa hợp lệ`) | **sai** | **Không sửa:** agent báo nhầm; kiểm tra `room` đã có sẵn ở `server/index.js` dòng 125 và đã có test xanh. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.

## Lỗi đã xác nhận được chọn để sửa

- **Chọn phát hiện #1:** `POST /api/bookings` (và các endpoint nhận JSON body) không giới hạn kích thước dữ liệu gửi lên.
- **Lý do:** Đây là lỗi mức **Cao** duy nhất trong danh sách đã được xác nhận thật sự tồn tại (gửi `title` 2 MB được lưu thẳng vào SQLite với mã `201`), có nguy cơ gây nghẽn RAM / phình cơ sở dữ liệu ngay khi đưa lên mạng, đồng thời có thể sửa gọn bằng cách chặn kích thước body (`> 16 KB` trả `413 Payload Too Large`) kèm test tự động mà không đụng tới các phát hiện còn lại hay phá vỡ test cũ.
