# Tugas Besar Kecerdasan Buatan — Forecasting Multi-Horizon XAU/USD Timeframe 1D (Regresi Linear & KNN)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sultaniqalbi/tubes_ai_xauusd_2026/blob/main/Tubes_AI_XAUUSD_KNN_Regresi.ipynb)

**Topik:** A. Pembelajaran Mesin untuk Pengenalan Pola  
**Semester Ganjil 2026/2027 · Telkom University**

### Kelompok ARAKANDAR
- **Fadhol Fauzi Bawazir** (`101032400240`)
- **Muhamad Sultani Qalbi Nursalmi** (`101032400146`)
- **Yoseph Riyanto Gonsalis Wain** (`101032400043`)

---

## Deskripsi Masalah, Variabel, & Metodologi Validasi
Sistem ini memproyeksikan harga dan arah emas (**XAU/USD**) pada **Timeframe Harian (`1D`) Tahun 2024–2025 (`495` baris mentah)** menggunakan **`LinearRegression`** (model utama regresi) dan **`KNeighborsClassifier` / KNN** (model utama klasifikasi), dengan fokus pada **validasi statistik bebas *data leakage***.

### 1. Penanganan Celah Data (`2025-09-12` s/d `2025-10-15`)
- Pada arsip sumber asli Kaggle, periode **15 September – 14 Oktober 2025** (`33` hari kalender / **`22` hari kerja**) tidak tersedia di seluruh *timeframe*.
- **Tanpa interpolasi atau data buatan:** tanggal yang hilang ditandai secara eksplisit, lalu **`20` sampel** yang jendela fiturnya (`SMA20`/`RSI14`/`ret_1`) melintasi celah serta **`h` sampel (`1..5` baris)** yang targetnya (`t+h`) melintasi celah **dibuang** sebelum pembagian `80:20` + *purge gap* (`Total_Bersih = 454..446` hari; `Test_20% = 91..90` hari).

### 2. Perbaikan Multikolinearitas (Berdasarkan VIF & CV Data Latih)
- Pada fitur awal, `ret_1` (`VIF = 64,91`) dan `body_oc` (`VIF = 63,55`) mengalami multikolinearitas berat karena $\text{Open}_t \approx \text{Close}_{t-1}$.
- Sebagai perubahan terencana murni berdasarkan **VIF dan `TimeSeriesSplit` CV pada 80% Data Latih**, `body_oc` diganti dengan **`shadow_asym`** (asimetri sumbu atas/bawah *candlestick*), menurunkan `VIF` `ret_1` menjadi **`2,20`** (seluruh 6 fitur memiliki `VIF <= 7,50`):
  1. `ret_1`: $\ln(\text{Close}_t / \text{Close}_{t-1})$
  2. `dist_sma5`: $(\text{Close}_t - \text{SMA}_5) / \text{SMA}_5$
  3. `dist_sma20`: $(\text{Close}_t - \text{SMA}_{20}) / \text{SMA}_{20}$
  4. `rsi_14`: *Relative Strength Index* 14 hari *(rata-rata sederhana / SMA 14 hari, bukan Wilder)*
  5. `range_hl`: $(\text{High}_t - \text{Low}_t) / \text{Close}_t$
  6. `shadow_asym`: $\frac{(\text{High}_t - \max(\text{Open}_t, \text{Close}_t)) - (\min(\text{Open}_t, \text{Close}_t) - \text{Low}_t)}{\text{High}_t - \text{Low}_t}$

---

