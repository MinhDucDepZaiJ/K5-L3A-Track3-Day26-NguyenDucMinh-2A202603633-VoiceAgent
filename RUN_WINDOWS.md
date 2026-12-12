# Chạy hoàn thiện trên VS Code (Windows PowerShell)

Mở terminal tại thư mục chứa pyproject.toml. Dùng Python 3.11–3.14.

```powershell
py -3 -m venv .venv
$py = '.\.venv\Scripts\python.exe'
& $py -m pip install -e '.[dev]'
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Điền OPENAI_API_KEY thật, không gửi key cho người khác. Sau đó:

```powershell
$va = '.\.venv\Scripts\voice-agent.exe'
& $py -m ruff check .
& $py -m pytest -q
& $va eval
& $va check --online
& $va run
```

Mở http://localhost:7860/client, Connect và cấp quyền micro. Hỏi năm câu đầu trong eval/questions.json để kiểm tra baseline. Dừng bằng Ctrl+C. Chạy lần lượt cấu hình 1–3 dưới đây, mỗi lần hỏi cùng năm câu và đo bằng đồng hồ; đừng cộng TTFB thành latency end-to-end.

```powershell
$env:VAD_STOP_SECS='0.6'; & $va run
# Ctrl+C sau khi đo
$env:VAD_STOP_SECS='1.0'; & $va run
# Ctrl+C sau khi đo
$env:VAD_STOP_SECS='0.6'; $env:LLM_MAX_TOKENS='150'; & $va run
# Ctrl+C sau khi đo
Remove-Item Env:VAD_STOP_SECS, Env:LLM_MAX_TOKENS
```

Chọn cấu hình dựa trên kết quả thật, cập nhật .env.example (không có key thật) và .env tương ứng. Điền ARCHITECTURE.md mục 4. Hỏi đủ 22 câu bằng giọng nói, đối chiếu logs/transcript-*.jsonl, điền docs/EVALUATION.md. Quay video theo report/README.md, dán link Drive thật. Cuối cùng chạy `& $va submission-check` và kiểm tra CI trên GitHub. Không commit .env, transcript thô hay video.
