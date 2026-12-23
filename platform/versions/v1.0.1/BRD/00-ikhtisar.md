> Versi: v1.0.1 | Status: draft | Menggantikan: bagian yang disebut di bawah dari v1.0.0 `BRD/00-ikhtisar.md`

# BRD 00 — Ikhtisar Titeny

Kategori: **AI Insight Platform**

## Core bisnis

Titeny adalah platform AI yang mengubah data menjadi wawasan dan prediksi untuk dipakai kelima divisi lain: Lumbung, TitipO, Pasaree, Pawonee, dan Pedaree.

## Masalah yang diselesaikan

Setiap divisi menghasilkan data, tetapi keputusan harian seperti kapan menjual dan berapa stok besok masih mengandalkan perkiraan.

## Pengguna

| Pengguna | Manfaat |
|---|---|
| Lima divisi ChefGenie | memakai prediksi untuk keputusan operasional dan produk |
| Petani dan vendor | tahu kapan menjual atau menahan, dan berapa stok untuk besok |
| CEO dan operasional | melihat surplus, defisit, dan margin |
| Analis | memeriksa prediksi sebelum tayang |

## Kebutuhan bisnis inti

- CB-001 Titeny wajib mengubah data divisi menjadi wawasan dan prediksi yang bisa ditindaklanjuti.
- CB-002 Titeny wajib dirancang untuk melayani kelima divisi lain, bukan hanya divisi yang datanya sudah masuk.
- CB-003 Akurasi setiap prediksi wajib diukur dan ditampilkan.
- CB-004 Titeny hanya membaca data divisi dan tidak pernah menulis ke basis data divisi lain.

Kode `CB` (core bisnis) dipakai agar tidak bentrok dengan nomor `BR` di v1.0.0.

## Batas fase MVP

- Data masuk dari Lumbung, TitipO, dan Pasaree lewat 11 event terkunci.
- Harga 12 komoditas di 8 pasar, panen 6 komoditas di 5 kabupaten, dan permintaan H+7/H+30.

Data dan insight untuk Pawonee dan Pedaree termasuk core bisnis, tetapi belum masuk MVP. Penambahannya butuh event baru dengan bump versi dan masa dual-read 30 hari (KONTEKS §9).

## Sumber pendapatan

Belum ditetapkan di dokumen mana pun.

## Hubungan dengan divisi lain

- Lumbung, TitipO, dan Pasaree adalah sumber data sekaligus pemakai insight pada MVP.
- Pawonee dan Pedaree adalah pemakai yang direncanakan; belum ada jalur datanya.

Titeny tetap punya core bisnis sendiri. Hubungan antar-divisi memperkuat layanannya, bukan menggantikannya.

## Belum diputuskan

- Model pendapatan Titeny belum ada.
- Event untuk Pawonee dan Pedaree belum dirancang.

## Yang tetap berlaku dari v1.0.0

Semua nomor `BR`, angka, metrik, dan aturan autentikasi v1.0.0 tetap berlaku sebagai batas MVP. Dokumen ini hanya menggantikan cara menjelaskan core bisnis dan penggunanya di bagian Konteks.
