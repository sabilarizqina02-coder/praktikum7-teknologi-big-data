# LAPORAN PRAKTIKUM 7
### Machine Learning untuk Prediksi Traffic (Smart City AI)

---

## Deskripsi

Project ini merupakan implementasi sistem prediksi traffic menggunakan teknologi Machine Learning dalam konteks Smart City. Sistem dibangun untuk mengolah data traffic historis dan memprediksi jumlah kendaraan berdasarkan waktu dan kondisi sebelumnya, kemudian menampilkannya dalam bentuk dashboard interaktif.

Pada praktikum ini dilakukan pengembangan pipeline data mulai dari data mentah (raw), proses data cleaning, feature engineering, hingga pembuatan model machine learning menggunakan algoritma Random Forest. Hasil dari model tersebut kemudian divisualisasikan menggunakan Streamlit agar mudah dipahami.

---

## Teknologi yang Digunakan

- Python  
- Pandas  
- Scikit-learn  
- Joblib  
- Streamlit  
- Matplotlib  

---

## Struktur Project

Struktur project pada praktikum ini disusun secara terorganisir untuk memisahkan setiap proses dalam pipeline Big Data:
bigdata-project/
│
├── data/
│ ├── raw/
│ │ └── traffic_smartcity_v1.csv
│ ├── clean/
│ │ └── traffic_smartcity_clean_v1.csv
│
├── scripts/
│ └── traffic_data_cleaning_v1.py
│
├── analytics/
│ └── traffic_ml_model_v1.py
│
├── dashboard/
│ └── traffic_dashboard_v1.py
│
├── models/
│ └── traffic_model_v1.pkl
│
└── README.md

Struktur ini menunjukkan alur pipeline dari data mentah hingga menjadi dashboard interaktif.

---

## Arsitektur Sistem

data/raw → data/clean → analytics → model → dashboard → insight

---

## Cara Menjalankan

1. Jalankan Data Cleaning
python scripts/traffic_data_cleaning_v1.py

---

2. Jalankan Model Machine Learning
python analytics/traffic_ml_model_v1.py

---

3. Jalankan Dashboard
streamlit run dashboard/traffic_dashboard_v1.py

---

## Fitur Utama

Sistem mampu menampilkan:

- Rata-rata Traffic  
- Maksimum Traffic  
- Grafik Traffic Trend  
- Prediksi jumlah kendaraan  
- Dashboard interaktif  

---

## Kesimpulan

Sistem berhasil melakukan prediksi traffic menggunakan Machine Learning dan menampilkan hasilnya dalam dashboard interaktif. Penggunaan feature sederhana seperti jam, hari, dan lag terbukti cukup efektif dalam memprediksi jumlah kendaraan.

Pipeline data yang terstruktur juga memudahkan dalam pengolahan data serta integrasi antara model dan visualisasi. Praktikum ini menunjukkan bagaimana konsep Big Data dan Machine Learning dapat diterapkan dalam sistem Smart City.

---
