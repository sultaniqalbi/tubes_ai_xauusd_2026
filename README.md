# Tugas Besar Kecerdasan Buatan — Forecasting Multi-Horizon XAU/USD Timeframe 1D (Regresi Linear & KNN)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sultaniqalbi/tubes_ai_xauusd_2026/blob/main/Tubes_AI_XAUUSD_KNN_Regresi.ipynb)

**Topik:** A. Pembelajaran Mesin untuk Pengenalan Pola  
**Semester Ganjil 2026/2027 · Telkom University**

### Kelompok ARAKANDAR
- **Fadhol Fauzi Bawazir**
- **Muhamad Sultani Qalbi Nursalmi**
- **Joseph Riyanto Gonzalis**

---

## Deskripsi Masalah, Variabel, & Metode
Sistem ini memproyeksikan harga dan arah pergerakan emas (**XAU/USD**) dengan fokus penuh pada **Timeframe Harian (`1D`) Tahun 2024–2025 (`495` sampel)** menggunakan algoritma kelas sesuai ketentuan Tugas Besar:

### Variabel Penelitian (6 Variabel Input $X$ + 2 Variabel Target $Y$)
- **Variabel Input ($X_1 \dots X_6$):**
  1. `ret_1`: $\ln(\text{Close}_t / \text{Close}_{t-1})$ (Log-return harian)
  2. `dist_sma5`: $(\text{Close}_t - \text{SMA}_5) / \text{SMA}_5$ (Jarak ke tren 5 hari)
  3. `dist_sma20`: $(\text{Close}_t - \text{SMA}_{20}) / \text{SMA}_{20}$ (Jarak ke tren 20 hari)
  4. `rsi_14`: *Relative Strength Index* 14 hari (jenuh beli/jual)
  5. `range_hl`: $(\text{High}_t - \text{Low}_t) / \text{Close}_t$ (Volatilitas harian)
  6. `body_oc`: $(\text{Close}_t - \text{Open}_t) / \text{Close}_t$ (Kekuatan candle harian)
- **Variabel Target ($Y$):**
  1. `Y_Harga`: *Log-return* $r_h = \ln(C_{t+h}/C_t)$ untuk rekonstruksi **Harga `Close` (USD)** menggunakan **`LinearRegression` & `Ridge`** (dilengkapi *IQR Winsorizing* & `StandardScaler` agar prediksi stabil dan tidak melonjak berlebihan).
  2. `Y_Arah`: Arah pergerakan harga (**`NAIK`** vs **`TURUN`**) menggunakan **`KNeighborsClassifier` (KNN)**, dibandingkan dengan **`GaussianNB`** dan *Baseline Mayoritas*.

---

## Struktur Repository
```text
├── Tubes_AI_XAUUSD_KNN_Regresi.ipynb        # Notebook Google Colab (Timeframe 1D 2024–2025, 6 Variabel X)
├── dataset/
│   ├── README_dataset.md                    # Dokumentasi dataset & kolom
│   └── XAU_1d_2024_2025.csv                 # Dataset XAU/USD Harian 2024–2025 (495 baris)
├── daftar_pustaka/
│   ├── DAFTAR_PUSTAKA.md                    # Daftar pustaka (IEEE & APA) + matriks acuan Bab 2
│   ├── referensi.bib                        # File sitasi BibTeX (Mendeley / Zotero / LaTeX)
│   ├── Martin_2025_RIGGS_Regresi_Linear_KNN_Emas.pdf
│   └── Utomo_2019_InformasiInteraktif_KNN_Regresi_Linear_Emas.pdf
├── .gitignore
└── README.md
```

---

## Hasil Evaluasi Aktual pada 20% Data Uji (`95` Hari, Jul–Des 2025)

Sumber: [`Tubes_AI_XAUUSD_KNN_Regresi.ipynb`](Tubes_AI_XAUUSD_KNN_Regresi.ipynb)

