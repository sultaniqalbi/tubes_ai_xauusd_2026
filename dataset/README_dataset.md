# Dataset Historis XAU/USD Timeframe 1 Hari (1D) — Tahun 2024–2025

## Sumber Resmi (Kaggle)
- **Judul Dataset Induk:** [XAU/USD Gold Price Historical Data (2004-2026)](https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024)
- **Pembuat:** Novandra Anugrah (`novandraanugrah`)
- **Versi:** Version 11 (2026), Lisensi `CC0: Public Domain`
- **Subset Fokus Proyek:** Data candle **Harian (`1D`)** sepanjang **2 Tahun (`02 Januari 2024 – 31 Desember 2025`)**.

## Struktur Kolom
File `XAU_1d_2024_2025.csv` menggunakan pemisah titik koma (`;`) dengan kolom:
- `Date`: timestamp dengan format `YYYY.MM.DD HH:MM` (`2024.01.02 00:00` s/d `2025.12.31 00:00`)
- `Open`: harga pembukaan (USD/troy oz)
- `High`: harga tertinggi
- `Low`: harga terendah
- `Close`: harga penutupan
- `Volume`: volume tick

## File Dataset
| File | Keterangan | Jumlah Baris | Rentang Harga Close (USD) |
|---|---|---:|---|
| `XAU_1d_2024_2025.csv` | Timeframe Harian (`1D`), Tahun 2024–2025 | 495 | \$1.992,10 – \$4.531,17 |

> **Catatan Celah Data Asli:** Pada sumber Kaggle ini terdapat celah tanggal antara `2025-09-12` dan `2025-10-15` (`22` hari kerja tidak tercatat). File CSV tidak diinterpolasi; seluruh sampel yang jendela fitur (`SMA20`) atau targetnya (`t+h`) melintasi celah dibuang oleh pipeline notebook sebelum pembagian `80:20`.
