# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra và phân loại đủ 8 phát hiện trong `docs/agent-review.md` theo 5 mức (`đã xác nhận`, `đúng nhưng đã biết`, `tùy bối cảnh`, `chưa kiểm`, `sai`), đối chiếu mã nguồn, `AGENTS.md`, `docs/reschedule-plan.md` và chạy thử thực tế bằng request thật. | Agent đọc `server/index.js`, `src/MyBookingsView.jsx`, `AGENTS.md`, `docs/reschedule-plan.md`, `tests/*` và chạy script gửi 8 request thật tới server tạm (`tests/server-helper.js`), sau đó lập bảng đầy đủ trong `docs/reviews/review-report.md`. | Đối chiếu trực tiếp output thực tế lưu tại `evidence/01-verify-8-findings.txt` (ví dụ `#1` trả `201` với `savedTitleLength=2097152`, `#2` trả `400`, `#3` trả `[]`, `#8` trả `400`) và đọc lại các dòng mã tương ứng trong `server/index.js`. |
| 2 | Chọn một lỗi đã xác nhận đáng sửa nhất (phát hiện `#1`), chỉ sửa đúng lỗi đó có kèm test hồi quy, giữ nguyên các mục khác, rồi kiểm tra `git diff --stat`. | Agent thêm test hồi quy vào `tests/safety.api.test.js` (kiểm tra payload lớn trả `413`, không lưu DB, `/api/health` trả `200`), bổ sung giới hạn `MAX_BOOKING_BODY_BYTES = 64 * 1024` trong `server/index.js`, chạy `npm test` và `git diff --stat`. | Chạy `npm test` thấy toàn bộ `28/28` test đạt (`evidence/02-npm-test-after-fix.txt`) và chạy `git diff --stat` (`evidence/03-git-diff-stat.txt`) xác nhận chỉ có `server/index.js` và `tests/safety.api.test.js` thay đổi. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ở bản sửa đầu tiên cho phát hiện `#1`, khi payload vượt quá `64 KB`, code dùng `break` thoát sớm khỏi vòng lặp `for await (const chunk of request)` rồi trả `413` mà không gửi header `connection: 'close'` và chưa kiểm tra `content-length` trước. Điều này làm kết nối HTTP keep-alive bị đóng dở khiến request kế tiếp (`/api/health`) gặp lỗi `fetch failed` sau 6 giây.
- Phát hiện bằng cách nào: Chạy bộ kiểm thử `npm test` ngay sau khi sửa; test mới `rejects an oversized booking payload with 413 and does not save it` thất bại ở bước gọi `GET /api/health` với lỗi `TypeError: fetch failed` (`duration_ms: 6017.8`).
- Đã xử lý và kiểm lại ra sao: Bổ sung kiểm tra `request.headers['content-length']` trước khi đọc stream và đặt header `connection: 'close'` khi trả `413`. Chạy lại `npm test`: toàn bộ `28/28` test đạt trong ~675 ms, không còn lỗi kết nối (`evidence/02-npm-test-after-fix.txt`).
