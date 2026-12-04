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
- **Split Kronologis 70% Train / 15% Validasi / 15% Test** dengan **purge gap = $h$ baris** di batas antar-set agar label masa depan $C_{t+h}$ tidak tumpang tindih.
- **Tuning Anti-Leakage:** `GridSearchCV` dengan `TimeSeriesSplit(n_splits=5, gap=h)` khusus pada data Train; pemilihan *alpha* Ridge dan threshold *high-confidence* KNN dilakukan pada Validasi, lalu diuji apa adanya pada Test.
- **Validasi Lanjutan:** *Walk-forward validation* tahunan (*expanding window*), simulasi *backtest* dengan biaya transaksi 0,02%, serta eksperimen ablasi (*scaling*, kelompok fitur, kurva $k$, dan jebakan regresi level harga vs *log-return*).

---

## Struktur Repository
```text
├── Tubes_AI_XAUUSD_KNN_Regresi.ipynb        # Notebook UTAMA (Timeframe 1D, multi-horizon t+1/3/5/10 hari)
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

## Hasil Evaluasi Aktual pada Data Test (Split Kronologis 70/15/15 + Purge Gap)

### 1. Timeframe Utama — Daily (`1D`)
Sumber: [`hasil/ringkasan_multi_horizon.csv`](hasil/ringkasan_multi_horizon.csv)

| Horizon | LR MAE (USD) | LR RMSE (USD) | LR MAPE (%) | Ridge MAPE (%) | Naif MAPE (%) | LR $R^2$ Harga | LR $R^2$ Return | Best $k$ (KNN) | KNN Acc | KNN BalAcc | KNN AUC | NB Acc | HC Thresh | HC Acc (Coverage) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `t+1 hari` | 21,74 | 42,41 | **0,7787%** | **0,7785%** | 0,7796% | 0,99673 | -0,00300 | 7 (`distance`, L1) | 52,62% | 52,44% | 0,5336 | 52,62% | 0,70 | **54,52%** (42,88%) |
| `t+3 hari` | 39,84 | 71,01 | 1,3993% | 1,3955% | 1,3952% | 0,99084 | -0,02820 | 11 (`uniform`, L1) | 51,12% | 50,08% | 0,5030 | 46,75% | 0,65 | **53,45%** (29,00%) |
| `t+5 hari` | 50,84 | 91,44 | **1,7821%** | **1,7830%** | 1,7993% | 0,98481 | -0,04073 | 11 (`distance`, L1) | **57,25%** | **55,62%** | 0,5626 | 45,00% | 0,70 | **61,47%** (27,25%) |
| `t+10 hari` | 73,20 | 123,31 | 2,6020% | **2,5535%** | 2,5726% | 0,97237 | -0,11833 | 119 (`uniform`, L1) | **59,32%** | 52,23% | 0,5212 | 44,93% | 0,60 | **63,22%** (10,89%) |

> **Catatan Jujur:** Nilai $R^2$ harga ($>0,97$) tinggi terutama karena autokorelasi level harga emas; nilai $R^2$ *return* dan perbandingan terhadap *baseline naif* ditampilkan secara transparan agar evaluasi tidak menyesatkan.

### 2. Perbandingan Timeframe Uji Coba — 4 Jam (`4H`)
Sumber: [`hasil/uji_coba/4h_ringkasan_multi_horizon.csv`](hasil/uji_coba/4h_ringkasan_multi_horizon.csv)

| Horizon | LR MAPE (%) | Naif MAPE (%) | Best $k$ (KNN) | KNN Acc | KNN BalAcc | NB Acc | HC Acc (Coverage) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `t+1 candle (4H)` | 0,2768% | 0,2740% | 101 | 49,64% | 49,54% | 50,66% | 54,89% (7,09%) |
| `t+3 candle (12H)` | 0,5181% | 0,5115% | 101 | 50,50% | 49,55% | 50,48% | 52,01% (8,10%) |
| `t+6 candle (1D)` | 0,7641% | 0,7560% | 75 | 52,85% | 51,59% | 51,45% | 54,56% (15,42%) |
| `t+12 candle (2D)` | 1,1159% | 1,1156% | 21 | 51,54% | 50,22% | 50,48% | 53,03% (25,54%) |

Timeframe `1D` terbukti lebih stabil dan memiliki sinyal arah yang lebih kuat dibandingkan `4H` yang memiliki *noise* intraday lebih tinggi.

---

## Cara Menjalankan di Google Colab
1. Klik tombol **Open in Colab** di bagian atas README ini (atau buka salah satu notebook di folder `uji_coba/`).
2. Jalankan seluruh sel secara berurutan (**Runtime → Run all**).
3. Notebook akan otomatis mengunduh file CSV yang diperlukan dari repository GitHub ini apabila dijalankan di lingkungan Colab tanpa file lokal.

---

## Referensi
- **Dataset:** [XAU/USD Gold Price Historical Data (2004–2024+)](https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024) — Kaggle (`novandraanugrah`), diperbarui hingga 30 Januari 2026.
- **Materi & Alur Kelas:** [Study Group ISMILE 2026](https://github.com/sultaniqalbi/study_grup_ismile_2026) (Hari 1 EDA & Cleaning, Hari 2 Regresi Linear, Hari 3 Scaling & KNN, Hari 4 Evaluasi & Perbandingan Model).
- **Referensi Eksplorasi XAU/USD:**
  - [Forecasting XAU/USD 1D — Agustín Bottos (Kaggle)](https://www.kaggle.com/code/agustinbottos/forecasting-xau-usd-1d)
  - [Forecasting XAUUSD with ARIMA Model — Alireza151 (Kaggle)](https://www.kaggle.com/code/alireza151/forcasting-xauusd-with-arima-model) *(hanya sebagai referensi EDA/visualisasi; pemodelan pada proyek ini murni menggunakan Regresi Linear & KNN sesuai ketentuan Tugas Besar)*.
