# White-Box Testing & Security Code Audit Report
**Sistem Informasi Perpustakaan Digital — SMPN 19 Tangerang Selatan**

---

## 1. Ringkasan Eksekutif & Ruang Lingkup

| Parameter | Keterangan |
| :--- | :--- |
| **Target Sistem** | Aplikasi Web Perpustakaan Digital SMPN 19 Tangerang Selatan (PHP 8+ Strict Types & MySQL/InnoDB) |
| **Metode Pengujian** | Static Code Analysis, Control Flow Testing (Statement & Branch Coverage), Data Flow & Security Audit |
| **Cakupan File Diuji** | `config.php`, `database.sql`, `index.php`, `login.php`, `logout.php`, `admin/dashboard.php`, `admin/anggota.php`, `admin/buku.php`, `admin/kategori.php`, `admin/laporan.php` |
| **Ringkasan Hasil** | **14 Skenario Uji** (8 `PASS`, 6 `FAIL` / Temuan Code-Level: 3 Medium, 3 Low) |

---

## 2. Evaluasi Kontrol Keamanan Bawaan (Security Strengths)

Berdasarkan inspeksi statis pada lapisan inti aplikasi, sistem telah mengimplementasikan mekanisme pertahanan berikut dengan benar:
1. **Proteksi SQL Injection (`config.php:35-38`, `index.php:12-27`, `login.php:33-34`):** Seluruh kueri berparameter menggunakan PDO *prepared statements* dengan `PDO::ATTR_EMULATE_PREPARES => false`, sehingga parameter input tidak pernah digabungkan langsung ke string SQL.
2. **Kriptografi Password & Anti-Enumerasi (`database.sql:77`, `login.php:36-43`):** Password disimpan menggunakan hash `bcrypt` (`$2y$10$...`), diverifikasi melalui `password_verify()`, dan mengembalikan pesan galat generik (`"Username atau password salah."`) untuk mencegah enumerasi akun.
3. **Mitigasi Session Fixation & Logout CSRF (`login.php:38`, `logout.php:4-15`):** ID sesi diregenerasi (`session_regenerate_id(true)`) saat autentikasi berhasil, dan proses *logout* mewajibkan metode `POST` beserta token CSRF (akses `GET` hanya menampilkan halaman konfirmasi).
4. **Proteksi Cross-Site Request Forgery (`config.php:114-136`):** Seluruh aksi mutasi data (`POST`) dilindungi token acak kriptografis (`random_bytes(32)`) yang divalidasi menggunakan `hash_equals()`.
5. **Proteksi Cross-Site Scripting (`config.php:50-53`):** Seluruh output dinamis yang dirender ke DOM HTML dibungkus fungsi helper `e()` (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`).
6. **Integritas Referensial Database (`database.sql:45, 70-72`):** Relasi `peminjaman` terhadap `anggota` dan `buku` menggunakan `ON DELETE RESTRICT`, mencegah penghapusan master data yang masih memiliki riwayat transaksi.

---

## 3. Analisis Alur Kontrol & Kompleksitas Siklomatik ($V(G)$)

Perhitungan *Cyclomatic Complexity* menggunakan rumus $V(G) = E - N + 2 = P + 1$ (jumlah titik keputusan `if`, `elseif`, `&&`, `||`, ternary `? :` ditambah 1) untuk memastikan cakupan jalur logika (*branch coverage*):

| Modul | Blok Fungsi / Handler | Titik Keputusan ($P$) | Kompleksitas $V(G)$ | Jumlah Jalur Independen |
| :--- | :--- | :---: | :---: | :--- |
| `login.php` | Handler Autentikasi `POST` (Baris 12–45) | 5 | **6** | 6 jalur (Sudah login, CSRF gagal, IP terblokir, User/Pass valid, Password salah, User tidak ditemukan) |
| `logout.php` | Handler Terminasi Sesi (Baris 4–14) | 2 | **3** | 3 jalur (`POST` valid, `GET` belum login, `GET` konfirmasi logout) |
| `admin/buku.php` | CRUD Simpan & Hapus Buku (Baris 11–68) | 11 | **12** | 12 jalur (Validasi kosong, Insert kode manual/otomatis, Update stok valid/kurang dari dipinjam, Hapus, `PDOException 23000`) |
| `admin/anggota.php` | CRUD Simpan & Hapus Anggota (Baris 8–38) | 8 | **9** | 9 jalur (Validasi wajib, Insert, Update, Hapus, Konflik FK/NIS duplikat) |
| `admin/laporan.php` | Filter Periode & Export CSV (Baris 5–31) | 4 | **5** | 5 jalur (Tanggal valid/invalid, Export CSV vs Render HTML, Data kosong vs terisi) |

---

## 4. Matriks Test Case White-Box

| ID | Modul & Baris | Jalur Logika / Branch | Input Uji | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **WB-01** | `login.php:33-39` | Autentikasi kredensial valid + regenerasi sesi | `username=[disamarkan`, `password=[disamarkan]` | Sesi dibuat, ID sesi berubah, redirect ke `admin/dashboard.php` | Berhasil login dan meregenerasi `PHPSESSID` | **PASS** |
| **WB-02** | `login.php:33-35` | Uji SQL Injection pada parameter `username` | `username="' OR '1'='1"`, `password="x"` | Query terparameter menolak payload, mencatat attempt | Payload diperlakukan sebagai literal string; login ditolak | **PASS** |
| **WB-03** | `login.php:27-32` | Rate-limiting login setelah 5x gagal dari IP yang sama | 6x percobaan password salah berturut-turut | Percobaan ke-6 diblokir selama 15 menit | Terblokir via `login_attempts`, namun terikat IP saja (lihat `FINDING-04`) | **FAIL** |
| **WB-04** | `logout.php:4-14` | Akses langsung `logout.php` via metode `GET` | Buka URL `/logout.php` saat sesi aktif | Tidak langsung menghapus sesi; tampilkan konfirmasi `POST` | Menampilkan halaman konfirmasi dengan token CSRF | **PASS** |
| **WB-05** | `index.php:12-16` | Pencarian katalog & uji Reflected XSS pada parameter `q` | `?q=<script>alert(1)</script>` | Input di-encode sebagai teks biasa di halaman | Di-escape oleh `e($q)` pada `<input>` dan label hasil | **PASS** |
| **WB-06** | `admin/anggota.php:4-39` | Akses endpoint admin tanpa sesi login (`Broken Access Control`) | Request langsung ke `/admin/anggota.php` | Ditolak oleh `require_login()` dan diarahkan ke `login.php` | Redirect segera dengan `exit` di `config.php:63` | **PASS** |
| **WB-07** | `admin/anggota.php:12-26` | Input NIS atau Kelas melebihi batas panjang kolom SQL | `nis` = 25 digit karakter | Validasi aplikasi menolak sebelum menyentuh DB | Tidak ada cek `mb_strlen()`, memicu `PDOException` umum (lihat `FINDING-05`) | **FAIL** |
| **WB-08** | `admin/buku.php:31-35` | Update stok buku lebih kecil dari jumlah sedang dipinjam | Buku dipinjam 2, diubah `jumlah = 1` | Sistem menolak perubahan dengan pesan peringatan | Diblokir oleh kondisi `if ($jumlah < $dipinjam)` | **PASS** |
| **WB-09** | `admin/buku.php:27-48` | Konkurensi update stok buku & auto-generate kode (`BKxxxx`) | Dua request paralel saat edit stok / tambah buku baru | Operasi atomik menggunakan transaksi DB (`FOR UPDATE`) | Tidak menggunakan `beginTransaction()`, berisiko *race condition* (lihat `FINDING-02`) | **FAIL** |
| **WB-10** | `admin/buku.php:18` | Input tahun terbit di luar rentang valid tipe `YEAR` MySQL | `POST tahun = 1850` (bypass atribut `min` HTML) | Ditolak validasi server-side dengan pesan informatif | Lolos ke SQL dan gagal dengan error generik DB (lihat `FINDING-05`) | **FAIL** |
| **WB-11** | `admin/kategori.php:24` | Penghapusan kategori yang masih direferensikan tabel `buku` | Hapus kategori aktif | Kategori terhapus, `kategori_id` buku menjadi `NULL` | Sesuai perilaku `ON DELETE SET NULL` di `database.sql:45` | **PASS** |
| **WB-12** | `admin/laporan.php:7-12` | Input parameter tanggal non-kalender atau terbalik | `?dari=2026-02-31&sampai=2026-01-01` | Tanggal tidak valid dinormalisasi & rentang terbalik diperingatkan | Lolos regex `\d{4}-\d{2}-\d{2}` tanpa `checkdate()` (lihat `FINDING-06`) | **FAIL** |
| **WB-13** | `admin/laporan.php:21-31` | Export CSV dengan data nama/judul diawali karakter formula | `judul = "=cmd|'/C calc'!A0"` lalu klik Export CSV | Karakter berbahaya dinetralkan sebelum ditulis ke CSV | Ditulis mentah oleh `fputcsv()`, rentan CSV Injection (lihat `FINDING-01`) | **FAIL** |
| **WB-14** | `config.php:4-6` | Inspeksi atribut keamanan cookie sesi (`PHPSESSID`) | Inisialisasi sesi pada `session_start()` | Flag `httponly`, `samesite=Lax`, dan `secure` aktif | Menggunakan konfigurasi default `php.ini` tanpa hardening (lihat `FINDING-03`) | **FAIL** |

---

## 5. Temuan Bug & Celah Keamanan (Code-Level Findings)

### [FINDING-01] Potensi CSV / Spreadsheet Formula Injection pada Fitur Export Laporan
* **Severity:** Medium
* **Lokasi:** `admin/laporan.php` (Baris `21–30`)
* **Potongan Kode Bermasalah:**
  ```php
  foreach ($data as$r) {
      fputcsv($out, [$r['kode'],$r['nis'], $r['anggota'],$r['kelas'], $r['judul'],$r['tgl_pinjam'], $r['tgl_jatuh_tempo'],$r['tgl_kembali'], $r['status'],$r['denda']]);
  }
