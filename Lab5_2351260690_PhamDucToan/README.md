# Lab 5 – Tăng cường tiếng nói, nhận dạng người nói và tách nguồn (ICA)

**Sinh viên:** Phạm Đức Toàn – **MSSV:** 2351260690

> 

---

## 1. Mục tiêu

1. Tạo tín hiệu nhiễu ở các mức SNR 0 / 5 / 10 dB từ tiếng nói sạch và tiếng quạt.
2. Tăng cường tiếng nói bằng **Spectral Subtraction (SS)** và **Wiener**, khảo sát tham số `beta` và `floor`.
3. **Nhận dạng người nói** (speaker identification) và **xác minh người nói** (verification: FAR/FRR) trên 3 người nói.
4. Đánh giá việc tích hợp: nhận dạng người nói trên tín hiệu nhiễu và tín hiệu đã tăng cường.
5. **Tách nguồn mù bằng ICA** từ hai hỗn hợp hai micro.

## 2. Dữ liệu

| Thành phần | Mô tả |
|---|---|
| `clean/spk01..spk03/` | Mỗi người: 4 file `enroll`, 2 file `dev`, 2 file `test` (8 câu tiếng Việt) |
| `noise/fan.wav` | Nhiễu quạt mô phỏng, 8 giây |
| `separation/source_A.wav`, `source_B.wav` | Hai nguồn tiếng nói dùng cho ICA |
| `sentences_vi.txt` | Nội dung các câu |

Định dạng: mono, 16 kHz, PCM 16-bit. Giọng nói là **giọng tổng hợp (TTS)**, không phải ghi âm người thật,
nên kết quả nhận dạng người nói chỉ có giá trị minh họa kỹ thuật.

## 3. Cấu trúc thư mục

```
Lab5_2351260690_PhamDucToan/
├── lab5_data/                  # dữ liệu đầu vào
├── Lab5_PhamDucToan.ipynb      # notebook chính
├── README.md
└── results/
    ├── audio/                  # noisy_*dB, enhanced_ss/wiener, mix_mic1/2, separated_1/2
    ├── figures/                # 01 … 09 (liệt kê ở mục 6)
    └── *.csv                   # các bảng kết quả
```

## 4. Cách chạy

1. Giải nén, đảm bảo thư mục dữ liệu tên là `lab5_data` và nằm cạnh notebook.
2. Cài thư viện: `[điền danh sách thư viện, ví dụ numpy, scipy, matplotlib, pandas, …]`.
3. Mở `Lab5_PhamDucToan.ipynb` và chạy **Run All**. Kết quả được ghi vào `results/`.

Tham số xử lý (độ dài khung, bước nhảy, số MFCC, …): `[điền từ notebook]`.

---

## 5. Kết quả và nhận xét

### 5.1 Tạo nhiễu theo SNR mục tiêu

Hệ số nhiễu `alpha` được tính để SNR đo được trùng SNR mục tiêu.

| SNR mục tiêu (dB) | alpha | SNR đo được (dB) | Sai lệch (dB) |
|---|---|---|---|
| 0 | 1.933 | 0.000 | ~1e-9 |
| 5 | 1.087 | 5.000 | ~1e-9 |
| 10 | 0.611 | 10.000 | ~1e-9 |

**Nhận xét:** sai lệch cỡ 1e-9 dB, tức cách tạo nhiễu chính xác. SNR càng thấp thì cần `alpha` càng lớn.

### 5.2 Tăng cường tiếng nói (đầu vào SNR = 5 dB)

| Tín hiệu | SNR ra (dB) | ΔSNR so với noisy (dB) |
|---|---|---|
| Noisy 5 dB | 5.00 | 0.00 |
| Spectral Subtraction | 8.66 | +3.66 |
| Wiener | 8.86 | +3.86 |

