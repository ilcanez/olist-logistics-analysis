# 📦 Olist Logistics & Delivery Performance Analysis

Analisis On-Time Delivery Rate (OTDR) dan identifikasi faktor penyebab keterlambatan pengiriman pada platform e-commerce Olist (Brasil).

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📋 Daftar Isi
- [Latar Belakang](#latar-belakang)
- [Pertanyaan Bisnis](#pertanyaan-bisnis)
- [Dataset](#dataset)
- [Metodologi](#metodologi)
- [Temuan Utama](#temuan-utama)
- [Rekomendasi](#rekomendasi)
- [Tools](#tools-yang-digunakan)

---

## Latar Belakang

Analisis ini dilakukan untuk mengidentifikasi On-Time Delivery Rate (OTDR) pengiriman pada platform Olist, menganalisis hubungan antara wilayah distribusi dengan tingkat keterlambatan, serta mengidentifikasi wilayah dengan persentase keterlambatan tertinggi. Selain itu, analisis ini juga menguji apakah berat produk dan freight value berpengaruh terhadap keterlambatan pengiriman.

Dataset yang digunakan berasal dari Kaggle dengan judul *Brazilian E-Commerce Public Dataset by Olist*, terdiri dari 9 dataset terpisah. Salah satunya adalah dataset orders yang memiliki ±99.000 baris data dengan total 8 kolom berisi informasi terkait status dan timeline pengiriman.

Keterlambatan pengiriman merupakan faktor krusial bagi platform e-commerce — OTDR yang rendah berpotensi menurunkan tingkat kepuasan dan retensi pelanggan, karena konsumen cenderung memilih toko dengan rekam jejak pengiriman yang lebih konsisten. Pada analisis ini, digunakan threshold OTDR sebesar **90%** (mengacu pada standar minimum Amazon Seller-Fulfilled) sebagai benchmark evaluasi.

---

## Pertanyaan Bisnis

1. Berapa persentase On-Time Delivery Rate (OTDR) yang dimiliki Olist?
2. Apakah wilayah geografis memengaruhi tingkat keterlambatan? Wilayah mana yang memiliki tingkat keterlambatan tertinggi?
3. Apakah berat produk dan freight value menjadi faktor signifikan dalam keterlambatan pengiriman?

---

## Dataset

**Brazilian E-Commerce Public Dataset by Olist**
Sumber: [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Dataset utama yang digunakan dalam analisis ini:
| Dataset | Keterangan |
|---|---|
| `olist_orders_dataset.csv` | Status dan timeline pengiriman |
| `olist_customers_dataset.csv` | Informasi lokasi pelanggan |
| `olist_order_items_dataset.csv` | Detail item per order, harga, freight value |
| `olist_products_dataset.csv` | Atribut produk (berat, dimensi, kategori) |

---

## Metodologi

1. **Load & eksplorasi data** — pengecekan struktur, tipe data, dan missing values
2. **Filtering** — data dibatasi hanya pada order dengan status `delivered`
3. **Feature engineering** — penambahan kolom `delay_days` dan `is_late` sebagai indikator biner keterlambatan
4. **Data integration** — merge dataset `orders`, `customers`, `items`, dan `products` menggunakan `order_id` dan `customer_id` sebagai key
5. **Hypothesis testing** — analisis 3 hipotesis (lokasi, berat produk, freight value) terhadap delivery status menggunakan perbandingan statistik deskriptif (mean, median) antar grup

---

## Temuan Utama

### 1. On-Time Delivery Rate (OTDR)
**OTDR Olist: 93.23%** — berada di atas threshold minimum (90%), namun masih memiliki ruang perbaikan menuju target ideal 95%. Sekitar 6.500 order teridentifikasi mengalami keterlambatan.

> **Catatan revisi.** Definisi on-time disempurnakan agar order yang sampai tepat pada tanggal estimasi dihitung sebagai *on-time* (sebelumnya keliru terhitung terlambat akibat pembulatan selisih waktu pada `.dt.days`). OTDR dikoreksi dari 91.88% menjadi 93.23%. Hasil ini diverifikasi ulang secara independen menggunakan query SQL (SQLite).

### 2. Lokasi vs Keterlambatan
Late rate tertinggi terkonsentrasi penuh di Nordeste: seluruh 6 posisi teratas diisi state Nordeste (Alagoas ~21%, Maranhão ~18%, Sergipe ~16%, Ceará ~13.5%, Piauí ~13.5%, Bahia ~12%). Alagoas mencatat late rate tertinggi, sekitar 3x lipat late rate nasional keseluruhan (~6.8%).

![Top 10 States by Late Order Rate](images/top10_state_late_rate.png)

### 3. Berat Produk & Freight Value vs Keterlambatan
Perbandingan median berat produk dan freight value antara order tepat waktu dan terlambat tidak menunjukkan perbedaan yang signifikan — sehingga kedua variabel ini **tidak terbukti sebagai faktor utama** keterlambatan secara independen.

Namun, order yang terlambat menunjukkan **freight value yang sedikit lebih tinggi** dibanding yang tepat waktu. Pola ini mengindikasikan bahwa pengiriman terlambat cenderung memiliki jarak tempuh dan kompleksitas logistik yang lebih besar — konsisten dengan temuan lokasi di atas, yang menunjukkan wilayah yang lebih jauh dari pusat distribusi memiliki late rate lebih tinggi.

![Weight vs Delivery Status](images/weight_vs_delivery_status.png)
![Freight Value vs Delivery Status](images/freight_vs_delivery_status.png)

---

## Rekomendasi

1. **Ekspansi titik distribusi.** Membuka cabang atau hub logistik di wilayah dengan late rate tinggi, khususnya Nordeste, untuk memangkas jarak dan waktu tempuh pengiriman.

2. **Evaluasi SLA dengan mitra ekspedisi.** Melakukan audit terhadap Service Level Agreement (SLA) di wilayah bermasalah — mencakup kebijakan estimasi waktu, keamanan pengemasan, serta struktur biaya pengiriman.

3. **Penyesuaian estimasi delivery.** Selain mempercepat proses pengiriman, estimasi waktu sampai ke pelanggan perlu dikalibrasi ulang khususnya di wilayah dengan keterlambatan kronis, agar ekspektasi pelanggan lebih realistis dan OTDR dapat terukur lebih akurat.

---

## Tools yang Digunakan

- **Python** — `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## 📁 Struktur Project

```
olist-logistics-analysis/
├── README.md
├── notebooks/
│   └── olist_logistics_analysis.ipynb
└── images/
    ├── top10_state_late_rate.png
    ├── weight_vs_delivery_status.png
    └── freight_vs_delivery_status.png
```
