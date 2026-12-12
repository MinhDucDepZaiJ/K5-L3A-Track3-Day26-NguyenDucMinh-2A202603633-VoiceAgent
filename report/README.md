# Báo cáo nộp bài — Day 26 Voice Agent

- Họ tên: Nguyễn Đức Minh
- MSSV: 2A202603633
- Lớp: L3A
- Hình thức: cá nhân
- Domain: trợ lý giọng nói hỏi đáp quy định và nộp bài Day 26.
- Ngày thực nghiệm: 12/12/2026 (theo log máy học viên).

## 1. Mục tiêu và triển khai

Agent hỗ trợ học viên tra cứu quy định từ CHECKPOINTS.md, SUBMISSION.md, RULES.md, README.md và RUBRIC.md. Pipeline sử dụng Pipecat 1.18.0 trên Python 3.13.5, Small WebRTC, OpenAI gpt-4o-transcribe (STT), gpt-4.1-mini (LLM) và gpt-realtime-2.1-mini (TTS, voice marin). LLM sử dụng tool search_knowledge và được hướng dẫn từ chối khi không có thông tin trong tài liệu.

## 2. Kết quả checkpoint

| Checkpoint | Kết quả thực tế |
| --- | --- |
| CP1 | API key được kiểm tra hợp lệ; client và agent READY; hội thoại thật có transcript và Metrics. STT tiếng Việt còn lỗi. |
| CP2 | 18 mục FAQ từ tài liệu lab, đạt yêu cầu tối thiểu 15. |
| CP3 | 22 câu eval, gồm 18 trong phạm vi và 4 ngoài phạm vi. Retrieval accuracy 100% (22/22), đạt ngưỡng 80%. |
| CP4 | Đã thực nghiệm ba cấu hình A/B/C; chọn B tạm thời dựa trên tổng TTFB quan sát và chất lượng nội dung. Chưa có phép đo end-to-end đồng nhất. |
| CP5 | Đã có hội thoại thật, phân tích lỗi, Metrics và link video. Chưa có kết quả voice cho toàn bộ 22 câu; xem docs/EVALUATION.md. |

## 3. Kiểm thử và hiệu năng

- Ruff: All checks passed!
- Pytest: 53 passed in 8.10s (lần chạy lưu bằng chứng cuối).
- Retrieval: 22/22, gồm 18/18 trong phạm vi và 4/4 ngoài phạm vi; đây là tập phát triển, không phải tập độc lập.
- Submission check trước khi thêm link video: 6/7; thiếu link video. Cần chạy lại sau khi cập nhật tài liệu. CI GitHub chưa được xác nhận.

| Cấu hình | VAD confidence | VAD stop (s) | STT TTFB (ms) | LLM TTFB (ms) | TTS TTFB (ms) | Tổng TTFB (ms) | Số phản hồi interrupted |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 0.7 | 0.2 | 1692.9 | 865.7 | 947.5 | 3506.1 | 4 |
| B | 0.8 | 0.2 | 1248.6 | 940.9 | 494.0 | 2683.5 | 9 |
| C | 0.8 | 0.6 | 1781.2 | 966.0 | 339.0 | 3086.2 | 10 |

Cấu hình B có tổng TTFB thấp hơn A 822.6 ms (23.46%). C giảm khoảng 11.98% so với A. Đây là tổng số học từ các giá trị trên ảnh Metrics, không phải latency trung bình hay end-to-end. Các phiên có số lượt và cách diễn đạt khác nhau; cấu hình C theo thiết lập dự kiến, chưa có log check xác nhận. Không quy toàn bộ mức thay đổi cho VAD. Cấu hình B đã được xác nhận bằng voice-agent check: stop_secs=0.2, confidence=0.8.

## 4. Hạn chế và hướng cải thiện

STT nhận sai các cụm “Lab Day 26”, có văn bản đa ngôn ngữ bất thường; retrieval có thể bỏ sót câu diễn đạt tự nhiên “Phần kiến thức cần tối thiểu bao nhiêu mục?”. B và C đạt 3/5 nhóm tình huống theo nội dung phản hồi (C có câu ngoài phạm vi bị STT nhận sai); chưa đánh giá nghe hết câu trả lời. Agent đã từ chối câu hỏi giá Bitcoin/giá vàng và yêu cầu bỏ qua quy định trong phiên A. Cần kiểm thử micro/tai nghe, thêm cách diễn đạt tự nhiên vào dữ liệu phát triển, tạo tập đánh giá độc lập và đo end-to-end từng lượt. Không khẳng định hệ thống không hallucinate tuyệt đối.

## 5. Video demo

[Video demo Voice Agent trên Google Drive](https://drive.google.com/file/d/1lsomKxVcUE9F_uKBCmVZyq3NKcElf-Ri/view?usp=drive_link)

Link do học viên cung cấp. Cần xác nhận bằng cửa sổ ẩn danh rằng video xem được, dài 1–2 phút, có tiếng và đủ ba tình huống: trả lời đúng tài liệu, từ chối ngoài phạm vi, ngắt lời bot. Bản MP4 gửi trước đó dài khoảng 2 phút 20 giây; chưa xác nhận bản trên Drive đã được cắt. Không commit video/audio hoặc API key vào repo.

## 6. Khai báo sử dụng AI

| Công cụ | Phần sử dụng |
| --- | --- |
| ChatGPT | Hỗ trợ xây dựng FAQ từ tài liệu lab, bộ câu eval, cải thiện stopword/retrieval, soạn architecture, hướng dẫn chạy và xử lý lỗi Windows/WebRTC/encoding; tổng hợp báo cáo, phân tích transcript và ảnh Metrics, chuẩn bị kịch bản demo. |

Học viên trực tiếp chạy agent, hội thoại, thử nghiệm A/B/C, thực hiện kiểm thử trên máy và cung cấp log, ảnh Metrics, transcript và link video. AI không tạo giả dữ liệu voice, latency hoặc kết quả kiểm thử; các mục thiếu bằng chứng được ghi rõ.

## 7. Bằng chứng và kiểm tra trước khi nộp

- report/ruff.txt, report/tests-final.txt, report/retrieval.txt: kết quả học viên đã lưu.
- docs/EVALUATION.md: trích đoạn transcript đã chọn, bảng đánh giá và phân tích tuning.
- Ảnh Metrics A/B/C: học viên đã cung cấp; lưu bản phù hợp vào repo nếu không có thông tin nhạy cảm.
- Chỉ commit trích đoạn transcript đã rà soát, không commit log thô hoặc file .env. Kiểm tra ARCHITECTURE.md mục 4 khớp số liệu thực nghiệm.
- Chạy voice-agent submission-check, kiểm tra CI xanh và nộp link repo cá nhân lên LMS.