**Nhận xét:** cả hai phương pháp đều cải thiện SNR khoảng 3.7–3.9 dB; Wiener nhỉnh hơn SS khoảng 0.2 dB.
Chênh lệch này nhỏ, nên chưa đủ để kết luận Wiener vượt trội nếu chỉ dựa trên một câu và một loại nhiễu.

**Ảnh hưởng của `beta`** (SS, floor = 0.02):

| beta | SNR ra (dB) | ΔSNR (dB) |
|---|---|---|
| 1.0 | 7.67 | +2.67 |
| 1.5 | 8.66 | +3.66 |
| 2.0 | 9.32 | +4.32 |

**Ảnh hưởng của `floor`** (SS, beta = 1.5):

| floor | SNR ra (dB) | ΔSNR (dB) |
|---|---|---|
| 0.00 | 8.78 | +3.78 |
| 0.01 | 8.71 | +3.71 |
| 0.05 | 8.53 | +3.53 |

**Nhận xét:**
- `beta` lớn hơn trừ nhiễu mạnh hơn nên SNR tăng (2.67 → 4.32 dB). Tuy nhiên SNR cao hơn chưa chắc nghe tốt hơn:
  trừ quá mạnh có thể làm méo tiếng nói. `[điền nhận xét cảm nhận khi nghe, nếu có]`
- `floor` nhỏ cho SNR cao hơn một chút, nhưng floor quá thấp thường gây nhiễu "musical noise".
  Mức chênh giữa các giá trị floor chỉ khoảng 0.25 dB, tức ảnh hưởng nhỏ hơn `beta`.

### 5.3 Nhận dạng người nói (speaker identification)

**Độ chính xác trên tập test: 0.50 (3/6 file).**

| Người nói thật | File | Dự đoán |
|---|---|---|
| spk01 | utt_07 | spk01 ✔ |
| spk01 | utt_08 | spk03 ✘ |
| spk02 | utt_07 | spk03 ✘ |
| spk02 | utt_08 | spk03 ✘ |
| spk03 | utt_07 | spk03 ✔ |
| spk03 | utt_08 | spk03 ✔ |

**Khảo sát đặc trưng:**

| Đặc trưng | Accuracy |
|---|---|
| MFCC, không CMN | 0.50 |
| MFCC + Delta, không CMN | 0.50 |
| MFCC, có CMN | 0.67 |
| MFCC + Delta, có CMN | 0.67 |

**Nhận xét:**
- Chuẩn hóa trung bình cepstral (CMN) cải thiện accuracy từ 0.50 lên 0.67; thêm Delta không tạo khác biệt.
- Điểm số của cả 3 người nói đều rất sát nhau (≈ 0.997–0.999), nên hệ thống gần như không phân biệt được.
  Điều này cho thấy mô hình/đặc trưng hiện tại chưa tách được các giọng, và spk03 bị dự đoán thiên lệch (5/6 lần dự đoán là spk03).
- Với chỉ 6 mẫu test, mỗi file sai làm accuracy đổi 16.7%, nên kết quả rất không ổn định.
- `[điền: kết quả 0.50 ở mục này dùng cấu hình nào – có CMN hay không]`

### 5.4 Xác minh người nói (verification)

| Chỉ số | Giá trị |
|---|---|
| Ngưỡng chọn trên DEV | −1.0 |
| FAR (TEST) | 1.00 |
| FRR (TEST) | 0.00 |

**Nhận xét:** điểm của cặp đúng (trung bình 0.9986) và cặp sai (trung bình 0.9983) gần như trùng nhau.
Trên DEV không tồn tại ngưỡng nào làm cả FAR và FRR nhỏ hơn 1, nên ngưỡng được chọn rơi vào biên (−1.0)
và hệ thống **chấp nhận tất cả** (FAR = 100%). Đây là kết quả suy biến, không nên diễn giải là hệ thống hoạt động tốt.
Nguyên nhân khả dĩ: vector đặc trưng/mô hình người nói chưa đủ phân biệt và dữ liệu giọng tổng hợp quá ít.

