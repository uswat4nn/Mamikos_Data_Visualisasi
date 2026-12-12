# Analisis Karakteristik dan Sebaran Harga Kos di Jabodetabek

Proyek individual UTS mata kuliah **Data Visualization**. Notebook ini membersihkan data kos dari Mamikos lalu memvisualisasikannya untuk menjawab pertanyaan bisnis seputar sebaran, harga, dan tipe kos di Jabodetabek.

| | |
|---|---|
| **Nama** | Uswatun Hasanah |
| **NIM** | 25110500030 |
| **Dataset** | Mamikos Jabodetabek Data (Kaggle) |
| **Lingkungan** | Python 3, Google Colab |

## Isi Repositori

```
.
├── UTS_Data_Visualization.ipynb   # Notebook utama (cleaning, visualisasi, interpretasi)
├── Mamikos_Jabodetabek_Data.xlsx  # Dataset mentah (2.485 baris, 17 kolom)
└── README.md
```

## Dataset

Dataset berisi iklan kos di wilayah Jakarta, Bogor, Depok, Tangerang, dan Bekasi yang terdaftar di Mamikos.

- **Ukuran mentah:** 2.485 baris × 17 kolom
- **Setelah deduplikasi:** 2.353 baris (132 baris duplikat identik dihapus)

**Kolom utama**

| Kelompok | Kolom |
|---|---|
| Identitas & lokasi | `room_name`, `owner_name`, `region`, `location`, `url` |
| Spesifikasi kamar | `room_size`, `is_electricity_included`, `tipe_kos`, `all_facilities_bs` |
| Harga | `price`, `price_before_discount_bs`, `discount_amount`, `deposit_amount_bs` |
| Reputasi & ketersediaan | `rating`, `rating_count`, `transaction_count`, `room_availability_bs` |

## Pembersihan Data

1. Menghapus baris duplikat identik.
2. Mengubah teks menjadi numerik: `price_clean`, `price_before_discount_clean`, `discount_amount_clean`, `deposit_amount_clean`, `rating_numeric`, `rating_count_clean`, `transaction_count_clean`.
3. `room_availability_clean`: teks "Kamar penuh" diubah menjadi 0; nilai kosong dibiarkan `NaN`.
4. Nilai seperti `Not found` pada rating menjadi `NaN` dan tidak diikutkan pada analisis yang membutuhkannya.
5. Merapikan kategori `region` dan menghapus kolom mentah yang sudah digantikan kolom `_clean`.

## Visualisasi

| No | Grafik | Pertanyaan yang dijawab |
|---|---|---|
| 2.1 | Bar chart | Jumlah properti per wilayah; rata-rata harga per tipe kos |
| 2.2 | Histogram | Distribusi harga sewa; distribusi rating |
| 2.3 | Scatter plot | Hubungan rating vs harga; jumlah transaksi vs harga |
| 2.4 | Boxplot | Sebaran harga per wilayah; sebaran harga per tipe kos |
| 2.5 | Donut chart | Proporsi tipe kos (Putra, Putri, Campur) |

## Temuan Utama

- **Wilayah dengan kos terbanyak:** Bekasi (253), disusul Jakarta Selatan (241) dan Depok (238).
- **Harga sewa:** rata-rata Rp1.647.507 dan median Rp1.500.000 per bulan. Mayoritas berada di rentang Rp1–2 juta, distribusinya miring ke kanan dengan beberapa kos di atas Rp10 juta.
- **Median harga per wilayah:** tertinggi Jakarta Selatan (Rp2.210.000), lalu Jakarta Barat (Rp1.957.000) dan Jakarta Pusat (Rp1.850.000); terendah Bogor (Rp1.000.000).
- **Tipe kos:** Kos Campur mendominasi (56,8%, 1.337 properti) dengan rata-rata harga tertinggi (Rp1.787.935). Kos Putri 32,3% (Rp1.538.489) dan Kos Putra 10,9% (Rp1.237.756).
- **Korelasi:** harga dengan rating (r = 0,062) dan harga dengan jumlah transaksi (r = 0,116) sama-sama sangat lemah, jadi harga tinggi tidak menjamin rating atau popularitas yang lebih tinggi.

## Rekomendasi Singkat

- **Pencari kos:** Bogor, Depok, dan Bekasi cocok untuk anggaran terbatas karena median harganya lebih rendah dari wilayah DKI Jakarta.
- **Pemilik kos:** tentukan harga berdasarkan lokasi dan fasilitas nyata, dan tingkatkan kualitas layanan, bukan sekadar mematok harga tinggi.
- **Analisis lanjutan:** tambahkan data tingkat keterisian, permintaan nyata, dan durasi iklan aktif.

## Cara Menjalankan

1. Buka `UTS_Data_Visualization.ipynb` di [Google Colab](https://colab.research.google.com/).
2. Unggah file dataset ke `/content/` dengan nama **`Mamikos Jabodetabek Data.xlsx`** (nama persis seperti di kode notebook, memakai spasi). Jika file kamu bernama `Mamikos_Jabodetabek_Data.xlsx`, ganti nilai `possible_paths` pada sel pertama.
3. Jalankan seluruh sel dari atas ke bawah (`Runtime > Run all`).

Untuk menjalankan secara lokal, pasang dependensi berikut:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

## Library

`pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl` (pembaca file Excel)

## Catatan

- Jumlah data pada tiap grafik bisa berbeda karena sebagian variabel (rating, transaksi, dll.) memiliki nilai kosong.
- Analisis ini hanya mencerminkan data yang tercatat pada dataset, bukan seluruh pasar kos di Jabodetabek.

## Sumber Data

Kaggle: *Mamikos Jabodetabek Data*. Data bersumber dari iklan publik di [mamikos.com](https://mamikos.com).
