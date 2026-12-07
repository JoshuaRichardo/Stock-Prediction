# Stock Price Predictor

Aplikasi Streamlit untuk melihat data saham dari Yahoo Finance dan memprediksi harga penutupan 5 hari ke depan (Day +1 sampai Day +5) dengan model deep learning Conv1D (TensorFlow). Antarmukanya diadaptasi dari desain Figma ke Streamlit (CSS dan HTML).

> Proyek pembelajaran. Hasil prediksi bukan saran investasi.

## Fitur

- Data historis dari Yahoo Finance sesuai ticker yang dimasukkan.
- Prediksi harga 5 hari ke depan dari 20 hari data terakhir.
- Model dilatih sekali per ticker lalu disimpan, jadi prediksi berikutnya tidak perlu melatih ulang.
- Model siap pakai untuk `^JKSE` (IHSG), `BBCA.JK`, `TLKM.JK`, dan `GOTO.JK` di folder `saved_models/`.
- Halaman watchlist, alert, insight, dan profil, serta grafik interaktif dengan Plotly.

## Cara menjalankan

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Cara kerja singkat

- Input: 20 hari terakhir data harga dan volume (`PAST_DAYS_LAG = 20`).
- Output: 5 nilai harga untuk hari ke-1 sampai ke-5 (`PAST_DAYS_TARGET = 5`).
- Arsitektur: Conv1D (200 filter) -> Dropout 0.1 -> Dense 200 -> Flatten -> Dense 5, dilatih dengan MSE dan Adam, dievaluasi dengan MAPE.
- Model dan scaler tersimpan per ticker di `saved_models/` (`<TICKER>.keras` dan `<TICKER>_scalers.pkl`).

## Struktur

```
app.py            aplikasi Streamlit dan logika model
requirements.txt  dependensi
saved_models/     model dan scaler per ticker
```

## Catatan

- File `.pkl` memakai pickle. Jangan memuat file `.pkl` dari sumber yang tidak Anda percaya, karena pickle bisa menjalankan kode saat dimuat.
- Data dari Yahoo Finance (`yfinance`) bisa berubah atau terbatas sewaktu-waktu.
