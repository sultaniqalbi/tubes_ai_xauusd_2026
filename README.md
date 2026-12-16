# Tugas Besar Kecerdasan Buatan — Prediksi Multi-Horizon XAU/USD (Regresi Linear & KNN)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sultaniqalbi/tubes_ai_xauusd_2026/blob/main/Tubes_AI_XAUUSD_KNN_Regresi.ipynb)

**Topik:** A. Pembelajaran Mesin untuk Pengenalan Pola  
**Semester Ganjil 2026/2027 · Telkom University**

### Kelompok ARAKANDAR
- **Fadhol Fauzi Bawazir**
- **Muhamad Sultani Qalbi Nursalmi**
- **Joseph Riyanto Gonzalis**

---

## Deskripsi Masalah & Metode
Proyek ini memproyeksikan pergerakan harga emas (**XAU/USD**) yang fluktuatif secara **multi-horizon** menggunakan algoritma yang dipelajari di kelas sesuai ketentuan Tugas Besar:
1. **Regresi Linear (`LinearRegression`) & `Ridge`**: memprediksi *log-return* $r_h = \ln(C_{t+h}/C_t)$ lalu merekonstruksi harga $\hat{C}_{t+h} = C_t \cdot \exp(\hat{r}_h)$.
2. **K-Nearest Neighbors (`KNeighborsClassifier`)**: mengklasifikasikan arah pergerakan harga (**Naik / Bullish** vs **Turun / Bearish**), dibandingkan dengan **Gaussian Naive Bayes (`GaussianNB`)** serta baseline statistik (Mayoritas, Selalu Naik, dan Persistence).

### Prinsip Validasi Jujur (*Zero Data Leakage*)
- **Fitur Kausal:** 32 fitur teknikal & struktur *candlestick* yang seluruhnya dihitung hanya dari data $\le t$ dan dinormalisasi terhadap harga agar stasioner lintas dekade (2004–2026).
- **Split Kronologis 80% Data Latih / 20% Data Uji** (selaras dengan studi Martin et al., 2025) dengan **purge gap = $h$ baris** di batas Train–Test agar label masa depan $C_{t+h}$ tidak tumpang tindih.
- **Tuning Anti-Leakage:** `GridSearchCV` (`TimeSeriesSplit(n_splits=5, gap=h)`) di dalam 80% Data Latih untuk memilih `k`, `weights`, `p`, `alpha` Ridge, dan threshold *high-confidence* sebelum dievaluasi apa adanya pada 20% Data Uji.
- **Validasi Lanjutan & Simulasi Interaktif:** *Walk-forward validation* tahunan (*expanding window*), simulasi *backtest* (biaya transaksi 0,02%), eksperimen ablasi (*scaling*, kelompok fitur, kurva $k$, dan jebakan regresi level harga vs *log-return*), serta **Colab Form interaktif** untuk input data OHLCV baru dari user.

---

## Struktur Repository
```text
├── Tubes_AI_XAUUSD_KNN_Regresi.ipynb        # Notebook UTAMA (Timeframe 1D, multi-horizon t+1/3/5/10 hari)
├── daftar_pustaka/
│   ├── DAFTAR_PUSTAKA.md                    # Daftar pustaka (IEEE & APA) + matriks research gap Bab 2
│   ├── referensi.bib                        # File sitasi BibTeX (Mendeley / Zotero / LaTeX)
│   └── *.pdf                                # 3 PDF jurnal Open Access (Martin 2025, Muharrom 2023, Utomo 2019)
├── dataset/
│   ├── README_dataset.md                    # Dokumentasi dataset & kolom
│   ├── XAU_1d_data.csv                      # Daily (utama, 2004–2026)
│   ├── XAU_4h_data.csv                      # 4 Jam (uji coba)
│   └── XAU_{1h,30m,15m,1w,1Month}_data.csv  # Timeframe tambahan (1m & 5m di-gitignore karena >50 MB)
├── uji_coba/
│   ├── UjiCoba_4H_KNN_Regresi.ipynb         # Eksperimen pembanding timeframe 4H (t+1/3/6/12 candle)
│   └── UjiCoba_Ablasi_Fitur_Scaling_K.ipynb # Ablasi scaling, kelompok fitur, kurva k, & level vs return
└── hasil/
    ├── ringkasan_multi_horizon.csv          # Tabel metrik evaluasi utama (1D)
    ├── *.png                                # Grafik EDA, regresi, tuning k, confusion matrix, walk-forward, backtest
    └── uji_coba/                            # Grafik & CSV hasil eksperimen 4H dan ablasi
```

---

## Hasil Evaluasi Aktual pada 20% Data Uji (Split Kronologis 80:20 + Purge Gap)

### 1. Timeframe Utama — Daily (`1D`)
Sumber: [`hasil/ringkasan_multi_horizon.csv`](hasil/ringkasan_multi_horizon.csv)

| Horizon | LR MAE (USD) | LR RMSE (USD) | LR MAPE (%) | Ridge MAPE (%) | Naif MAPE (%) | LR $R^2$ Harga | LR $R^2$ Return | Best $k$ (KNN) | KNN Acc | KNN BalAcc | KNN AUC | NB Acc | HC Thresh | HC Acc (Coverage) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `t+1 hari` | 19,45 | 37,68 | 0,7580% | 0,7573% | 0,7571% | 0,99729 | -0,00232 | 7 (`uniform`, L1) | 53,05% | 52,68% | 0,5282 | 52,76% | 0,55 | 53,05% (100,00%) |
| `t+3 hari` | 35,28 | 63,03 | 1,3516% | 1,3461% | 1,3419% | 0,99241 | -0,01621 | 67 (`distance`, L2) | 53,75% | 51,69% | 0,5108 | 47,65% | 0,60 | **55,09%** (20,26%) |
| `t+5 hari` | 45,56 | 81,27 | 1,7548% | **1,7480%** | 1,7633% | 0,98739 | -0,01913 | 71 (`distance`, L1) | 54,78% | 51,12% | 0,5143 | 47,56% | 0,60 | **57,93%** (25,42%) |
| `t+10 hari` | 65,26 | 109,50 | 2,5398% | 2,5012% | 2,4997% | 0,97711 | -0,06089 | 87 (`distance`, L1) | 56,06% | 52,12% | 0,5140 | 47,23% | 0,55 | **58,22%** (53,71%) |

