# Dicoding ML Submissions

Kumpulan submission akhir dari kelas Machine Learning dan Deep Learning di Dicoding,
dikerjakan secara individu sebagai bagian dari Studi Independen (Coding Camp 2026) dan
pembelajaran mandiri. Penulis: Muflichatur Rofiah, mahasiswa Informatika UPN "Veteran" Jawa Timur.

## Isi

| Folder | Topik | Ringkasan |
|--------|-------|-----------|
| `01-bmlp-klasifikasi-clustering` | Machine Learning untuk Pemula | Notebook clustering (dengan PCA) dan klasifikasi dari hasil clustering |
| `02-analisis-sentimen` | NLP | Scraping ulasan aplikasi kecantikan di Google Play Store, lalu analisis sentimen |
| `03-deep-learning-klasifikasi-gambar` | Computer Vision | Klasifikasi gambar dengan CNN pada dataset Animals-10 (Kaggle), split 70/15/15 |
| `04-deep-learning-mahir-time-series` | Time Series | Multivariate multi-horizon forecasting harga Bitcoin dari data kripto per jam (2017-2023) |

## Hasil

> Isi tabel ini dengan angka dari notebook masing-masing.

| Proyek | Metrik utama | Nilai |
|--------|--------------|-------|
| Klasifikasi (BMLP) | | |
| Analisis sentimen | | |
| Klasifikasi gambar (Animals-10) | Akurasi data uji | |
| Forecasting Bitcoin | | |

## Cara menjalankan

Semua notebook dibuat di Google Colab. Cara paling mudah:

1. Buka notebook di Colab (File, Upload notebook).
2. Jalankan sel dari atas ke bawah.
3. Notebook klasifikasi gambar mengunduh dataset dari Kaggle, jadi butuh `kaggle.json`
   milikmu sendiri. Jangan pernah menaruh file itu di repo.

## Data

- `02-analisis-sentimen/data/dataset_ulasan.csv`: ulasan publik hasil scraping dari Google Play Store
  (kolom: review, rating, aplikasi). Dipakai untuk keperluan belajar.
- Dataset lain (Animals-10, data kripto per jam, data BMLP) tidak disertakan karena ukurannya besar
  atau berasal dari sumber lain. Lihat tautan sumber di tiap notebook.

## Catatan

Repo ini adalah arsip belajar. Notebook mengikuti ketentuan submission Dicoding, sehingga
struktur sel mengikuti template kelasnya.
