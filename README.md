# Tugas Besar Kecerdasan Buatan — Forecasting XAU/USD Timeframe 5 Menit (Regresi Linear & KNN)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sultaniqalbi/tubes_ai_xauusd_2026/blob/main/Tubes_AI_XAUUSD_KNN_Regresi.ipynb)

**Topik:** A. Pembelajaran Mesin untuk Pengenalan Pola  
**Semester Ganjil 2026/2027 · Telkom University**

### Kelompok ARAKANDAR
- **Fadhol Fauzi Bawazir**
- **Muhamad Sultani Qalbi Nursalmi**
- **Joseph Riyanto Gonzalis**

---

## Deskripsi Masalah & Metode
Sistem ini membangun dan memvalidasi model *forecasting* multi-step pada harga emas (**XAU/USD**) dengan fokus penuh pada **Timeframe 5 Menit (`5m`) sepanjang Tahun 2025 (`64.425` sampel)** menggunakan algoritma kelas sesuai ketentuan Tugas Besar:
1. **Regresi Linear (`LinearRegression`) & `Ridge`**: memprediksi *log-return* per step `5m` untuk merekonstruksi estimasi harga ($\hat{C}_{t+h}$). Dilengkapi *IQR Winsorizing/Capping* pada Data Latih serta seleksi 14 fitur rendah multikolinearitas agar prediksi **stabil dan tidak melonjak berlebihan (*not over-extrapolating*)**.
2. **K-Nearest Neighbors (`KNeighborsClassifier`)**: mengklasifikasikan arah pergerakan harga (**`NAIK`** vs **`TURUN`**) dengan `StandardScaler`, dibandingkan terhadap **Gaussian Naive Bayes (`GaussianNB`)** serta *Baseline Mayoritas*.
3. **Uji Prediksi Berurutan `5m` pada 20% Data Uji (Verifikasi Independen ke Dataset):** Dataset dibagi **80% Data Latih** dan **20% Data Uji** secara kronologis (+ *purge gap*). Pada Bagian 9 notebook, user dapat memilih jam berapa pun pada 20% Data Uji (misal jam `08:00` untuk `5` *forecasting* → menghasilkan output `08:05, 08:10, 08:15, 08:20, 08:25`) berisi **murni hasil prediksi harga, persentase, dan keterangan `NAIK`/`TURUN`** yang dapat langsung dicek ke baris asli di [`dataset/XAU_5m_2025.csv`](dataset/XAU_5m_2025.csv).

---

## Struktur Repository
```text
├── Tubes_AI_XAUUSD_KNN_Regresi.ipynb        # Notebook Google Colab (Timeframe 5m Tahun 2025)
├── dataset/
│   ├── README_dataset.md                    # Dokumentasi dataset & kolom
│   └── XAU_5m_2025.csv                      # Dataset XAU/USD 5 Menit Tahun 2025 (64.425 baris)
├── daftar_pustaka/
│   ├── DAFTAR_PUSTAKA.md                    # Daftar pustaka (IEEE & APA) + matriks acuan Bab 2
│   ├── referensi.bib                        # File sitasi BibTeX (Mendeley / Zotero / LaTeX)
│   ├── Martin_2025_RIGGS_Regresi_Linear_KNN_Emas.pdf
│   └── Utomo_2019_InformasiInteraktif_KNN_Regresi_Linear_Emas.pdf
├── .gitignore
└── README.md
```

---

## Hasil Evaluasi Aktual pada 20% Data Uji (`12.875` Candle `5m`, Okt–Des 2025)

Sumber: [`Tubes_AI_XAUUSD_KNN_Regresi.ipynb`](Tubes_AI_XAUUSD_KNN_Regresi.ipynb)

| Step (`5m`) | LR MAE (USD) | Ridge MAE (USD) | Ridge RMSE (USD) | Ridge MAPE (%) | Naif MAPE (%) | Ridge $R^2$ Harga | Best $k$ (KNN) | KNN Acc | KNN F1 | NB Acc |
|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| `t+1 (+5m)` | 2,27 | 2,27 | 3,25 | 0,0545% | 0,0545% | 0,99954 | 65 (`uniform`) | 50,45% | 0,5343 | 51,76% |
| `t+2 (+10m)` | 3,24 | 3,24 | 4,62 | 0,0777% | 0,0776% | 0,99907 | 15 (`uniform`) | 49,84% | 0,5215 | 52,10% |
| `t+3 (+15m)` | 3,94 | 3,94 | 5,61 | 0,0946% | 0,0945% | 0,99862 | 101 (`distance`) | 50,14% | 0,5567 | 51,15% |
| `t+4 (+20m)` | 4,55 | 4,55 | 6,48 | 0,1092% | 0,1091% | 0,99817 | 65 (`uniform`) | 50,80% | 0,5628 | 51,52% |
| `t+5 (+25m)` | 5,07 | 5,07 | 7,22 | 0,1217% | 0,1215% | 0,99773 | 141 (`distance`) | 50,42% | 0,5785 | 51,44% |

---

## Cara Menjalankan & Menguji di Google Colab
1. Klik tombol **Open in Colab** di bagian atas README ini.
2. Jalankan seluruh sel (**Runtime → Run all**).
3. Pada **Bagian 9 (`Uji Forecasting Berurutan Timeframe 5m`)**, masukkan `waktu_mulai` (misal `"2025-11-12 08:00"`) dan `jumlah_forecasting` (misal `5`) untuk mendapatkan 5 baris prediksi `5m` ke depan (`08:05` s/d `08:25`), lalu cocokkan langsung dengan baris jam tersebut di `dataset/XAU_5m_2025.csv`.

---

## Daftar Pustaka (100% Terverifikasi & Digunakan)
Detail format IEEE, APA, BibTeX, matriks acuan Bab 2, serta PDF jurnal *Open Access* tersedia di [`daftar_pustaka/DAFTAR_PUSTAKA.md`](daftar_pustaka/DAFTAR_PUSTAKA.md).

1. **Martin, R., Faisal, F., Aditya, I., Wahidin, A., Rahmatullah, B., & Kurniawati, I. (2025).** *Analisis Prediksi Harga Emas Menggunakan Regresi Linear dan K-Nearest Neighbors*. RIGGS: Journal of Artificial Intelligence and Digital Business, 4(4), 2359–2366. https://doi.org/10.31004/riggs.v4i4.3606
2. **Mayasari, R., Heryana, N., & Nugraha, N. (2026).** *Technical Indicator-Driven Gold Price Forecasting: A Comparative Machine Learning Analysis*. 2026 11th International Conference on Informatics and Computing (ICIC), IEEE. https://doi.org/10.1109/ICIC71916.2026.11798868
3. **Utomo, P. B., Utami, E., & Raharjo, S. (2019).** *Implementasi Metode K-Nearest Neighbor dan Regresi Linear dalam Prediksi Harga Emas*. Jurnal Informasi Interaktif, 4(3), 155–159. https://e-journal.janabadra.ac.id/index.php/informasiinteraktif/article/view/937/0
4. **Anugrah, N. (2026).** *XAU/USD Gold Price Historical Data (2004-2026)* (Version 11, CC0: Public Domain) [Dataset]. Kaggle. https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024
