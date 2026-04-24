# Oil Price Forecast LSTM

Crude oil price forecasting for 2025-2026 using a Bidirectional LSTM model with macroeconomic and rolling-price features.

## Overview

Project ini membangun model time-series berbasis LSTM untuk memprediksi harga minyak mentah menggunakan data historis bulanan dari Januari 2006 sampai Desember 2024.

Model terbaik yang digunakan adalah **Bidirectional LSTM + LSTM** dengan fitur:

- `eur_usd`
- `inventory`
- `production`
- `rigs`
- `inflation`
- `price_6m_rolling`
- `price_12m_rolling`
- `price_6m_lag`

Notebook utama juga sudah diperbarui untuk menghasilkan forecast **2025** dan **2026** secara rekursif dari model terbaik yang sama.

## Repository Suggestion

Jika project ini di-push ke GitHub, nama repository yang direkomendasikan:

`oil-price-forecast-lstm`

Description GitHub yang direkomendasikan:

`Crude oil price forecasting for 2025-2026 using a Bidirectional LSTM model with macroeconomic and rolling-price features.`

## Dataset Split

- Training data: `2006-01-01` sampai `2023-12-01`
- Testing data: `2024-01-01` sampai `2024-12-01`

## Model Architecture

Model terbaik dibangun dengan konfigurasi berikut:

- Bidirectional LSTM: 64 units
- LSTM: 32 units
- Dense: 16 -> 8 -> 1
- Dropout: 0.2
- L2 regularization
- Optimizer: Adam
- Loss: MSE
- Timesteps: 3 bulan

## Current Results

Berdasarkan file hasil yang ada saat ini:

- Test RMSE: `7.36`
- Test MAE: `5.55`
- Test MAPE: `6.87%`
- Estimated accuracy: `93.13%`

Forecast ringkasan:

- Rata-rata forecast 2025: `68.18 USD/barrel`
- Rata-rata forecast 2026: `65.78 USD/barrel`
- Rentang forecast 2025-2026: `64.21 - 70.59 USD/barrel`

## Project Files

- [lstm.ipynb](./lstm.ipynb): notebook utama untuk training, evaluasi, dan forecasting
- [oil_price_train.csv](./oil_price_train.csv): data training
- [oil_price_test.csv](./oil_price_test.csv): data testing
- [2024_predictions.csv](./2024_predictions.csv): hasil prediksi model pada data 2024
- [2025_forecast.csv](./2025_forecast.csv): forecast harga minyak tahun 2025
- [2026_forecast.csv](./2026_forecast.csv): forecast harga minyak tahun 2026
- [2025_2026_forecast.csv](./2025_2026_forecast.csv): gabungan forecast 2025 dan 2026
- [best_model.h5](./best_model.h5): checkpoint model terbaik
- [oil_price_lstm_model.h5](./oil_price_lstm_model.h5): model final yang disimpan
- [data_description.txt](./data_description.txt): deskripsi fitur dataset

## Requirements

Library utama yang digunakan:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `tensorflow`

Contoh instalasi:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

## How to Run

1. Buka `lstm.ipynb` di Jupyter Notebook atau VS Code.
2. Jalankan cell dari atas ke bawah.
3. Model akan:
   - membaca data training dan testing,
   - melakukan preprocessing,
   - melatih model terbaik,
   - mengevaluasi prediksi 2024,
   - membuat forecast 2025 dan 2026,
   - menyimpan hasil ke file CSV.

## Forecasting Approach

Forecast 2025-2026 dibuat dengan pendekatan rekursif:

- model memprediksi harga bulan berikutnya,
- hasil prediksi dimasukkan kembali ke rangkaian historis,
- fitur rolling dan lag dibangun ulang dari harga aktual + prediksi,
- variabel eksogen masa depan diperkirakan dari rata-rata musiman bulan yang sama pada riwayat terbaru.

Pendekatan ini membuat hasil forecast lebih konsisten dibanding metode lama yang langsung mencampur skala fitur dan harga.

## Notes

- Project ini berbasis notebook, jadi workflow utama ada di `lstm.ipynb`.
- Forecast masa depan tetap bergantung pada asumsi variabel eksogen.
- Faktor eksternal seperti geopolitik, kebijakan OPEC, dan shock pasar belum dimodelkan secara eksplisit.

## Author

Disusun untuk eksperimen prediksi harga minyak mentah berbasis RNN/LSTM.
