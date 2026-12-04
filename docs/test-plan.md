# 📝 Test Plan — Perpustakaan Digital SMPN 19 Tangerang Selatan

## 1. Informasi Dokumen
| Item | Keterangan |
|------|------------|
| **Nama Proyek** | Perpustakaan Sekolah Digital SMPN 19 Tangerang Selatan |
| **URL** | https://perpustakaan-smpn19.infinityfreeapp.com/ |
| **Metode** | Black Box & White Box Testing |

---

## 2. Tujuan
Menguji fungsionalitas dan logika internal website Perpustakaan Digital SMPN 19 Tangerang Selatan untuk memastikan:
- Katalog buku tampil akurat
- Fitur pencarian berfungsi sesuai harapan
- Statistik konsisten dengan data katalog
- Tidak ada bug kritis sebelum digunakan oleh siswa

---

## 3. Ruang Lingkup

### ✅ Diuji (In Scope)
| No | Modul | Fitur | Prioritas |
|----|-------|-------|-----------|
| **A. Publik (User)** | | | |
| 1 | Halaman Utama | Statistik, Katalog Buku | High |
| 2 | Pencarian | Cari judul, pengarang, kategori | High |
| 3 | Ketersediaan | Status "Tersedia (n)" | High |
| **B. Admin** | | | |
| 4 | Autentikasi | Login, Logout, Session | Critical |
| 5 | Dashboard | Statistik, Grafik, Transaksi Terbaru | High |
| 6 | Data Buku | CRUD Buku (Tambah, Edit, Hapus) | Critical |
| 7 | Kategori | CRUD Kategori | High |
| 8 | Data Anggota | CRUD Anggota | High |
| 9 | Peminjaman | Tambah Peminjaman, Filter Status | Critical |
| 10 | Pengembalian | Proses Kembali, Hitung Denda | Critical |
| 11 | Laporan | Rekap data (jika ada) | Medium |

### ❌ Tidak Diuji (Out of Scope)
- Integrasi payment gateway (sistem denda hanya simulasi manual)
- Fitur backend yang tidak terekspos di UI (misal: cron job)
- Uji penetrasi (pentest) tingkat lanjut

---

## 4. Strategi Pengujian

### 4.1 Black Box Testing
| Teknik | Target |
|--------|--------|
| Equivalence Partitioning | Input pencarian valid/invalid |
| Boundary Value Analysis | Panjang keyword (0, 1, max) |
| Decision Table | Kombinasi filter kategori + pencarian |
| State Transition | Alur buka halaman → cari → lihat detail |

### 4.2 White Box Testing
| Teknik | Target |
|--------|--------|
| Statement Coverage | Semua baris fungsi pencarian & statistik |
| Branch Coverage | Semua cabang if/else pada handler |
| Path Coverage | Semua jalur logika render katalog |

### 4.3 White Box - Modul Admin
| Teknik | Target |
|--------|--------|
| Branch Coverage | Fungsi Login Admin (validasi password hash) |
| Path Coverage | Alur Transaksi (Pinjam → Hitung Denda → Kembali) |
| Statement Coverage | Query Database (Cek Prepared Statement / SQLi) |
| Condition Coverage | Validasi Form (Stok > 0, NIS unik) |

---

## 5. Environment Pengujian

| Komponen | Spesifikasi |
|----------|-------------|
| **OS** | Windows 11 |
| **Browser** | Chrome 120, Firefox 121, Edge |
| **Tools Black Box** | Manual, Chrome DevTools, Lighthouse |
| **Tools White Box** | Chrome DevTools (Sources), [Jest/PHPUnit — sesuai framework] |
| **Resolusi** | 1920x1080 (desktop), 375x667 (mobile) |
| **Koneksi** | Internet stabil |

---

## 6. Data Uji

| Kategori Data | Nilai |
|---------------|-------|
| Keyword valid (judul) | "Laskar Pelangi", "Bumi Manusia", "Matematika" |
| Keyword valid (pengarang) | "Andrea Hirata", "Pramoedya" |
| Keyword valid (kategori) | "Fiksi", "Sains", "Referensi" |
| Keyword tidak ada | "xyzabc", "qqqq" |
| Input kosong | "" |
| Karakter spesial | "@#$%", "<script>" |
| Case sensitivity | "LASKAR" vs "laskar" |

---

## 7. Jadwal Pengujian

| Kegiatan | Tanggal | Durasi |
|----------|---------|--------|
| Penyusunan Test Plan | 04-12-2026 | 1 hari |
| Eksekusi Black Box | 05-12-2026 | 1 hari |
| Eksekusi White Box | 06-12-2026 | 1 hari |
| Pelaporan & Finalisasi | 07-12-2026 | 1 hari |

---

## 8. Kriteria Kelulusan

| Kriteria | Target |
|----------|--------|
| Pass rate Black Box | ≥ 90% |
| Pass rate White Box | ≥ 90% |
| Bug Critical | 0 |
| Bug High | 0 (harus diperbaiki) |
| Waktu load halaman | < 3 detik |
| Statement coverage | ≥ 80% |

---

## 9. Kriteria Penghentian
Pengujian dihentikan jika:
- Semua test case sudah dieksekusi
- Semua bug Critical & High sudah diperbaiki & diverifikasi
- Waktu pengujian habis

---

## 10. Risiko & Mitigasi

| Risiko | Dampak | Mitigasi |
|--------|--------|----------|
| Website downtime | Testing terhenti | Screenshot data awal, testing di jam stabil |
| Akses source terbatas | White box terbatas | Fokus pada file inti |
| Data berubah | Test case tidak valid | Catat tanggal snapshot data |
| Environment berbeda | Bug tidak muncul | Testing di 2 browser |

---

## 11. Deliverables (Hasil Akhir)

| No | Deliverable | Lokasi |
|----|-------------|--------|
| 1 | Test Plan | `docs/test-plan.md` |
| 2 | Test Case Black Box | `docs/test-case-blackbox.md` |
| 3 | Test Case White Box | `docs/test-case-whitebox.md` |
| 4 | Bug Report | `docs/bug-report.md` |
| 5 | Test Report | `docs/test-report.md` |
| 6 | Evidence (screenshot) | `evidence/` |
| 7 | Automation script | `automation/` |
