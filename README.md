# Laporan Pengujian Perangkat Lunak: Perpustakaan Digital SMPN 19 Tangerang Selatan

Proyek pengujian untuk tugas mata kuliah **Testing dan QA**, Universitas Pamulang, Teknik Informatika, Semester 7. Dokumentasi mengacu pada struktur **ISO/IEC/IEEE 29119-3:2021**, dengan teknik perancangan uji dari **29119-4:2021**.

## Informasi Proyek

| Item | Keterangan |
| --- | --- |
| Objek uji | Website Perpustakaan Sekolah Digital SMPN 19 Tangerang Selatan |
| URL | https://perpustakaan-smpn19.infinityfreeapp.com/ |
| Pendekatan | Black-box (manual) dan white-box (analisis kode dan skrip uji) |
| Dosen pengampu | - |
| Kelompok | Kelompok 9 |

## Tim

| Nama | NIM | Peran |
| --- | --- | --- |
| Sheril Lestari | 231011400502 | - |
| Wildan Az Zikri Taufik | 231011403588 | - |
| Yoga Zahrudin | 221011403059 | - |
| Zikri Maulana | 231011401727 | - |

## Izin dan Etika Pengujian

| Item | Status |
| --- | --- |
| Izin pengujian dari pemilik web | Diberikan 03-12-2026 melalui WhatsApp. |
| Izin akses source code | - |
| Pengujian pada web live | Hanya uji fungsional lewat tampilan web. Data uji diberi awalan `TEST-` dan dibersihkan setelahnya. |
| Pengujian keamanan | Hanya pada salinan lokal (XAMPP). Tidak ada uji beban atau penetration test pada web live. |
| Kredensial | Tidak ada password atau berkas konfigurasi yang diunggah ke repo ini. |

## Deskripsi Objek Pengujian

Perpustakaan Digital SMPN 19 Tangerang Selatan adalah website katalog perpustakaan sekolah.

**Sisi pengunjung (tanpa login)**
- Statistik perpustakaan (judul, eksemplar, kategori, anggota aktif)
- Pencarian buku dan katalog
- Detail buku: kode, penerbit, tahun, kategori, lokasi rak

**Sisi petugas/admin (perlu login)**
- Login dan logout
- Dashboard statistik
- Pengelolaan data buku, kategori, dan anggota
- Peminjaman, pengembalian, dan perhitungan denda

Pembagian hak akses ada di folder `Matriks dan use case`.

## Tujuan Pengujian

1. Memastikan fungsi utama berjalan sesuai harapan dari sudut pandang pengguna (black-box).
2. Memeriksa logika dan keamanan kode pada modul inti (white-box).
3. Mencatat setiap temuan sebagai laporan bug yang dapat ditindaklanjuti.
4. Menyusun dokumentasi pengujian sesuai ISO/IEC/IEEE 29119-3:2021 dengan tailoring yang dijelaskan alasannya.

## Status Pengerjaan

*Terakhir diperbarui:* 12 Desember

| Bagian | Status |
| --- | --- |
| Test Plan | Ada, sedang direvisi ke versi 0.2 |
| Black-box | 42 kasus dirancang. 20 sudah dijalankan (semua lulus). 22 kasus tambahan menunggu eksekusi. |
| White-box | 14 skenario dijalankan, 6 temuan dicatat. - |
| Laporan bug | - |
| Dokumen standar | 8 dari 15 dokumen dipakai (lihat bagian tailoring). Sedang dilengkapi. |
| Konsultasi QA profesional | **Belum dilaksanakan.** |
| Laporan penyelesaian | Belum dimulai (dikerjakan setelah semua pengujian selesai) |


## Dokumen Standar yang Dipakai (Tailoring)

Standar 29119-3 membolehkan penyesuaian dokumen sesuai kebutuhan. Untuk objek sekecil ini, kelompok memakai 8 dari 15 dokumen.

| Keputusan | Dokumen | Alasan singkat |
| --- | --- | --- |
| Dipakai | 3 Rencana Pengujian, 4 Laporan Status, 5 Laporan Penyelesaian, 6 Model Uji, 7 Kasus Uji, 13 Hasil Uji, 14 Catatan Eksekusi, 15 Laporan Insiden | Inti perencanaan, pelaksanaan, dan pelaporan |
| Digabung | 9 Data Uji, 10 Lingkungan Uji, 11 dan 12 Kesiapan Data/Lingkungan | Proyek kecil, dicatat di Test Plan dan Catatan Eksekusi |
| Dilewati | 1 Kebijakan Pengujian, 2 Praktik Organisasi, 8 Prosedur Uji | Level organisasi, atau kasus uji sudah berdiri sendiri |

Alasan lengkap ada di bagian 0.4 dokumen induk.

## Cara Menjalankan Uji White-Box

-

## Catatan

- Pengujian black-box dilakukan manual, di Windows 11 dengan Google Chrome.
- Pengujian fitur admin memerlukan akun uji dari pemilik. Kredensial tidak disimpan di repo.
- Setiap perubahan dokumen dan hasil uji dicatat melalui commit dengan pesan yang menjelaskan kegiatan yang dikerjakan pada hari itu.
- Firefox dan Edge pada rencana awal tidak dijalankan. Hal ini dicatat sebagai penyimpangan di Test Plan.

## Acuan

- ISO/IEC/IEEE 29119-1:2021, Konsep dasar pengujian perangkat lunak
- ISO/IEC/IEEE 29119-2:2021, Proses pengujian perangkat lunak
- ISO/IEC/IEEE 29119-3:2021, Dokumentasi pengujian perangkat lunak
- ISO/IEC/IEEE 29119-4:2021, Teknik pengujian perangkat lunak
