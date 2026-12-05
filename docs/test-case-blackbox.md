# 🔲 Laporan Test Case Black Box
**Website:** Perpustakaan Digital SMPN 19 Tangerang Selatan  
**Metode:** Manual Black Box Testing  
**Environment:** Windows 11, Google Chrome

---

## 1. Modul: Halaman Publik (User)

| ID | Skenario | Tindakan / Input | Expected Result | Actual Result | Status | Evidence |
|----|----------|------------------|-----------------|---------------|--------|----------|
| BB-01 | Tampilan Halaman Utama | Buka URL website | Statistik (10 Buku, 55 Eksemplar, 7 Kategori, 7 Anggota) dan Katalog tampil | Sesuai harapan | ✅ PASS | ![Halaman Utama](../evidence/blackbox/Halaman%20Utama.jpeg) |
| BB-02 | Pencarian Buku Valid | Ketik "Laskar" | Menampilkan 1 buku (Laskar Pelangi) | Sesuai harapan | ✅ PASS | ![Pencarian Buku](../evidence/blackbox/Pencarian%20Buku.jpeg)
| BB-03 | Pencarian Tidak Ditemukan | Ketik "xyzabc" | Menampilkan pesan "Buku tidak ditemukan" | Sesuai harapan | ✅ PASS | ![Pencarian Tidak Ditemukan](../evidence/blackbox/Pencarian%20Tidak%20Ditemukan.jpeg)
| BB-04 | Validasi Total Stok | Jumlahkan "Tersedia" di 10 buku | Total = 55 (sesuai statistik) | **Total = 55** | ✅ PASS | (../evidence/blackbox/katalog-publik.png) |

---

## 2. Modul: Admin - Autentikasi & Dashboard

| ID | Skenario | Tindakan / Input | Expected Result | Actual Result | Status | Evidence |
|----|----------|------------------|-----------------|---------------|--------|----------|
| BB-05 | Login Admin Valid | Masukkan username & password benar | Masuk ke halaman Dashboard Admin | Sesuai harapan | ✅ PASS | ![Login Admin](../evidence/blackbox/Login%20Admin.jpeg) |
| BB-06 | Akses Paksa (Bypass) | Buka `/admin/dashboard.php` tanpa login | Redirect ke halaman Login | Sesuai harapan | ✅ PASS | ![Login Salah](../evidence/blackbox/Login%20Salah.jpeg) |
| BB-07 | Tampilan Dashboard | Buka menu Dashboard | Menampilkan Statistik, Grafik Peminjaman 6 Bulan, Buku Terpopuler, dan Transaksi Terbaru | Sesuai harapan | ✅ PASS | ![Dashboard Admin](../evidence/blackbox/Dashboard%20Admin.jpeg) |

---

## 3. Modul: Admin - Data Buku

| ID | Skenario | Tindakan / Input | Expected Result | Actual Result | Status | Evidence |
|----|----------|------------------|-----------------|---------------|--------|----------|
| BB-08 | Tampilan Data Buku | Buka menu Data Buku | Menampilkan tabel buku (Kode, Judul, Kategori, Rak, Stok) | Sesuai harapan | ✅ PASS | !https://github.com/Brountosaurus/Testing-QA-Kelompok-9/blob/cbb2e5ff9edb187830d6a1a1164f0a0bfed96d35/evidence/blackbox/data%20buku.png|
| BB-09 | Tambah Buku Baru | Klik "+ Tambah Buku", isi form, klik Simpan | Buku baru masuk ke tabel, notifikasi sukses | Sesuai harapan | ✅ PASS | https://github.com/Brountosaurus/Testing-QA-Kelompok-9/blob/cbb2e5ff9edb187830d6a1a1164f0a0bfed96d35/evidence/blackbox/tambah%20buku.png |
| BB-10 | Validasi Form Kosong | Klik "+ Tambah Buku", biarkan kosong, klik Simpan | Muncul pesan error "Field wajib diisi" | Sesuai harapan | ✅ PASS | ![Form Kosong](../evidence/blackbox/Form%20Kosong.jpeg)|
| BB-11 | Edit Data Buku | Klik icon Edit, ubah stok, klik Simpan | Data di tabel berubah | Sesuai harapan | ✅ PASS | ![Edit Buku](../evidence/blackbox/Edit%20Buku.jpeg) |
| BB-12 | Hapus Data Buku | Klik icon Hapus (Trash) | Muncul konfirmasi, data hilang dari tabel | Sesuai harapan | ✅ PASS | ![Hapus Buku](../evidence/blackbox/Hapus%20Buku.jpeg)|
| BB-13 | Pencarian Data Buku | Ketik "Sains" di kolom search admin | Hanya buku Sains yang muncul | Sesuai harapan | ✅ PASS | ![Pencarian Buku](../evidence/blackbox/Pencarian%20Buku.jpeg) |

