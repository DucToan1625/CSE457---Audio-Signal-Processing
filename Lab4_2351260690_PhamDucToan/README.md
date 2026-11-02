from pathlib import Path

readme = r"""# Lab 04 – Text-to-Speech (TTS)

## Giới thiệu
Notebook thực hành tổng hợp tiếng nói từ văn bản (Text-to-Speech), bao gồm xử lý văn bản, lựa chọn giọng đọc và tạo âm thanh.

## Yêu cầu
- Python 3.10 trở lên
- Jupyter Notebook hoặc VS Code
- Kết nối Internet khi sử dụng dịch vụ giọng đọc trực tuyến

## Cài đặt môi trường

Mở PowerShell tại thư mục dự án và chạy:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install jupyter ipykernel edge-tts
python -m ipykernel install --user --name lab04-tts --display-name "Python (Lab04 TTS)"
jupyter notebook

Run All Cells
Nhập văn bản
→ Chọn ngôn ngữ
→ Chọn giọng đọc
→ Chọn tốc độ
→ Chạy cell tổng hợp
→ Phát âm thanh để kiểm tra