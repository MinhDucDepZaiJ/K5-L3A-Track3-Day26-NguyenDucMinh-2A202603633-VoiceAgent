# Hỏi đáp quy định và nộp bài Day 26

Nguồn nội bộ có thật: CHECKPOINTS.md, SUBMISSION.md, RULES.md, README.md và RUBRIC.md của repo.

## Thời lượng lab Day 26?
Lab kéo dài 4 giờ, tổng cộng 240 phút.

## Hạn nộp bài và gia hạn?
Hạn nộp là 23h59 ngày làm lab theo giờ Việt Nam. Coach có thể gia hạn tối đa 48 giờ.

## Quy mô nhóm và bài cá nhân?
Có thể làm cá nhân hoặc nhóm 2–3 người (tối đa 3 thành viên).

## Tên repo cá nhân?
Mẫu tên repo cá nhân: K5-L3A hoặc L3B-Track3-Day26-HoTen-MSSV-VoiceAgent. Họ tên viết không dấu và không khoảng trắng.

## Nộp link LMS?
Mỗi cá nhân tự nộp link repo lên LMS, kể cả khi làm nhóm.

## Số mục knowledge base?
Knowledge base cần tối thiểu 15 mục, mỗi mục có heading cấp hai và nội dung trả lời.

## Số câu eval ngoài phạm vi?
Bộ eval có tối thiểu 15 câu, trong đó ít nhất 3 câu ngoài phạm vi có expect null.

## Ngưỡng retrieval accuracy?
Retrieval accuracy offline phải đạt ít nhất 80 phần trăm.

## Thí nghiệm tuning cấu hình?
Thử ít nhất 3 cấu hình, mỗi cấu hình hỏi cùng ít nhất 5 câu; đo latency, số lần bị cắt lời và độ đúng.

## Độ dài video demo?
Video demo dài 1–2 phút, quay màn hình có tiếng.

## Tình huống trong video demo?
Video cần có câu trả lời đúng tài liệu, câu ngoài phạm vi bị từ chối và một lần ngắt lời bot.

## Quyền xem Google Drive?
Tải video lên Google Drive, đặt quyền bất kỳ ai có đường liên kết đều xem được, dán link file vào report/README.md.

## Bảo mật API key?
Chỉ để API key trong .env, không commit. Nếu lỡ commit key thì thu hồi key ngay tại nhà cung cấp.

## Khai báo sử dụng AI?
Được dùng AI viết code và tài liệu nhưng phải khai báo công cụ và phần đã sử dụng trong report/README.md.

## Transcript và dữ liệu nhạy cảm?
Chỉ đưa trích đoạn transcript vào docs/EVALUATION.md, xóa thông tin cá nhân; không commit file ghi âm hoặc video.

## Số liệu latency và đánh giá thật?
Số liệu latency, transcript và kết quả đánh giá phải đo thật, không được để AI tạo ra.

## Kiểm tra CI trước khi nộp?
Chạy ruff check, pytest và voice-agent submission-check. CI GitHub phải xanh.

## Bài nâng cao có bắt buộc?
Bài nâng cao là tùy chọn, làm sau CP5; tối đa 10 điểm bonus, tổng điểm không quá 100.
