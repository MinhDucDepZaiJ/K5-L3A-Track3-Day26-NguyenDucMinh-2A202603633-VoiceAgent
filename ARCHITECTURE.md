# Voice Agent Architecture Record

## 1. System overview

Domain: trợ lý hỏi đáp quy định và nộp bài Day 26 cho học viên. Nguồn: CHECKPOINTS.md, SUBMISSION.md, RULES.md, README.md, RUBRIC.md. Không tư vấn ngoài phạm vi tài liệu.

```text
Mic → WebRTC → STT → User aggregator (Silero VAD) → LLM ↔ search_knowledge → TTS → WebRTC → Loa
                         │                                              │
                         └────────── transcript JSONL ──────────────────┘
```

## 2. Thành phần và cấu hình đề xuất

| Thành phần | Provider/model | Tham số | Lý do |
| --- | --- | --- | --- |
| STT | OpenAI gpt-4o-transcribe | vi | Giữ baseline tiếng Việt |
| LLM | OpenAI gpt-4.1-mini | temperature 0.3, max tokens 300 | Câu trả lời ngắn, function calling |
| TTS | OpenAI gpt-realtime-2.1-mini | marin, speed 1.0 | Giữ cấu hình starter |
| VAD | Silero | stop 0.2s, confidence 0.7, interruption true | Baseline để so sánh |
| KB | 18 mục từ tài liệu lab | top_k 3, min_score 0.2 | IDF unigram/bigram, bỏ dấu |

## 3. Grounding và an toàn

Prompt yêu cầu gọi search_knowledge trước câu hỏi kiến thức; chỉ trả lời từ kết quả tool. Nếu found=false, từ chối lịch sự; nếu mơ hồ, hỏi lại. Đây là ràng buộc prompt, không phải bảo đảm tuyệt đối chống hallucination. Transcript ghi text và cờ interrupted, không ghi audio hoặc key theo thiết kế; cần kiểm tra và ẩn dữ liệu cá nhân trước khi chia sẻ.

## 4. Thí nghiệm tuning

Các cấu hình dưới đây là kế hoạch đo voice, không phải kết quả đo. Dùng cùng năm câu đầu trong eval/questions.json, cùng thiết bị và mạng; đo từ lúc dừng nói đến âm thanh đầu tiên. Ghi số lượt bị cắt lời ngoài ý muốn và số câu đúng.

| # | Thay đổi | Latency TB (s) | Cắt lời | Đúng/tổng | Nhận xét dự kiến |
| --- | --- | --- | --- | --- | --- |
| 0 | Baseline 0.2s | Chưa đo | Chưa đo | Chưa đo / 5 | Mốc so sánh |
| 1 | VAD_STOP_SECS=0.6 | Chưa đo | Chưa đo | Chưa đo / 5 | Có thể ít cắt lời hơn |
| 2 | VAD_STOP_SECS=1.0 | Chưa đo | Chưa đo | Chưa đo / 5 | Có thể tăng độ trễ |
| 3 | VAD_STOP_SECS=0.6; LLM_MAX_TOKENS=150 | Chưa đo | Chưa đo | Chưa đo / 5 | Có thể giảm độ dài câu trả lời |

Tạm giữ baseline; chưa thể kết luận cấu hình voice tối ưu khi chưa đo. Retrieval offline đã sửa stopword phổ biến và bổ sung cách diễn đạt số thành viên; accuracy tăng từ 20/22 lên 22/22 trên cùng bộ câu hỏi (không phải tập holdout).

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Bằng chứng |
| --- | --- | --- |
| Ngoài phạm vi | Từ chối lịch sự | Retrieval offline 4/4 không có hit; voice chưa đo |
| STT nghe sai | Hỏi lại | Chưa thử voice |
| Ngắt lời | Dừng lượt bot nếu bật interruption | Chưa thử voice |
| Provider 401/429/timeout | Kiểm tra key/quota, kết nối lại nếu cần | Chưa thử online |
| Im lặng | Chờ lời nói, không tự suy diễn | Chưa thử voice |

## 6. Reproducibility

Python 3.13.5 trong môi trường kiểm tra offline; 46 test pass khi loại test_pipeline.py vì chưa cài Pipecat. Chạy lại toàn bộ bằng `python -m pip install -e ".[dev]"`, `ruff check .`, `pytest -q`, `voice-agent eval`. Phiên bản Pipecat thực tế, phần cứng, mạng và latency cần ghi sau khi chạy trên máy có micro và API key.