## Struktur Repository
```text
├── Tubes_AI_XAUUSD_KNN_Regresi.ipynb        # Notebook Google Colab utama (siap Run All)
├── requirements.txt                         # Versi dependensi Python
├── dataset/
│   ├── README_dataset.md                    # Dokumentasi dataset & catatan celah tanggal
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

## Hasil Evaluasi Aktual pada 20% Data Uji Bebas Celah (`N = 90–91` Hari)

### 1. Regresi: `LinearRegression` (Utama) vs `Baseline_Naif` (HLN Diebold-Mariano + Koreksi Holm)
| Horizon | LR MAE (95% Block CI) | Naif MAE (95% Block CI) | Ridge MAE | LR $R^2$ Harga | LR $R^2$ Return | HLN-DM Stat | $p_{\text{raw}}$ | $p_{\text{Holm}}$ | Lolos Holm ($<0,05$)? |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| `t+1 hari` | \$25,59 [20,62; 30,28] | \$25,41 [20,55; 30,53] | \$25,53 | 0,99243 | -0,00074 | -0,439 | 0,6617 | 0,6617 | **Tidak** |
| `t+2 hari` | \$38,30 [30,13; 45,10] | \$39,29 [31,13; 46,51] | \$38,42 | 0,98512 | +0,01964 | -1,291 | 0,2000 | 0,3999 | **Tidak** |
| `t+3 hari` | \$48,33 [35,79; 56,79] | \$50,75 [36,88; 60,90] | \$49,33 | 0,97864 | +0,04897 | -1,980 | 0,0508 | 0,2542 | **Tidak** |
| `t+4 hari` | \$53,84 [38,84; 64,15] | \$59,87 [44,49; 73,02] | \$55,97 | 0,97456 | +0,04070 | -1,871 | 0,0646 | 0,2585 | **Tidak** |
| `t+5 hari` | \$58,85 [44,19; 71,45] | \$66,43 [50,63; 82,21] | \$61,58 | 0,97056 | +0,04189 | -1,851 | 0,0674 | 0,2585 | **Tidak** |

> **Temuan Sensitivitas Celah:** Apabila sampel lintas-celah `2025-09-12..2025-10-15` tidak dibuang, uji HLN-DM menghasilkan $p_{\text{Holm}} = 0,0035$ pada `t+3..t+5`. Artinya, signifikansi tersebut hanyalah artefak lompatan harga 33 hari; pada data bersih bebas celah, **`LinearRegression` tidak mengalahkan `Baseline_Naif` secara signifikan** setelah koreksi Holm-Bonferroni.

### 2. Klasifikasi: `KNN` (Utama) vs `Baseline_Mayoritas` (Uji Utama McNemar + Koreksi Holm)
| Horizon | Scaler & Best $k$ (CV) | KNN Acc (95% CI) | KNN BalAcc | NB Acc | Maj Acc | McNemar $p_{\text{raw}}$ | McNemar $p_{\text{Holm}}$ | Lolos Holm ($<0,05$)? | Binomial vs 50% ($p_{\text{Holm}}$) |
|---|---|---:|---:|---:|---:|---:|---:|---|---:|
| `t+1 hari` | `StandardScaler`, `k=35` (`uniform`, L2) | 51,65% [0,440; 0,593] | 0,4872 | 50,55% | 57,14% | 0,4414 | 1,0000 | **Tidak** | 0,4608 |
| `t+2 hari` | `StandardScaler`, `k=11` (`uniform`, L1) | 65,93% [0,571; 0,769] | 0,5956 | 54,95% | 63,74% | 0,8318 | 1,0000 | **Tidak** | 0,0078 *(pelengkap)* |
| `t+3 hari` | `MinMaxScaler`, `k=15` (`uniform`, L1) | 56,67% [0,456; 0,689] | 0,5046 | 50,00% | 60,00% | 0,6291 | 1,0000 | **Tidak** | 0,3692 |
| `t+4 hari` | `StandardScaler`, `k=3` (`uniform`, L1) | 54,44% [0,433; 0,667] | 0,4995 | 60,00% | 65,56% | 0,1116 | 0,5581 | **Tidak** | 0,4608 |
| `t+5 hari` | `StandardScaler`, `k=3` (`uniform`, L2) | 63,33% [0,533; 0,767] | 0,5474 | 60,00% | 64,44% | 1,0000 | 1,0000 | **Tidak** | 0,0297 *(pelengkap)* |

---

## Keterbatasan Utama
- **Tidak mengalahkan *baseline* secara signifikan:** Setelah koreksi uji berulang Holm-Bonferroni pada deret bebas celah, baik `LinearRegression` (vs `Baseline_Naif`) maupun `KNN` (vs `Baseline_Mayoritas`) **tidak signifikan pada $\alpha = 0,05$**.
- **Ukuran sampel kecil (`N = 90–91` hari uji)**, cakupan hanya **2 tahun (`2024–2025`)**, dan terdapat **`22` hari kerja hilang** (`2025-09-15 s/d 2025-10-14`) pada CSV sumber.
- **Definisi RSI:** `rsi_14` menggunakan SMA 14 hari (bukan *Wilder's smoothing*).

---

## Daftar Pustaka
1. **Martin et al. (2025)** — *RIGGS Journal*, 4(4), 2359–2366. https://doi.org/10.31004/riggs.v4i4.3606
2. **Mayasari, Heryana, & Nugraha (2026)** — *IEEE ICIC 2026*. https://doi.org/10.1109/ICIC71916.2026.11798868
3. **Utomo, Utami, & Raharjo (2019)** — *Jurnal Informasi Interaktif*, 4(3), 155–159. https://e-journal.janabadra.ac.id/index.php/informasiinteraktif/article/view/937/0
4. **Anugrah, N. (2026)** — *XAU/USD Gold Price Historical Data (2004-2026)* (Version 11, CC0), Kaggle. https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024
