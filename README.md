# CSE457 – Xử lý âm thanh và tiếng nói: Tổng hợp Lab 1 → Lab 5

**Sinh viên:** Phạm Đức Toàn  **MSSV:** 2351260690

Kho này gồm 5 bài thực hành, đi từ phân tích tín hiệu âm thanh số cơ bản đến nhận dạng từ, tổng hợp tiếng nói, tăng cường tiếng nói, nhận dạng người nói và tách nguồn.

## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Cấu trúc kho](#2-cấu-trúc-kho)
3. [Cài đặt môi trường](#3-cài-đặt-môi-trường)
4. [Lab 1 – Phân tích và xử lý tín hiệu âm thanh số](#4-lab-1--phân-tích-và-xử-lý-tín-hiệu-âm-thanh-số)
5. [Lab 2 – Nhận dạng 5 từ bằng MFCC + DTW](#5-lab-2--nhận-dạng-5-từ-bằng-mfcc--dtw)
6. [Lab 3 – Nhận dạng từ lệnh bằng Gaussian HMM](#6-lab-3--nhận-dạng-từ-lệnh-bằng-gaussian-hmm)
7. [Lab 4 – Tổng hợp tiếng nói (TTS)](#7-lab-4--tổng-hợp-tiếng-nói-tts)
8. [Lab 5 – Tăng cường tiếng nói, nhận dạng người nói, tách nguồn ICA](#8-lab-5--tăng-cường-tiếng-nói-nhận-dạng-người-nói-tách-nguồn-ica)
9. [Bảng kết quả tổng hợp](#9-bảng-kết-quả-tổng-hợp)
10. [Hạn chế chung và vấn đề đã biết](#10-hạn-chế-chung-và-vấn-đề-đã-biết)

---

## 1. Tổng quan

| Lab | Chủ đề | Kỹ thuật chính | Kết quả nổi bật |
|---|---|---|---|
| 1 | Phân tích tín hiệu âm thanh số | FFT, STFT/spectrogram, lọc FIR, lượng tử hóa, nén | LPF 2 kHz (201 taps); SNR 8-bit = 21.01 dB; nén m4a 3.78 : 1 |
| 2 | Nhận dạng 5 chữ số (không, một, hai, ba, bốn) | MFCC + CMN, endpoint detection, DTW 1-NN | Accuracy 10/10 (dữ liệu gTTS, ít biến thiên) |
| 3 | Nhận dạng 5 từ lệnh (mở, đóng, lên, xuống, dừng) | Gaussian HMM trái–phải, so sánh DTW | HMM 100% vs DTW 90% (10 file test) |
| 4 | Tổng hợp tiếng nói | Chuẩn hóa văn bản, ghép nối, prosody, Neural TTS (Edge TTS) | Sinh được `neural_tts.mp3` (24 kHz, mono) |
| 5 | Tăng cường, nhận dạng người nói, tách nguồn | Spectral Subtraction, Wiener, MFCC embedding, FastICA | ΔSNR +4.76 / +4.98 dB; Speaker-ID 6/6; ICA |corr| ≈ 0.99999 |

Tất cả kết quả định lượng trong tài liệu này lấy từ **output của notebook và các file CSV** trong từng thư mục Lab. Dữ liệu ở Lab 2, 3, 4, 5 đều là giọng **tổng hợp**, nên các kết quả mang tính minh họa kỹ thuật (xem mục 10).

---

## 2. Cấu trúc kho

```
.
├── README.md                              # file này
├── Lab1_2351260690_PhamDucToan/
│   ├── 2351260690_PhamDucToan.ipynb       # notebook Lab 1
│   ├── report_lab1.pdf                    # báo cáo
│   ├── audio/                             # audio1.m4a, filtered_lpf2k.wav, quantized_8bit.wav
│   └── figures/                           # 7 hình: waveform, FFT, spectrogram, filter, SNR, dung lượng, bitrate
├── Lab2_2351260690_PhamDucToan/
│   ├── Lab2_2351260690.ipynb              # notebook Lab 2
│   ├── Bao_cao_Lab2_final.pdf             # báo cáo
│   ├── dataset/{khong,mot,hai,ba,bon}/    # 5 nhãn × 5 file WAV (gTTS)
│   ├── hinh1..hinh4_*.png                 # endpoint, MFCC, đường DTW, confusion matrix
│   └── results.csv
├── Lab3_2351260690_PhamDucToan/
│   ├── Lab3_2351260690_PhamDucToan_fixed.ipynb
│   ├── dataset/{train,test}/<từ>/*.wav    # train 6 file/lớp, test 2 file/lớp
│   ├── lexicon.txt                        # placeholder
│   ├── outputs_lab3/                      # model .pkl + 5 file CSV
│   └── README.md
├── Lab4_2351260690_PhamDucToan/
│   ├── Lab04_2351260690_PhamDucToan.ipynb
│   ├── inventory/                         # (trống) đặt WAV đơn vị ghép nối vào đây
│   ├── audio_output/
│   ├── outputs/                           # neural_tts.mp3, lab4_audio_results.csv
│   └── README.md
└── Lab5_2351260690_PhamDucToan/
    ├── Lab5_PhamDucToan.ipynb
    ├── lab5_data/                         # clean/spk01..03, noise/fan.wav, separation/, sentences_vi.txt
    ├── results/{audio,figures}/*.csv
    └── README.md
```

> Thư mục `Lab2_.../` đang chứa thêm bản sao `audio/`, `figures/`, `report_lab1.pdf`, notebook Lab 1 và một thư mục `Lab1_.../` rỗng do sao chép từ Lab 1. Các file này không dùng trong Lab 2.

---

## 3. Cài đặt môi trường

Phát triển trên Windows, Python 3.13 (Lab 4 yêu cầu tối thiểu Python 3.10).

```bash
python -m venv .venv
# Windows:  .\.venv\Scripts\Activate.ps1      |  Linux/macOS:  source .venv/bin/activate

pip install --upgrade pip
pip install jupyter ipykernel ipywidgets \
            numpy scipy pandas matplotlib seaborn scikit-learn \
            librosa soundfile pydub av \
            hmmlearn gTTS edge-tts
```

| Thư viện | Dùng ở |
|---|---|
| `numpy`, `scipy`, `matplotlib`, `pandas` | tất cả các Lab |
| `librosa`, `soundfile` | Lab 1–5 |
| `av` (PyAV), `pydub` | Lab 1 (giải mã `.m4a`), Lab 4 (đọc metadata MP3) |
| `seaborn`, `scikit-learn`, `gTTS` | Lab 2 (vẽ confusion matrix, sinh dữ liệu) |
| `hmmlearn`, `scikit-learn` | Lab 3 |
| `edge-tts`, `ipywidgets` | Lab 4 (cần Internet khi tổng hợp) |
| `scikit-learn` (FastICA), `scipy.optimize` | Lab 5 |

Một số thao tác với MP3/M4A có thể cần cài thêm **FFmpeg** và thêm vào `PATH`.

Chạy mỗi Lab: mở notebook trong thư mục Lab tương ứng và chọn **Run All**. Notebook dùng đường dẫn tương đối nên cần mở Jupyter **tại thư mục của Lab đó**.

---

## 4. Lab 1 – Phân tích và xử lý tín hiệu âm thanh số

**Notebook:** `Lab1_2351260690_PhamDucToan/2351260690_PhamDucToan.ipynb` · **Báo cáo:** `report_lab1.pdf`

### Mục tiêu
Đọc tín hiệu thật, phân tích miền thời gian và tần số, thiết kế bộ lọc FIR, khảo sát lượng tử hóa và so sánh dung lượng khi nén.

### Dữ liệu và thống kê miền thời gian
`audio/audio1.m4a` (giải mã bằng PyAV, chuyển mono nếu cần).

| Đại lượng | Giá trị |
|---|---|
| Tần số lấy mẫu | 48 000 Hz |
| Thời lượng / số mẫu | 16.747 s / 803 840 |
| Peak amplitude | 0.1296 |
| RMS | 0.0199 (−34.04 dBFS) |
| Năng lượng tổng | 317.33 |

### Phương pháp
- **FFT:** đoạn 0.5 s (2.0 s → 2.5 s), cửa sổ Hamming, `NFFT = 32768`, độ phân giải Δf = 1.465 Hz.
- **STFT / Spectrogram:** cửa sổ Hamming 25 ms, bước 5 ms, `nfft = 2048`.
- **Lọc FIR thông thấp:** `fc = 2000 Hz`, 201 taps, cửa sổ Hamming (`signal.firwin`). Độ trễ nhóm 100 mẫu ≈ 2.08 ms. Xuất `audio/filtered_lpf2k.wav`.
- **Lượng tử hóa B-bit:** `xq = round(clip(x,−1,1)·(2^(B−1)−1)) / (2^(B−1)−1)`; SNR = 10·log10(Σx² / Σe²). Xuất `audio/quantized_8bit.wav`.
- **Nén:** so sánh PCM 16-bit mono lý thuyết với file `.m4a` thực tế.

### Kết quả

| Số bit B | 4 | 6 | 8 | 12 | 16 |
|---|---|---|---|---|---|
| SNR đo được (dB) | 0.34 | 9.82 | 21.01 | 43.19 | 67.05 |

| Dung lượng | Giá trị |
|---|---|
| PCM 16-bit lý thuyết | 1.533 MB |
| File m4a thực tế | 0.406 MB |
| Tỉ lệ nén / tiết kiệm | 3.78 : 1 / 73.52% |

**Nhận xét:** mỗi bit thêm vào tăng SNR khoảng 6 dB (đúng quy luật ~6.02 dB/bit). SNR thực đo thấp hơn công thức lý thuyết 6.02·B + 1.76 vì tín hiệu thu khá nhỏ (đỉnh chỉ 0.13, RMS −34 dBFS) nên không dùng hết dải lượng tử hóa; ở 4 bit tín hiệu gần như chỉ rơi vào vài mức nên SNR ≈ 0.

**Hình** (`figures/`): `waveform`, `fft_spectrum`, `spectrogram`, `filter_response`, `snr_quantization`, `file_size_comparison`, `pcm_vs_mp3_bitrate`.

---

## 5. Lab 2 – Nhận dạng 5 từ bằng MFCC + DTW

**Notebook:** `Lab2_2351260690_PhamDucToan/Lab2_2351260690.ipynb` · **Báo cáo:** `Bao_cao_Lab2_final.pdf`

### Mục tiêu
Xây dựng bộ nhận dạng từ rời rạc (không, một, hai, ba, bốn) theo kiểu template matching.

### Dữ liệu
5 nhãn × 5 file, sinh bằng **gTTS**, chuyển về WAV 16 kHz mono. File 01–03 làm mẫu tham chiếu, file 04–05 làm kiểm thử (10 mẫu test).

### Pipeline

| Bước | Tham số |
|---|---|
| Tiền nhấn | α = 0.97 |
| Khung / bước | 25 ms (400 mẫu) / 10 ms (160 mẫu), cửa sổ Hamming |
| MFCC | 13 hệ số, `N_FFT = 512`, 24 bộ lọc Mel |
| Chuẩn hóa | CMN (trừ trung bình theo từng hệ số) |
| Endpoint detection | `top_db = 25`, lề 50 ms |
| So khớp | DTW, khoảng cách Euclid chuẩn hóa theo độ dài đường đi; phân loại 1-NN |

### Kết quả
**Accuracy: 100% (10/10).** Điểm DTW của top-1 bằng 0.0000 ở 8/10 file; chỉ `ba_05` (2.3947) và `bon_05` (1.1911) khác 0. Chi tiết trong `results.csv`.

**Nhận xét:** gTTS đọc cùng một từ gần như cho ra cùng một tín hiệu nên mẫu test trùng template. Kết quả 100% chủ yếu chứng minh pipeline chạy đúng, **chưa** đo được khả năng tổng quát hóa. Các thí nghiệm mở rộng (không trim, thêm Delta) chưa có trong notebook này.

**Hình:** `hinh1_endpoint_detection.png`, `hinh2_spectrogram_mfcc.png`, `hinh3_dtw_warping_path.png`, `hinh4_confusion_matrix.png`.

---

## 6. Lab 3 – Nhận dạng từ lệnh bằng Gaussian HMM

**Notebook:** `Lab3_2351260690_PhamDucToan/Lab3_2351260690_PhamDucToan_fixed.ipynb` · Chi tiết hơn trong `Lab3_.../README.md`.

### Mục tiêu
Nhận dạng 5 từ lệnh **mở, đóng, lên, xuống, dừng** bằng mỗi từ một Gaussian HMM trái–phải; khảo sát số trạng thái, so sánh với DTW, phân tích ngưỡng từ chối, tạo `lexicon.txt`.

### Dữ liệu
5 lớp; train 6 file/lớp (30 file), test 2 file/lớp (10 file); mono 16 kHz, mỗi file ~1.0–1.6 s.

### Phương pháp
- **Đặc trưng 39 chiều:** cắt lặng (`top_db = 30`), tiền nhấn 0.97, 13 MFCC + Delta + Delta-Delta, cửa sổ Hamming 25 ms, bước 10 ms, chuẩn hóa mean/std trong từng phát ngôn.
- **HMM (`hmmlearn.GaussianHMM`):** covariance `diag`, `min_covar = 1e-3`, `n_iter = 80`, seed 2026. Topology trái–phải với `a(i,i) = 0.7`, `a(i,i+1) = 0.3`; `startprob_` và `transmat_` cố định (`params="mc"`). Dự đoán theo log-likelihood lớn nhất.
- **Baseline DTW:** 6 template/lớp, khoảng cách Euclid trên đặc trưng 39-D.

### Kết quả

| Phương pháp | Accuracy (10 file test) |
|---|---|
| **Gaussian HMM (5 trạng thái)** | **100%** |
| DTW | 90% |

| Số trạng thái | Accuracy | Thời gian train (s) | TB vòng lặp |
|---|---|---|---|
| 3 | 100% | 0.29 | 6.8 |
| 5 | 100% | 0.41 | 11.4 |
| 7 | **80%** | 0.42 | 9.6 |

Với 7 trạng thái, cả hai file của từ **mở** bị nhận nhầm thành **dừng** (nghi ngờ overfit do ~450–500 khung/từ).

| Ngưỡng từ chối (gap/khung) | File chấp nhận | Coverage | Accuracy phần chấp nhận |
|---|---|---|---|
| 0.0 | 10 | 100% | 100% |
| 9.39 | 7 | 70% | 100% |
| 17.18 | 5 | 50% | 100% |
| 24.42 | 3 | 30% | 100% |

**Lưu ý:** HMM hơn DTW đúng 1 file trên 10 nên chưa đủ kết luận có ý nghĩa thống kê. `lexicon.txt` hiện chỉ là **placeholder** (`PH_A`, `PH_B`, …) do chưa có bảng phone inventory.

---

## 7. Lab 4 – Tổng hợp tiếng nói (TTS)

**Notebook:** `Lab4_2351260690_PhamDucToan/Lab04_2351260690_PhamDucToan.ipynb`

### Mục tiêu
Thực hành chuỗi các thành phần của một hệ TTS: chuẩn hóa văn bản → ghép nối đơn vị → prosody → HMM trajectory → Neural TTS.

### Nội dung notebook

| Phần | Nội dung | Trạng thái khi chạy |
|---|---|---|
| A | Chuẩn hóa văn bản (`normalize_text`, tùy chọn đọc từng chữ số) | Chạy, **có lỗi** (xem mục 10) |
| B–C | Ghép nối baseline + cross-fade + join cost (RMS và mẫu biên, cửa sổ 25 ms, cross-fade 15 ms) | **Bỏ qua**: `inventory/` chưa có WAV |
| 4–5 | Waveform/spectrogram, F0 bằng `librosa.yin` (65–400 Hz) | Chỉ chạy khi có file WAV đầu ra |
| E | Quan sát trajectory F0 trơn theo khung | Chỉ là **mô phỏng minh họa**, không phải HMM đã huấn luyện |
| F | **Neural TTS** bằng Edge TTS, giao diện `ipywidgets` | Chạy, cần Internet |
| 8 | Tổng hợp metadata và lưu `outputs/lab4_audio_results.csv` | Chạy |

### Neural TTS (phần F)
- Ngôn ngữ: Tiếng Việt / English (US).
- Giọng tiếng Việt: `vi-VN-HoaiMyNeural` (nữ), `vi-VN-NamMinhNeural` (nam).
- Tốc độ đọc: thanh trượt 50–200 (100 = bình thường).
- Quy trình: nhập văn bản → chọn ngôn ngữ → chọn giọng → chọn tốc độ → bấm **Tổng hợp tiếng nói** → nghe thử.

### Kết quả (`outputs/lab4_audio_results.csv`)

| Phương pháp | File | Sample rate | Thời lượng | Kênh | Dung lượng |
|---|---|---|---|---|---|
| Neural TTS | `outputs/neural_tts.mp3` | 24 000 Hz | 29.4 s | 1 | 172.27 KB |

### Kết luận của bài
- Ghép nối phụ thuộc vào inventory WAV; join cost và cross-fade giúp giảm gián đoạn tại biên nối.
- Prosody quan sát qua F0 và duration; thay đổi pitch/duration cần tránh làm méo đường bao phổ.
- HMM synthesis sinh trajectory tham số; phần trong notebook chỉ để trực quan hóa.
- Neural TTS cho tiếng nói tự nhiên hơn nhờ mô hình pretrained, ở đây thực hiện inference chứ không huấn luyện.

---

## 8. Lab 5 – Tăng cường tiếng nói, nhận dạng người nói, tách nguồn ICA

**Notebook:** `Lab5_2351260690_PhamDucToan/Lab5_PhamDucToan.ipynb`

### Mục tiêu
1. Tạo nhiễu theo SNR mục tiêu 0 / 5 / 10 dB.
2. Tăng cường bằng **Spectral Subtraction (SS)** và **Wiener**, khảo sát `beta`, `floor`.
3. **Nhận dạng** và **xác minh** người nói (FAR/FRR) trên 3 người nói.
4. Đánh giá nhận dạng người nói trên tín hiệu nhiễu và đã tăng cường.
5. **Tách nguồn mù** bằng FastICA từ hai hỗn hợp.

### Dữ liệu (`lab5_data/`)
- `clean/spk01..spk03/`: mỗi người 4 file `enroll`, 2 `dev`, 2 `test` (8 câu tiếng Việt, xem `sentences_vi.txt`).
- `noise/fan.wav`: nhiễu quạt mô phỏng 8 s.
- `separation/source_A.wav`, `source_B.wav`: hai nguồn cho ICA.
- Giọng tổng hợp bằng **Piper VITS tiếng Việt** (spk01: `vais1000-medium`, spk02: `25hours_single-low`, spk03: `vivos-x_low` speaker 45), mono 16 kHz PCM 16-bit. Giấy phép: VAIS-1000 (CC BY 4.0), VIVOS (CC BY-NC-SA 4.0).

### Tham số
`SR = 16000`, `N_FFT = 512`, cửa sổ 400 mẫu (25 ms), bước 160 mẫu (10 ms), `N_MFCC = 20`, `SNR_LEVELS = [0, 5, 10]`, `SS_BETAS = [1.0, 1.5, 2.0]`, `SS_FLOORS = [0.0, 0.01, 0.05]`, `RANDOM_STATE = 0`.

### Phương pháp
- **Tạo nhiễu:** `y = s + α·v`, α chọn để SNR đo được trùng SNR mục tiêu.
- **SS:** `|Ŝ|² = max(|Y|² − β·Pn, floor·Pn)`, giữ pha của tín hiệu nhiễu. **Wiener:** `H = Ps/(Ps + Pn)` với `Ps = max(Py − Pn, 0)`. Phổ nhiễu `Pn` ước lượng từ đoạn nhiễu.
- **Speaker embedding:** trung bình và độ lệch chuẩn của MFCC (tùy chọn Delta, CMN), chuẩn hóa L2. Mô hình người nói = trung bình embedding của các file `enroll`; chấm điểm bằng **cosine**.
- **Verification:** chọn ngưỡng trên DEV sao cho |FAR − FRR| nhỏ nhất, rồi khóa ngưỡng và đánh giá trên TEST.
- **ICA:** `FastICA(n_components=2, whiten="unit-variance")`, ghép cặp nguồn bằng thuật toán Hungarian (`linear_sum_assignment`) và đảo dấu theo tương quan.

### Kết quả

**Tạo nhiễu**

| SNR mục tiêu (dB) | α | SNR đo được (dB) |
|---|---|---|
| 0 | 1.895 | 0.000 |
| 5 | 1.066 | 5.000 |
| 10 | 0.599 | 10.000 |

**Tăng cường (đầu vào SNR = 5 dB)**

| Tín hiệu | SNR ra (dB) | ΔSNR (dB) |
|---|---|---|
| Noisy | 5.00 | 0.00 |
| Spectral Subtraction (β = 1.5, floor = 0.02) | 9.76 | +4.76 |
| Wiener | 9.98 | +4.98 |

| `beta` (floor = 0.02) | 1.0 | 1.5 | 2.0 |
|---|---|---|---|
| ΔSNR (dB) | +3.28 | +4.76 | +5.92 |

| `floor` (beta = 1.5) | 0.00 | 0.01 | 0.05 |
|---|---|---|---|
| ΔSNR (dB) | +5.04 | +4.86 | +4.51 |

`beta` lớn trừ nhiễu mạnh hơn nên SNR tăng, nhưng SNR cao chưa chắc nghe tốt hơn vì trừ quá tay gây méo. `floor` nhỏ cho SNR cao hơn chút, song floor quá thấp thường gây "musical noise". Wiener nhỉnh hơn SS 0.22 dB, chênh lệch nhỏ.

**Nhận dạng người nói:** accuracy **1.00 (6/6 file test)**. Bốn cấu hình đặc trưng (MFCC / MFCC+Delta, có/không CMN) đều đạt 1.00, nên bộ dữ liệu này không phân biệt được hiệu quả của Delta hay CMN. Điểm cosine của các người nói rất sát nhau (≈ 0.97–0.9996) nhưng người nói đúng luôn cao nhất.

**Xác minh người nói:** ngưỡng chọn trên DEV = **0.995**; DEV FAR = FRR = 0; **TEST FAR = 0.00, FRR = 0.00** (6 genuine, 12 impostor).

**Tích hợp (câu test của spk01)**

| Tín hiệu | Dự đoán | Đúng? | Margin top1–top2 |
|---|---|---|---|
| clean | spk01 | ✔ | 0.0105 |
| noisy 5 dB | spk02 | ✘ | 0.0023 |
| enhanced (SS) | spk02 | ✘ | 0.0027 |
| enhanced (Wiener) | spk01 | ✔ | 0.0008 |

Nhiễu 5 dB làm đoán sai; Wiener khôi phục được kết quả đúng còn SS thì không. Tuy vậy đây chỉ là **một câu** và margin của Wiener rất nhỏ (0.0008), nên chưa thể kết luận Wiener tốt hơn SS cho nhận dạng người nói.

**Tách nguồn ICA**

| Điều kiện | Mean \|corr\| sau ghép cặp |
|---|---|
| Ma trận trộn A = [[1, 0.6], [0.4, 1]], det = 0.76 | 0.99999 |
| Ma trận A2 = [[1, 0.9], [0.8, 1]], det = 0.28 (gần suy biến hơn) | 0.99999 |
| Hỗn hợp sạch | 0.99999 |
| Hỗn hợp thêm nhiễu Gauss (độ lệch chuẩn 0.03) | 0.99900 |

ICA khôi phục gần hoàn hảo vì đây là mô hình trộn tức thời, không có vang, ở điều kiện lý tưởng. ICA còn bất định về **thứ tự** và **dấu/biên độ** nên phải ghép cặp trước khi tính tương quan.

**Hình** (`results/figures/`): 01 waveform, 02 spectrogram nhiễu, 03 spectrogram sau tăng cường, 04 thí nghiệm beta/floor, 05 confusion matrix, 06 FAR/FRR trên DEV, 07 hai hỗn hợp, 08 ma trận tương quan ICA, 09 nguồn gốc và nguồn ước lượng.

---

## 9. Bảng kết quả tổng hợp

| Lab | Chỉ số chính | Giá trị |
|---|---|---|
| 1 | SNR lượng tử hóa 8-bit / 16-bit | 21.01 dB / 67.05 dB |
| 1 | Tỉ lệ nén m4a so với PCM 16-bit | 3.78 : 1 |
| 2 | Accuracy MFCC + DTW (10 mẫu) | 100% |
| 3 | Accuracy HMM 5 trạng thái / DTW | 100% / 90% |
| 3 | HMM 3 / 5 / 7 trạng thái | 100% / 100% / 80% |
| 4 | Neural TTS đầu ra | 24 kHz, mono, 29.4 s, 172.27 KB |
| 5 | ΔSNR SS / Wiener (đầu vào 5 dB) | +4.76 dB / +4.98 dB |
| 5 | Speaker-ID accuracy | 100% (6/6) |
| 5 | Verification TEST FAR / FRR | 0 / 0 (ngưỡng 0.995) |
| 5 | ICA mean \|corr\| (sạch / có nhiễu) | 0.99999 / 0.99900 |

---
