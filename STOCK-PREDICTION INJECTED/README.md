# Streamlit Stock Prediction App, Figma Design Integrated

## Cara pakai

1. Backup file app.py lama.
2. Copy file app.py dari folder ini ke folder project Streamlit kamu.
3. Jalankan:

```bash
streamlit run app.py
```

## Dependency utama

```bash
pip install streamlit yfinance pandas numpy scipy scikit-learn tensorflow
```

## Perubahan penting

- Design baru dari Figma React sudah diadaptasi ke Streamlit CSS dan HTML card.
- Logic model lama tetap dipertahankan.
- Target prediksi diperbaiki menjadi Day +1 sampai Day +5.
- Urutan input 20 hari terakhir diperbaiki dari data lama ke data terbaru.
- Data dummy utama diganti menjadi data Yahoo Finance sesuai ticker.
