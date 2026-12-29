# Daftar Pustaka — Tugas Besar Kecerdasan Buatan (XAU/USD)

**Kelompok ARAKANDAR** — Semester Ganjil 2026/2027 · Telkom University  
- Fadhol Fauzi Bawazir (`101032400240`)  
- Muhamad Sultani Qalbi Nursalmi (`101032400146`)  
- Yoseph Riyanto Gonsalis Wain (`101032400043`)  

Dokumen ini **hanya mencantumkan referensi asli (100% terverifikasi aktif) yang benar-benar digunakan dan dikutip** dalam perancangan sistem prediksi multi-horizon **XAU/USD** berbasis **Regresi Linear** dan **K-Nearest Neighbors (KNN)**.

---

## 1. Isi Folder `daftar_pustaka/`

| File | Keterangan |
|---|---|
| `DAFTAR_PUSTAKA.md` | Daftar pustaka resmi (format IEEE & APA) + detail dataset Kaggle + matriks acuan Bab 2 |
| `referensi.bib` | File sitasi BibTeX untuk *import* langsung ke Mendeley / Zotero / LaTeX |
| `Martin_2025_RIGGS_Regresi_Linear_KNN_Emas.pdf` | PDF asli (*Open Access*) — Martin et al. (2025), *RIGGS Journal* |
| `Utomo_2019_InformasiInteraktif_KNN_Regresi_Linear_Emas.pdf` | PDF asli (*Open Access*) — Utomo, Utami, & Raharjo (2019), *Jurnal Informasi Interaktif* |

*(Catatan: Jurnal Mayasari et al. [2026] diterbitkan di prosiding resmi **IEEE Xplore** berlangganan, dapat diverifikasi langsung melalui tautan DOI resminya di bawah.)*

---

## 2. Sumber Dataset Resmi (100% Terverifikasi di Kaggle)

- **Judul Resmi di Kaggle:** `XAU/USD Gold Price Historical Data (2004-2026)`
- **Pembuat / Author:** Novandra Anugrah (`novandraanugrah`)
- **Versi & Pembaruan:** Version 11 (diperbarui 2026, mencakup data multi-timeframe 2004–2026)
- **Lisensi:** `CC0: Public Domain`
- **File Subset yang Digunakan:** `XAU_1d_2024_2025.csv` (`495` baris timeframe `1D` sepanjang `02 Jan 2024 – 31 Des 2025`)
- **Tautan Resmi:** https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024

---

## 3. Daftar Pustaka Siap Pakai (Format IEEE)

[1] R. Martin, F. Faisal, I. Aditya, A. Wahidin, B. Rahmatullah, and I. Kurniawati, "Analisis Prediksi Harga Emas Menggunakan Regresi Linear dan K-Nearest Neighbors," *RIGGS: Journal of Artificial Intelligence and Digital Business*, vol. 4, no. 4, pp. 2359–2366, 2025, doi: 10.31004/riggs.v4i4.3606.

[2] R. Mayasari, N. Heryana, and N. Nugraha, "Technical Indicator-Driven Gold Price Forecasting: A Comparative Machine Learning Analysis," in *Proc. 2026 11th Int. Conf. Informatics and Computing (ICIC)*, Yogyakarta, Indonesia, Oct. 2026, doi: 10.1109/ICIC71916.2026.11798868.

[3] P. B. Utomo, E. Utami, and S. Raharjo, "Implementasi Metode K-Nearest Neighbor dan Regresi Linear dalam Prediksi Harga Emas," *Jurnal Informasi Interaktif*, vol. 4, no. 3, pp. 155–159, 2019. [Online]. Available: https://e-journal.janabadra.ac.id/index.php/informasiinteraktif/article/view/937/0

[4] N. Anugrah, "XAU/USD Gold Price Historical Data (2004-2026)," Version 11, *Kaggle Dataset* (CC0: Public Domain), 2026. [Online]. Available: https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024

---

## 4. Daftar Pustaka Siap Pakai (Format APA Edisi ke-7)

- Anugrah, N. (2026). *XAU/USD gold price historical data (2004-2026)* (Version 11) [Data set]. Kaggle. https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024
- Martin, R., Faisal, F., Aditya, I., Wahidin, A., Rahmatullah, B., & Kurniawati, I. (2025). Analisis prediksi harga emas menggunakan Regresi Linear dan K-Nearest Neighbors. *RIGGS: Journal of Artificial Intelligence and Digital Business*, *4*(4), 2359–2366. https://doi.org/10.31004/riggs.v4i4.3606
- Mayasari, R., Heryana, N., & Nugraha, N. (2026). Technical indicator-driven gold price forecasting: A comparative machine learning analysis. In *2026 11th International Conference on Informatics and Computing (ICIC)*. IEEE. https://doi.org/10.1109/ICIC71916.2026.11798868
- Utomo, P. B., Utami, E., & Raharjo, S. (2019). Implementasi metode K-Nearest Neighbor dan Regresi Linear dalam prediksi harga emas. *Jurnal Informasi Interaktif*, *4*(3), 155–159. https://e-journal.janabadra.ac.id/index.php/informasiinteraktif/article/view/937/0

---

## 5. Peran Masing-Masing Jurnal Acuan dalam Sistem Kami (Bab 2 Laporan)

| Jurnal Acuan | Apa yang Diadopsi ke Sistem Kami | Celah Jurnal yang Disempurnakan oleh Sistem Kami |
|---|---|---|
| **Utomo et al. (2019)** | Kombinasi peran **KNN** (klasifikasi) dan **Regresi Linear** (prediksi harga) pada data emas historis jangka panjang | Menambahkan `StandardScaler` serta memindahkan pemilihan $K$ ke `TimeSeriesSplit` di dalam 80% Train (tanpa *test leakage*) |
| **Martin et al. (2025)** | Pembagian kronologis **80% Data Latih : 20% Data Uji**, normalisasi `StandardScaler`, dan metrik MAE/RMSE/$R^2$ pada data emas harian Kaggle | Menghilangkan *intraday leakage*, memakai target *log-return* agar prediksi tidak kolaps saat harga cetak rekor baru, serta melakukan tuning $K$ otomatis |
| **Mayasari et al. (2026)** | Kerangka prediksi berbasis **return stasioner**, fitur indikator teknikal ternormalisasi (`ret_1`, `dist_sma5`, `dist_sma20`, `rsi_14`, `range_hl`, `shadow_asym`), `LinearRegression` + `Ridge` + `KNN`, serta *Time-Series CV* | Memperluas prediksi tunggal ($t+1$) menjadi **multi-horizon (`t+1` s/d `t+5` hari)** dengan *purge gap*, penanganan celah data tanpa interpolasi, seleksi fitur berbasis VIF (`<= 7,50`), pembanding *Baseline Naif*, *Baseline Mayoritas* & `GaussianNB`, uji statistik HLN-DM & McNemar dengan koreksi Holm, *walk-forward* 5-fold, dan panel uji *forecasting* berurutan |