> **Catatan Jujur:** Nilai $R^2$ harga ($>0,97$) tinggi terutama karena autokorelasi level harga emas; nilai $R^2$ *return* dan perbandingan terhadap *baseline naif* ditampilkan secara transparan agar evaluasi tidak menyesatkan.

### 2. Perbandingan Timeframe Uji Coba — 4 Jam (`4H`)
Sumber: [`hasil/uji_coba/4h_ringkasan_multi_horizon.csv`](hasil/uji_coba/4h_ringkasan_multi_horizon.csv)

| Horizon | LR MAPE (%) | Naif MAPE (%) | Best $k$ (KNN) | KNN Acc | KNN BalAcc | NB Acc | HC Acc (Coverage) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `t+1 candle (4H)` | 0,2708% | 0,2690% | 101 | 50,26% | 50,13% | 50,38% | 54,18% (7,67%) |
| `t+3 candle (12H)` | 0,5067% | 0,5011% | 11 | 50,45% | 50,21% | 50,66% | 51,36% (29,86%) |
| `t+6 candle (1D)` | 0,7410% | 0,7340% | 101 | 52,47% | 51,22% | 51,03% | 54,73% (11,94%) |
| `t+12 candle (2D)` | 1,0720% | 1,0681% | 31 | 53,09% | 51,97% | 50,55% | 55,12% (6,26%) |

Timeframe `1D` konsisten memiliki sinyal arah yang lebih kuat daripada `4H` yang memiliki *noise* intraday lebih tinggi.

---

## Cara Menjalankan di Google Colab
1. Klik tombol **Open in Colab** di bagian atas README ini (atau buka salah satu notebook di folder `uji_coba/`).
2. Jalankan seluruh sel secara berurutan (**Runtime → Run all**).
3. Untuk mencoba prediksi dari data baru Anda sendiri, isi form **`Simulasi Prediksi dari Input Data Baru User (Colab Form)`** pada **Bagian 13** (`Open`, `High`, `Low`, `Close`, `Volume`, `Tanggal`), lalu jalankan sel tersebut.

---

## Referensi Jurnal & Sumber
Detail lengkap format IEEE, APA, BibTeX, matriks *research gap*, serta PDF jurnal *Open Access* tersedia di folder [`daftar_pustaka/`](daftar_pustaka/DAFTAR_PUSTAKA.md).

- **Jurnal Utama Acuan Skema:**
  - Martin, R., Faisal, F., Aditya, I., Wahidin, A., Rahmatullah, B., & Kurniawati, I. (2025). *Analisis Prediksi Harga Emas Menggunakan Regresi Linear dan K-Nearest Neighbors*. RIGGS: Journal of AI and Digital Business, 4(4). [DOI](https://doi.org/10.31004/riggs.v4i4.3606)
  - Mayasari, R., Heryana, N., & Nugraha, N. (2026). *Technical Indicator-Driven Gold Price Forecasting: A Comparative Machine Learning Analysis*. IEEE ICIC 2026. [DOI](https://doi.org/10.1109/ICIC71916.2026.11798868)
  - Muharrom, M. (2023). *Analisis Komparasi Algoritma Data Mining Naive Bayes, K-Nearest Neighbors dan Regresi Linier Dalam Prediksi Harga Emas*. Bulletin of Information Technology (BIT), 4(4), 430–438. [DOI](https://doi.org/10.47065/bit.v4i4.986)
  - Utomo, P. B., Utami, E., & Raharjo, S. (2019). *Implementasi Metode K-Nearest Neighbor dan Regresi Linear dalam Prediksi Harga Emas*. Informasi Interaktif, 4(2). [Link](https://e-journal.janabadra.ac.id/index.php/informasiinteraktif/article/view/937/0)
  - Kannan, R., Andrès, F., Muthu, K. S., & Anutariya, C. (2024). *Predicting Gold Prices with Rolling Average Representation and Machine Learning*. IEEE ICIESTR 2024. [DOI](https://doi.org/10.1109/ICIESTR60916.2024.10798194)
- **Dataset:** [XAU/USD Gold Price Historical Data (2004–2024+)](https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024) — Kaggle (`novandraanugrah`), diperbarui hingga 30 Januari 2026.
- **Materi & Alur Kelas:** [Study Group ISMILE 2026](https://github.com/sultaniqalbi/study_grup_ismile_2026) (Hari 1 EDA & Cleaning, Hari 2 Regresi Linear, Hari 3 Scaling & KNN, Hari 4 Evaluasi & Perbandingan Model).
- **Referensi Eksplorasi XAU/USD:**
  - [Forecasting XAU/USD 1D — Agustín Bottos (Kaggle)](https://www.kaggle.com/code/agustinbottos/forecasting-xau-usd-1d)
  - [Forecasting XAUUSD with ARIMA Model — Alireza151 (Kaggle)](https://www.kaggle.com/code/alireza151/forcasting-xauusd-with-arima-model) *(hanya sebagai referensi EDA/visualisasi)*.
