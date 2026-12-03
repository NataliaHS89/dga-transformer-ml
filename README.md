# Klasifikasi Gangguan Trafo: ML + Fitur First-Principle

Tugas pengganti UAS, S2 Teknik FTUI (MKP), 16 Desember 2026.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NataliaHS89/dga-transformer-ml/blob/main/01_dga_hybrid.ipynb)

## Tujuan
Menguji apakah fitur berbasis fisika (model termal, penuaan isolasi) dan sensor akustik meningkatkan deteksi gangguan trafo.

## Data
Transformer Fault Dataset (Kaggle, programmer3), lisensi CC0. 9.076 sampel, 48 fitur, 6 kelas seimbang.

## Metode
Lima skenario fitur (S1-S5), tiga model (LogReg, RF, XGB), 5-fold stratified CV, uji berpasangan, SHAP.

## Hasil utama
- Fitur fisika tidak meningkatkan F1 secara nyata (S2 vs S3, S4 vs S5).
- Sensor akustik dan sinyal menaikkan F1-macro dari sekitar 0,72 ke sekitar 0,96.
- Fitur edge/jaringan tidak informatif (kontrol negatif).

![Confusion matrix S4](https://raw.githubusercontent.com/NataliaHS89/dga-transformer-ml/main/cm_S4.png)
![SHAP S4](https://raw.githubusercontent.com/NataliaHS89/dga-transformer-ml/main/shap_S4.png)

## Keterbatasan
Data publik kemungkinan sintetis; belum divalidasi dengan data lapangan PLN.

## Cara menjalankan
Klik tombol Colab di atas, lalu Runtime > Run all. Dependensi ada di requirements.txt.
