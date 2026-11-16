LAB 5 - BO DU LIEU TIENG VIET (TTS neural, phien ban de nghe)
=============================================================

Cau truc: giu nguyen nhu ban cu (ten file, thu muc, cau noi khong doi)
clean/spk01..spk03/  enroll (4) | dev (2) | test (2)
noise/fan.wav         (giu nguyen ban cu)
separation/source_A.wav, source_B.wav
sentences_vi.txt

Dinh dang: mono, 16 kHz, PCM 16-bit WAV.

Giong doc (Piper VITS tieng Viet, thay cho eSpeak):
- spk01 : vi_VN-vais1000-medium   (VAIS-1000, CC BY 4.0)
- spk02 : vi_VN-25hours_single-low
- spk03 : vi_VN-vivos-x_low, speaker id 45 (VIVOS, CC BY-NC-SA 4.0)
- source_A = giong spk01, source_B = giong spk02

Xu ly sau tong hop: resample 16 kHz, loc thong cao 70 Hz, cat khoang lang
dau/cuoi (chua 0.15 s), chuan hoa RMS theo file goc de muc tin hieu/SNR
tuong duong ban cu.

LUU Y:
- Van la giong tong hop, khong phai 3 nguoi that. Ket qua speaker
  recognition chi la demo ky thuat.
- Do ket qua trong thu muc results/ cu duoc tinh tren du lieu cu, can chay
  lai notebook de co ket qua moi.