### 5.5 Tích hợp: nhận dạng người nói sau tăng cường

(Câu test của spk01; đáp án đúng là spk01.)

| Tín hiệu | Dự đoán | Đúng? | Margin top1–top2 |
|---|---|---|---|
| clean | spk01 | ✔ | 0.00012 |
| noisy 5 dB | spk02 | ✘ | 0.00046 |
| enhanced (SS) | spk02 | ✘ | 0.00047 |
| enhanced (Wiener) | spk02 | ✘ | 0.00031 |

**Nhận xét:** nhiễu làm hệ thống đoán sai, và tăng cường bằng SS/Wiener không khôi phục được kết quả đúng.
Biên giữa hạng 1 và hạng 2 đều cực nhỏ (< 0.0005) nên kết quả đúng của tín hiệu sạch cũng mong manh.
Cần lưu ý đây chỉ là một câu, không đủ để kết luận về tác dụng của tăng cường đối với nhận dạng người nói.

### 5.6 Tách nguồn bằng ICA

| Ma trận trộn | det(A) | Mean \|corr\| sau ghép cặp |
|---|---|---|
| A | 0.76 | 0.99998 |
| A2 (gần suy biến hơn) | 0.28 | 0.99997 |

| Điều kiện | Mean \|corr\| |
|---|---|
| Hỗn hợp sạch | 0.99998 |
| Hỗn hợp có nhiễu | 0.99900 |

**Nhận xét:**
- ICA khôi phục hai nguồn gần như hoàn hảo (tương quan ≈ 1) vì mô hình trộn tức thời, không nhiễu là điều kiện lý tưởng cho ICA.
- Ma trận trộn gần suy biến hơn (det 0.76 → 0.28) hầu như không làm giảm chất lượng trong thí nghiệm này.
- Thêm nhiễu làm tương quan giảm nhẹ (0.99998 → 0.99900), tức ICA khá bền với nhiễu ở mức đã thử. `[điền mức SNR nhiễu đã dùng]`
- ICA có hai bất định cố hữu là **thứ tự** và **biên độ/dấu** của nguồn, nên phải ghép cặp trước khi tính tương quan.

---

## 6. Danh sách hình (`results/figures/`)

| File | Nội dung |
|---|---|
| `01_waveforms_clean_noisy.png` | Dạng sóng tín hiệu sạch và nhiễu |
| `02_spectrogram_clean_noisy.png` | Phổ tín hiệu sạch và nhiễu |
| `03_spectrogram_enhancement.png` | Phổ sau SS và Wiener |
| `04_beta_floor_experiment.png` | Khảo sát `beta` và `floor` |
| `05_confusion_matrix.png` | Ma trận nhầm lẫn nhận dạng người nói |
| `06_far_frr_dev.png` | Đường FAR/FRR trên DEV |
| `07_ica_mixtures.png` | Hai tín hiệu hỗn hợp |
| `08_ica_correlation_matrix.png` | Ma trận tương quan nguồn – ước lượng |
| `09_ica_sources_estimates.png` | Nguồn gốc và nguồn ước lượng |

## 7. Hạn chế

- Giọng nói và tiếng quạt đều là **tổng hợp**; số người nói (3) và số file test (6) rất ít, nên kết quả nhận dạng/xác minh không mang ý nghĩa thống kê.
- Hệ thống nhận dạng/xác minh hiện chưa phân biệt được người nói (điểm gần như bằng nhau), nên các kết luận ở 5.3–5.5 chỉ mang tính minh họa.
- SNR chỉ đo trên một câu và một loại nhiễu; chưa có đánh giá chủ quan (nghe) hoặc chỉ số như PESQ/STOI.
- Để đánh giá nghiêm túc: dùng ghi âm từ người thật, mỗi người đọc cùng bộ câu trong nhiều buổi khác nhau.