| Horizon | LR MAE (USD) | Ridge MAE (USD) | Ridge RMSE (USD) | Ridge MAPE (%) | Naif MAPE (%) | Ridge $R^2$ Harga | Best $k$ (KNN) | KNN Acc | KNN BalAcc | NB Acc |
|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| `t+1 hari` | **38,51** | 38,78 | 76,81 | 0,9772% | 1,0000% | 0,96292 | 35 (`distance`) | **58,95%** | 56,84% | 54,74% |
| `t+2 hari` | 60,36 | **60,18** | 112,35 | **1,5140%** | 1,5619% | 0,92067 | 27 (`uniform`) | **63,16%** | 54,77% | 55,79% |
| `t+3 hari` | **80,83** | 82,48 | 137,41 | 2,0657% | 2,1419% | 0,88134 | 7 (`uniform`) | **62,11%** | 57,58% | 52,63% |
| `t+4 hari` | **91,04** | 96,13 | 158,44 | 2,4058% | 2,5423% | 0,84223 | 3 (`uniform`) | 53,68% | 49,61% | 63,16% |
| `t+5 hari` | **99,89** | 107,00 | 170,24 | 2,6858% | 2,8688% | 0,81787 | 3 (`uniform`) | **60,00%** | 57,14% | 63,16% |

> **Catatan Jujur:** Nilai $R^2$ harga tinggi karena sifat autokorelasi level harga harian emas; pada seluruh horizon `t+1` s/d `t+5` hari, model regresi *log-return* mengungguli *Baseline Naif*, sementara akurasi arah KNN berkisar **53,68%–63,16%** (sejalan dengan batas realistis *weak-form EMH* pasar emas harian).

---

## Cara Menjalankan & Menguji di Google Colab
1. Klik tombol **Open in Colab** di bagian atas README ini.
2. Jalankan seluruh sel (**Runtime → Run all**).
3. Pada **Bagian 9 (`Uji Forecasting Berurutan Timeframe 1D`)**, masukkan `tanggal_mulai` di periode 20% Data Uji (misal `"2025-10-15"`) dan `jumlah_hari` (misal `5`) untuk melihat output murni prediksi `5` hari ke depan, lalu cocokkan langsung ke `dataset/XAU_1d_2024_2025.csv`.

---

## Daftar Pustaka (100% Terverifikasi & Digunakan)
Detail format IEEE, APA, BibTeX, matriks acuan Bab 2, serta PDF jurnal *Open Access* tersedia di [`daftar_pustaka/DAFTAR_PUSTAKA.md`](daftar_pustaka/DAFTAR_PUSTAKA.md).

1. **Martin, R., Faisal, F., Aditya, I., Wahidin, A., Rahmatullah, B., & Kurniawati, I. (2025).** *Analisis Prediksi Harga Emas Menggunakan Regresi Linear dan K-Nearest Neighbors*. RIGGS: Journal of Artificial Intelligence and Digital Business, 4(4), 2359–2366. https://doi.org/10.31004/riggs.v4i4.3606
2. **Mayasari, R., Heryana, N., & Nugraha, N. (2026).** *Technical Indicator-Driven Gold Price Forecasting: A Comparative Machine Learning Analysis*. 2026 11th International Conference on Informatics and Computing (ICIC), IEEE. https://doi.org/10.1109/ICIC71916.2026.11798868
3. **Utomo, P. B., Utami, E., & Raharjo, S. (2019).** *Implementasi Metode K-Nearest Neighbor dan Regresi Linear dalam Prediksi Harga Emas*. Jurnal Informasi Interaktif, 4(3), 155–159. https://e-journal.janabadra.ac.id/index.php/informasiinteraktif/article/view/937/0
4. **Anugrah, N. (2026).** *XAU/USD Gold Price Historical Data (2004-2026)* (Version 11, CC0: Public Domain) [Dataset]. Kaggle. https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024