---

## 4. Modul: Admin - Kategori

| ID | Skenario | Tindakan / Input | Expected Result | Actual Result | Status | Evidence |
|----|----------|------------------|-----------------|---------------|--------|----------|
| BB-14 | Tampilan Kategori | Buka menu Kategori | Menampilkan daftar 7 kategori beserta jumlah judul | Sesuai harapan | ✅ PASS | ![Kategori](../evidence/blackbox/Kategori.jpeg) |
| BB-15 | Tambah Kategori | Klik "+ Tambah Kategori", isi nama, Simpan | Kategori baru muncul di daftar | Sesuai harapan | ✅ PASS | ![Tambah Kategori](../evidence/blackbox/Tambah%20Kategori.jpeg) |

---

## 5. Modul: Admin - Data Anggota

| ID | Skenario | Tindakan / Input | Expected Result | Actual Result | Status | Evidence |
|----|----------|------------------|-----------------|---------------|--------|----------|
| BB-16 | Tampilan Data Anggota | Buka menu Data Anggota | Menampilkan 7 data anggota (NIS, Kelas, Telp, Status) | Sesuai harapan | ✅ PASS | ![Data Anggota](../evidence/blackbox/Data%20Anggota.jpeg) |
| BB-17 | Tambah Anggota | Klik "+ Tambah Anggota", isi form, Simpan | Anggota baru masuk ke tabel | Sesuai harapan | ✅ PASS | ![Tambah Anggota](../evidence/blackbox/Tambah%20Anggota.jpeg) |

---

## 6. Modul: Admin - Peminjaman & Pengembalian

| ID | Skenario | Tindakan / Input | Expected Result | Actual Result | Status | Evidence |
|----|----------|------------------|-----------------|---------------|--------|----------|
| BB-18 | Tampilan Peminjaman | Buka menu Peminjaman | Menampilkan daftar transaksi, filter (Dipinjam, Terlambat, Dikembalikan) | Sesuai harapan | ✅ PASS | ![Peminjaman](../evidence/blackbox/peminjaman.png) |
| BB-19 | Tambah Peminjaman Baru | Klik "+ Peminjaman Baru", pilih Anggota & Buku, Simpan | Transaksi baru muncul, status "Dipinjam", stok buku berkurang | Sesuai harapan | ✅ PASS | *(Lampirkan screenshot)* |
| BB-20 | Proses Pengembalian (Telat) | Klik "Kembalikan" pada buku yang terlambat 3 hari | Status "Dikembalikan", muncul perhitungan Denda Rp 3.000 | Sesuai harapan | ✅ PASS | ![Kembali Denda](../evidence/blackbox/kembali-denda.png) |

---

## 🐛 Ringkasan Bug Ditemukan

| ID | Modul | Judul Bug | Severity | Status |
|----|-------|-----------|----------|--------|
-
---
*Catatan: Tanda `*(Lampirkan screenshot)*` berarti Anda perlu mengambil gambar saat melakukan testing manual, lalu upload ke folder `evidence/blackbox/` dan ganti teks tersebut dengan format `![Nama](../evidence/blackbox/nama-file.png)`.*
