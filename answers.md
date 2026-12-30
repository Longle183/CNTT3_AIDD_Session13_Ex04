# Trả lời bài tập ex04 — Tám phát hiện, không phải cái nào cũng đúng

## 1. Biên bản phân loại 8 phát hiện
Xem đầy đủ bảng phân loại, cách thử thực tế và quyết định tại [`docs/reviews/review-report.md`](docs/reviews/review-report.md).

Tóm tắt kết quả phân loại:
- **Đã xác nhận (2):** `#1` (Cao — không giới hạn kích thước dữ liệu `POST /api/bookings`), `#6` (Trung bình — đặt được ngày đã qua).
- **Sai (3):** `#2` (`weeks: 100` đã bị chặn `400`), `#3` (`GET /api/bookings?owner=...` đã dùng truy vấn tham số hóa `?`, không bị SQL injection), `#8` (`roomId` không tồn tại đã trả `400`).
- **Tùy bối cảnh (2):** `#4` (ứng dụng không có đăng nhập theo `AGENTS.md` mục 6), `#7` (hủy lại lịch đã hủy trả `200` với `cancelledIds: []`, tùy quy ước thiết kế lũy đẳng).
- **Đúng nhưng đã biết (1):** `#5` (nút đổi giờ trên màn `Lịch của tôi` đã được ghi trong `docs/reschedule-plan.md` là `Chưa làm, để đợt sau`).

## 2. Lỗi đã xác nhận đáng sửa nhất và lý do chọn
- **Chọn sửa:** Phát hiện **#1** (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên).
- **Lý do:**
  1. Là lỗi mức **Cao** duy nhất được xác nhận (ba mục mức Cao khác `#2, #3, #8` đều sai, còn `#4` là tùy bối cảnh theo `AGENTS.md`).
  2. Gửi payload nhiều MB vào `POST /api/bookings` bị đọc toàn bộ vào RAM và lưu thẳng vào SQLite (đã thử 2 MB và server trả `201`), gây rủi ro cạn bộ nhớ và phình CSDL.
  3. Phạm vi sửa gọn trong `POST /api/bookings` (giới hạn `64 KB`, vượt quá trả `413`), không phá vỡ 27 test hiện có (khác với `#6` nếu chặn ngày quá khứ ở `POST /api/bookings` sẽ làm hỏng 3 test tạo dữ liệu quá khứ trong `tests/booking.api.test.js`).

## 3. Kiểm tra phạm vi thay đổi bằng `git diff --stat`

Kết quả chạy `git diff --stat` sau khi sửa lỗi `#1` và viết test:

```text
 server/index.js          | 30 ++++++++++++++++++++++++++++--
 tests/safety.api.test.js | 18 ++++++++++++++++++
 2 files changed, 46 insertions(+), 2 deletions(-)
```

**Đánh giá phạm vi:**
- **Không có tệp mã nguồn nào bị sửa ngoài phạm vi.**
- Chỉ có đúng 2 tệp mã/test thay đổi:
  - `server/index.js`: bổ sung hằng số `MAX_BOOKING_BODY_BYTES = 64 * 1024` và kiểm tra kích thước payload riêng cho `POST /api/bookings` (trả `413` kèm thông báo tiếng Việt khi vượt quá).
  - `tests/safety.api.test.js`: thêm 1 test hồi quy kiểm tra payload vượt giới hạn trả `413`, không lưu vào CSDL và server vẫn sống (`/api/health` trả `200`).
- Các mục còn lại (`#2`–`#8`) và toàn bộ giao diện React trong `src/` được giữ nguyên hoàn toàn.
- Các tệp bổ sung khác chỉ là tài liệu và bằng chứng theo yêu cầu nộp bài (`docs/reviews/review-report.md`, `answers.md`, `ai-log.md`, `evidence/*`).
