# Tugas Besar Kecerdasan Buatan — Forecasting Multi-Horizon XAU/USD Timeframe 1D (Regresi Linear & KNN)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sultaniqalbi/tubes_ai_xauusd_2026/blob/main/Tubes_AI_XAUUSD_KNN_Regresi.ipynb)

**Topik:** A. Pembelajaran Mesin untuk Pengenalan Pola  
**Semester Ganjil 2026/2027 · Telkom University**

### Kelompok ARAKANDAR
- **Fadhol Fauzi Bawazir**
- **Muhamad Sultani Qalbi Nursalmi**
- **Joseph Riyanto Gonzalis**

---

## Deskripsi Masalah, Variabel, & Prinsip Validasi
Sistem ini memproyeksikan harga dan arah emas (**XAU/USD**) pada **Timeframe Harian (`1D`) Tahun 2024–2025 (`495` baris mentah, `476` baris fitur bersih)** dengan prinsip **bebas *data leakage*** dan **evaluasi statistik ketat**:

- **6 Variabel Input ($X$):** `ret_1`, `dist_sma5`, `dist_sma20`, `rsi_14` *(SMA 14 hari)*, `range_hl`, `body_oc`, diproses dengan `IQRClipper` dan *scaler* yang di-`fit` **hanya pada 80% Data Latih**.
- **2 Variabel Target ($Y$):**
  1. `Y_Harga`: *log-return* $r_h = \ln(C_{t+h}/C_t)$ untuk `h = 1..5` hari, diprediksi murni oleh **`LinearRegression`** (utama), dibandingkan dengan **`Ridge`** dan **Baseline Naif** ($C_{t+h} = C_t$).
  2. `Y_Arah`: arah **NAIK / TURUN**, diprediksi murni oleh **`KNeighborsClassifier`** (utama, pemilihan *scaler* & hiperparameter via `TimeSeriesSplit` CV pada 80% Train), dibandingkan dengan **`GaussianNB`** dan **Baseline Mayoritas**.

---

## Struktur Repository
```text
├── Tubes_AI_XAUUSD_KNN_Regresi.ipynb        # Notebook Google Colab utama (siap Run All)
├── requirements.txt                         # Versi dependensi Python
├── dataset/
│   ├── README_dataset.md                    # Dokumentasi dataset & kolom
│   └── XAU_1d_2024_2025.csv                 # Dataset XAU/USD Harian 2024–2025 (495 baris)
├── daftar_pustaka/
│   ├── DAFTAR_PUSTAKA.md                    # Daftar pustaka (IEEE & APA) + matriks acuan Bab 2
│   ├── referensi.bib                        # File sitasi BibTeX
│   ├── Martin_2025_RIGGS_Regresi_Linear_KNN_Emas.pdf
│   └── Utomo_2019_InformasiInteraktif_KNN_Regresi_Linear_Emas.pdf
├── .gitignore
└── README.md
```

---

## Hasil Evaluasi Jujur pada 20% Data Uji (`N = 95` Hari, Jul–Des 2025)

### 1. Regresi (`LinearRegression` Utama vs `Ridge` & `Baseline_Naif`)
| Horizon | LR MAE (95% Block CI) | Naif MAE (95% Block CI) | Ridge MAE | LR $R^2$ Harga | LR $R^2$ Return | Diebold-Mariano ($p$-val) | Signifikan ($\alpha=0,05$)? |
|---|---:|---:|---:|---:|---:|---:|---|
| `t+1 hari` | \$38,51 [25,10; 57,95] | \$39,68 [26,30; 57,66] | \$38,78 | 0,96240 | -0,00591 | -0,358 (`p=0,7209`) | **Tidak** |
| `t+2 hari` | \$60,36 [38,27; 90,90] | \$62,11 [41,26; 90,69] | \$60,18 | 0,92096 | -0,00307 | -1,265 (`p=0,2090`) | **Tidak** |
| `t+3 hari` | \$81,62 [50,57; 127,56] | \$85,62 [54,51; 126,64] | \$82,48 | 0,87782 | -0,03993 | -0,193 (`p=0,8471`) | **Tidak** |
| `t+4 hari` | \$91,72 [55,12; 144,12] | \$101,66 [63,80; 151,60] | \$96,13 | 0,84502 | -0,00109 | -3,679 (`p=0,0004`) | **Ya** |
| `t+5 hari` | \$100,35 [60,52; 158,75] | \$114,40 [73,45; 171,24] | \$107,00 | 0,82082 | -0,02576 | -3,050 (`p=0,0030`) | **Ya** |

