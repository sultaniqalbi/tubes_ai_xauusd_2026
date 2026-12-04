# Dataset Historis XAU/USD (2004–2026)

## Sumber
- Kaggle: [XAU/USD Gold Price Historical Data (2004–2024+)](https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024) oleh `novandraanugrah`.
- Data diekstrak dari arsip `archive.zip` lokal yang mencakup pembaruan hingga **30 Januari 2026**.

## Struktur Kolom
Setiap file CSV menggunakan pemisah titik koma (`;`) dengan kolom:
- `Date`: timestamp dengan format `YYYY.MM.DD HH:MM`
- `Open`: harga pembukaan (USD/troy oz)
- `High`: harga tertinggi
- `Low`: harga terendah
- `Close`: harga penutupan
- `Volume`: volume tick

## Daftar Timeframe
| File | Keterangan | Status di GitHub |
|---|---|---|
| `XAU_1d_data.csv` | Daily (1 hari) — **Timeframe Utama** (5.531 baris) | Di-upload |
| `XAU_4h_data.csv` | 4 Jam — **Timeframe Uji Coba** (32.960 baris) | Di-upload |
| `XAU_1h_data.csv` | 1 Jam | Di-upload |
| `XAU_30m_data.csv` | 30 Menit | Di-upload |
| `XAU_15m_data.csv` | 15 Menit | Di-upload |
| `XAU_1w_data.csv` | Mingguan (1 minggu) | Di-upload |
| `XAU_1Month_data.csv` | Bulanan (1 bulan) | Di-upload |
| `XAU_5m_data.csv` | 5 Menit (~74 MB) | Di-gitignore (ukuran > 50 MB) |
| `XAU_1m_data.csv` | 1 Menit (~348 MB) | Di-gitignore (melebihi batas 100 MB GitHub) |

> **Catatan:** File `XAU_1m_data.csv` dan `XAU_5m_data.csv` tetap tersedia secara lokal di folder `dataset/`, tetapi tidak di-push ke GitHub agar sesuai batas ukuran file repository.
