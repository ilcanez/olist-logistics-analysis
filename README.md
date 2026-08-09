# 📦 Olist Logistics & Delivery Performance Analysis

Analisis On-Time Delivery Rate (OTDR) dan identifikasi faktor penyebab keterlambatan pengiriman pada platform e-commerce Olist (Brasil), mulai dari level nasional, wilayah, hingga kategori produk di wilayah paling bermasalah.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightgrey)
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
- [Keterbatasan & Langkah Lanjutan](#keterbatasan--langkah-lanjutan)
- [Tools](#tools-yang-digunakan)

---

## Latar Belakang

Analisis ini dilakukan untuk mengidentifikasi On-Time Delivery Rate (OTDR) pengiriman pada platform Olist, menelusuri wilayah dengan tingkat keterlambatan tertinggi, dan menelusuri lebih jauh **kategori produk spesifik** di wilayah tersebut yang paling berkontribusi terhadap keterlambatan. Analisis juga menguji apakah berat produk dan freight value berhubungan dengan keterlambatan.

Dataset yang digunakan berasal dari Kaggle dengan judul *Brazilian E-Commerce Public Dataset by Olist*, terdiri dari 9 dataset terpisah. Salah satunya adalah dataset `orders` dengan sekitar 99.000 baris data dan 8 kolom terkait status dan timeline pengiriman.

Keterlambatan pengiriman merupakan faktor krusial bagi platform e-commerce karena OTDR yang rendah berpotensi menurunkan kepuasan dan retensi pelanggan. Analisis ini menggunakan threshold OTDR sebesar **90%** (mengacu pada standar minimum Amazon Seller-Fulfilled) sebagai benchmark evaluasi.

---

## Pertanyaan Bisnis

1. Berapa persentase On-Time Delivery Rate (OTDR) Olist secara keseluruhan?
2. Wilayah mana yang memiliki tingkat keterlambatan tertinggi?
3. **Di wilayah paling bermasalah, kategori produk apa yang paling sering telat, dan apakah polanya konsisten dengan hipotesis berat/ukuran produk?**
4. Apakah berat produk dan freight value berhubungan dengan keterlambatan secara umum?

---

## Dataset

**Brazilian E-Commerce Public Dataset by Olist**
Sumber: [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| Dataset | Keterangan |
|---|---|
| `olist_orders_dataset.csv` | Status dan timeline pengiriman |
| `olist_customers_dataset.csv` | Informasi lokasi pelanggan |
| `olist_order_items_dataset.csv` | Detail item per order, harga, freight value |
| `olist_products_dataset.csv` | Atribut produk (berat, dimensi, kategori) |

---

## Metodologi

1. **Load & eksplorasi data**: pengecekan struktur, tipe data, dan missing values.
2. **Filtering**: data dibatasi hanya pada order berstatus `delivered`. 8 order dikeluarkan karena berstatus `delivered` tapi tanpa `order_delivered_customer_date`, sehingga status keterlambatannya tidak bisa ditentukan.
3. **Feature engineering**: penambahan kolom `delay_days` dan `is_late` sebagai indikator biner keterlambatan.
4. **Data integration**: merge `orders`, `customers`, `items`, `products` via `order_id` dan `customer_id`, dieksekusi lewat SQL (SQLite) untuk verifikasi independen dari hasil pandas.
5. **Analisis bertingkat (drill-down)**: OTDR dihitung di tiga level, yaitu nasional, per state, kemudian per kategori produk di dalam wilayah dengan late rate tertinggi (Nordeste), dengan ambang minimal 30 item per kategori agar persentase tidak bias oleh sample kecil.
6. **Perbandingan antar grup**: median berat produk dan freight value dibandingkan antara order tepat waktu vs terlambat.

---

## Temuan Utama

### 1. On-Time Delivery Rate (OTDR) Nasional
**OTDR Olist: 93.23%**, di atas threshold minimum (90%) namun masih di bawah target ideal 95%. Sekitar 6.500 order teridentifikasi terlambat.

> **Catatan revisi.** Definisi *on-time* disempurnakan agar order yang sampai tepat pada tanggal estimasi dihitung sebagai on-time (sebelumnya keliru terhitung terlambat akibat pembulatan selisih waktu pada `.dt.days`). OTDR dikoreksi dari 91.88% menjadi 93.23%, dan diverifikasi ulang secara independen menggunakan query SQL (SQLite); hasil pandas dan SQL konsisten.

### 2. Wilayah dengan Late Rate Tertinggi
Late rate tertinggi terkonsentrasi penuh di region Nordeste: seluruh 6 posisi teratas diisi state Nordeste (Alagoas sekitar 21%, Maranhão sekitar 18%, Sergipe sekitar 16%, Ceará sekitar 13.5%, Piauí sekitar 13.5%, Bahia sekitar 12%). Alagoas mencatat late rate sekitar 3x lipat dari late rate nasional (sekitar 6.8%).

![Top 10 States by Late Order Rate](images/top10_state_late_rate.png)

### 3. Drill-Down: Kategori Produk Paling Bermasalah di Nordeste
Menelusuri lebih jauh ke dalam region Nordeste (state AL, MA, SE, PI, CE, RR), kategori produk dengan late rate tertinggi adalah:

| Kategori | Late Rate |
|---|---|
| ferramentas_jardim (alat berkebun) | 24.3% |
| moveis_escritorio (furnitur kantor) | 22.9% |
| utilidades_domesticas (perkakas rumah tangga) | 20.3% |
| beleza_saude (kecantikan & kesehatan) | masuk 4 besar, barang kecil |

Tiga dari empat kategori teratas adalah barang berukuran besar/berat (furnitur, alat kebun, perkakas rumah tangga), mengindikasikan produk besar cenderung lebih sering telat di wilayah yang sudah jauh dari pusat distribusi. Pengecualian pada beleza_saude (barang kecil) menunjukkan berat/ukuran bukan satu-satunya faktor yang bermain di sini.

### 4. Berat Produk & Freight Value vs Keterlambatan (Level Nasional)
Pada level nasional (semua order, semua wilayah), median berat produk dan freight value antara order tepat waktu vs terlambat tidak menunjukkan perbedaan yang mencolok, sehingga kedua variabel ini tidak terlihat sebagai faktor dominan secara independen di seluruh populasi order.

Namun order yang terlambat menunjukkan freight value yang sedikit lebih tinggi, konsisten dengan pola geografis: pengiriman ke wilayah yang lebih jauh cenderung membawa ongkos kirim lebih besar sekaligus risiko telat lebih tinggi.

![Weight vs Delivery Status](images/distribution_weight_late.png)
![Freight Value vs Delivery Status](images/distribution_freight_value_late.png)

> **Catatan penting, rekonsiliasi temuan #3 dan #4.** Pada level nasional (seluruh wilayah digabung), berat produk tidak terlihat berbeda mencolok antara order tepat waktu dan terlambat. Tapi begitu difokuskan ke Nordeste saja (temuan #3), kategori barang besar/berat justru mendominasi late rate tertinggi. Artinya efek berat produk kemungkinan tidak berdiri sendiri secara nasional, melainkan muncul ketika berinteraksi dengan wilayah yang sudah bermasalah secara logistik. Ini bukan kontradiksi, tapi indikasi bahwa berat produk adalah faktor yang memperparah masalah regional, bukan penyebab utama yang berdiri sendiri. Ini perlu diuji lebih lanjut (lihat bagian Keterbatasan).

---

## Rekomendasi

1. **Prioritaskan perbaikan logistik di Nordeste, khususnya untuk kategori barang besar.** Alih-alih ekspansi hub secara merata, mulai dari kategori dengan late rate tertinggi (ferramentas_jardim, moveis_escritorio, utilidades_domesticas) di 6 state Nordeste. Ini adalah irisan wilayah dan kategori dengan risiko keterlambatan tertinggi (20 sampai 24%, hampir 3 sampai 4x late rate nasional).
2. **Audit SLA mitra ekspedisi khusus untuk barang besar/berat di rute Nordeste**, mencakup kapasitas armada untuk barang besar, bukan SLA umum untuk semua kategori.
3. **Kalibrasi ulang estimasi delivery per kombinasi wilayah dan kategori**, bukan estimasi generik nasional, khususnya untuk kombinasi yang sudah teridentifikasi berisiko tinggi di atas, agar ekspektasi pelanggan lebih realistis.

---

## Keterbatasan & Langkah Lanjutan

- Perbandingan berat/freight value saat ini menggunakan statistik deskriptif (median antar grup), bukan uji signifikansi formal. Langkah lanjutan: uji Mann-Whitney U (karena distribusi kemungkinan skewed) untuk memvalidasi apakah selisih median tersebut signifikan secara statistik, dan uji interaksi wilayah dan berat produk untuk mengonfirmasi catatan rekonsiliasi pada temuan #4.
- Analisis belum menghitung estimasi dampak finansial/operasional dari rekomendasi, seperti proyeksi penurunan late rate atau biaya per opsi rekomendasi. Ini akan ditambahkan pada iterasi berikutnya.

---

## Tools yang Digunakan

- **Python**: `pandas`, `numpy`, `matplotlib`, `seaborn`
- **SQL**: SQLite, untuk verifikasi independen dan drill-down multi-tabel

---

## 📁 Struktur Project
```
olist-logistics-analysis/
├── README.md
├── sql/
│   └── olist_delivery_analysis_sql.ipynb
└── images/
    ├── top10_state_late_rate.png
    ├── distribution_weight_late.png
    └── distribution_freight_value_late.png
```