### 2. Klasifikasi (`KNN` Utama vs `GaussianNB` & `Baseline_Mayoritas`)
*(Seluruh horizon memilih `MinMaxScaler` melalui `TimeSeriesSplit` CV pada Data Latih.)*

| Horizon | Best $k$ (KNN) | KNN Acc (95% CI) | KNN BalAcc | NB Acc | Maj Acc | Binomial $p$ (vs 50%) | McNemar $p$ (vs Maj) |
|---|---|---:|---:|---:|---:|---:|---:|
| `t+1 hari` | 35 (`distance`, L2) | 55,79% [0,474; 0,642] | 0,5318 | 54,74% | 56,84% | `0,1524` (Tidak) | `1,0000` (Tidak) |
| `t+2 hari` | 27 (`uniform`, L2) | 58,95% [0,495; 0,695] | 0,5154 | 55,79% | 65,26% | `0,0501` (Tidak) | `0,3075` (Tidak) |
| `t+3 hari` | 7 (`uniform`, L1) | 58,95% [0,484; 0,695] | 0,5504 | 52,63% | 62,11% | `0,0501` (Tidak) | `0,7194` (Tidak) |
| `t+4 hari` | 7 (`distance`, L1) | 53,68% [0,400; 0,653] | 0,5027 | 63,16% | 64,21% | `0,2692` (Tidak) | `0,1336` (Tidak) |
| `t+5 hari` | 3 (`uniform`, L1) | 61,05% [0,516; 0,716] | 0,5796 | 63,16% | 64,21% | `0,0198` (**Ya**) | `0,7353` (Tidak) |

### Keterbatasan Utama (Dilaporkan Apa Adanya)
- **Sampel uji kecil (`N = 95` hari)** dari rentang data **2 tahun (`2024–2025`)** dengan dominasi tren naik (`56,8%–65,3%`).
- **Sinyal prediksi harian lemah (*weak-form EMH*):** `R2_Return` bernilai negatif di semua horizon dan KNN tidak mengalahkan `Baseline_Mayoritas` secara signifikan di McNemar test.
- **Multikolinearitas `ret_1` & `body_oc` (`VIF > 64`)** terdeteksi pada uji asumsi dan dikonfirmasi oleh uji ablasi.
- **Celah data CSV (`2025-09-12` ke `2025-10-15`)** terdeteksi pada analisis residual sebagai penyebab error terbesar.

---

## Cara Menjalankan di Google Colab
1. Klik tombol **Open in Colab** di bagian atas README ini, lalu jalankan **Runtime → Run all**.
2. Pada **Bagian 12**, isi `tanggal_mulai` dan `jumlah_hari` (`1..5`) untuk melihat output murni `LinearRegression` dan `KNN` secara terpisah.

---

## Daftar Pustaka
1. **Martin et al. (2025)** — *RIGGS Journal*, 4(4), 2359–2366. https://doi.org/10.31004/riggs.v4i4.3606
2. **Mayasari, Heryana, & Nugraha (2026)** — *IEEE ICIC 2026*. https://doi.org/10.1109/ICIC71916.2026.11798868
3. **Utomo, Utami, & Raharjo (2019)** — *Jurnal Informasi Interaktif*, 4(3), 155–159. https://e-journal.janabadra.ac.id/index.php/informasiinteraktif/article/view/937/0
4. **Anugrah, N. (2026)** — *XAU/USD Gold Price Historical Data (2004-2026)* (Version 11, CC0), Kaggle. https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024
