# Dataset Historis XAU/USD (2004–2026)

## Sumber
- Kaggle: [XAU/USD Gold Price Historical Data (2004–2024+)](https://www.kaggle.com/datasets/novandraanugrah/xauusd-gold-price-historical-data-2004-2024) oleh `novandraanugrah`, diperbarui hingga **30 Januari 2026**.

## Struktur Kolom
Setiap file CSV menggunakan pemisah titik koma (`;`) dengan kolom:
- `Date`: timestamp dengan format `YYYY.MM.DD HH:MM`
- `Open`: harga pembukaan (USD/troy oz)
- `High`: harga tertinggi
- `Low`: harga terendah
- `Close`: harga penutupan
- `Volume`: volume tick

## File Dataset yang Digunakan
| File | Keterangan | Jumlah Baris Mentah |
|---|---|---:|
| `XAU_1d_data.csv` | Daily (1 Hari) — **Timeframe Utama** | 5.531 |
| `XAU_4h_data.csv` | 4 Jam — **Timeframe Uji Coba Pembanding** | 32.960 |
