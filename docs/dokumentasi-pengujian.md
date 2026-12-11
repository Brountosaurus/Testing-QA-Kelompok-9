# 0. INFORMASI UMUM

## 0.1 Informasi proyek dan dokumen

| Informasi | Isi |
| --- | --- |
| Proyek | Pengujian Perpustakaan Digital SMPN 19 Tangerang Selatan |
| Objek uji | Web https://perpustakaan-smpn19.infinityfreeapp.com/ dan source code PHP (white-box) |
| Repo | https://github.com/Brountosaurus/Testing-QA-Kelompok-9 |
| Organisasi penerbit | Kelompok 9, Universitas Pamulang, Teknik Infromatika, mata kuliah Testing dan QA |
| Penyetuju | - |
| Status dokumen | Draf |
| Izin pengujian | Diberikan pemilik pada 03-12-2026 melalui WhatsApp. - |
| Izin source code | 05/12/2026 diberikan melalui whatsapp. |
| Rujukan | ISO/IEC/IEEE 29119-1, -2, -3, -4:2021 · Matriks hak akses dan use case diagram (`Matriks dan use case/`) · `white_box_report.md` · `laporan harian kelompok/laporan.txt` |

### Tim

| Nama | NIM | Peran |
| --- | --- | --- |
| Sheril Lestari | 231011400502 | - |
| Wildan Az Zikri Taufik | 231011403588 | - |
| Yoga Zahrudin | - | - |
| Zikri Maulana | - | - |


## 0.2 Nomor dokumen

| No | Dokumen | Nomor | Lokasi usulan di repo |
| --- | --- | --- | --- |
| 3 | Rencana Pengujian | RP-PERPUS19-001 | `01-test-plan/` |
| 6 | Spesifikasi Model Uji | MU-PERPUS19-001 | `02-test-design/` |
| 7 | Spesifikasi Kasus Uji | KU-PERPUS19-BB-001 (black-box), KU-PERPUS19-WB-001 (white-box) | `02-test-design/` |
| 13 | Hasil Aktual dan Hasil Uji | HU-PERPUS19-001 | `03-execution/` |
| 14 | Catatan Eksekusi Uji | CE-PERPUS19-001 | `03-execution/` |
| 15 | Laporan Insiden | BUG-001 dst. (satu file per bug) | `04-incident-reports/` |
| 4 | Laporan Status | LS-PERPUS19-001 dst. (mingguan) | `05-status-reports/` |
| 5 | Laporan Penyelesaian | LP-PERPUS19-001 | `06-completion-report/` |

## 0.3 Aturan penomoran objek

| Objek | Format | Contoh |
| --- | --- | --- |
| Model uji | `MU-xxx` | MU-003 |
| Butir cakupan | `BC-xxx` | BC-012 |
| Kasus uji black-box | `TC-xxx` | TC-021 |
| Kasus uji white-box | `WB-xx` | WB-13 |
| Bug | `BUG-xxx` | BUG-001 |
| Catatan eksekusi | `CE-xxx` | CE-004 |
| Kolom *Linked Test Case* di bug | Isi `TC-xxx` atau `WB-xx` | BUG-001 → WB-13 |

## 0.4 Tailoring: 15 dokumen standar, mana yang dipakai

Standar membolehkan penyesuaian (tailoring), asalkan keputusannya dicatat beserta alasannya. Ini catatannya.

| No | Dokumen standar | Keputusan | Alasan | Lokasi |
| --- | --- | --- | --- | --- |
| 1 | Kebijakan Pengujian | Dilewati | Dokumen tingkat organisasi. Proyek ini tugas kelompok tanpa organisasi penguji tetap. | - |
| 2 | Praktik Pengujian Organisasi | Dilewati | Alasan sama dengan no. 1. Praktik kerja mengacu pada materi kuliah dan Test Plan. | - |
| 3 | Rencana Pengujian | **Dipakai** | Inti perencanaan. | Dok. 3 |
| 4 | Laporan Status | **Dipakai (ringkas)** | Dosen mengecek progres tiap minggu. | Dok. 4 |
| 5 | Laporan Penyelesaian | **Dipakai** | Menyimpulkan hasil dan menilai kriteria selesai. | Dok. 5 |
| 6 | Spesifikasi Model Uji | **Dipakai (ringkas)** | Dasar penurunan kasus uji (EP, BVA, tabel keputusan, transisi status). | Dok. 6 |
| 7 | Spesifikasi Kasus Uji | **Dipakai** | Inti pengujian. | Dok. 7 dan `test-case-blackbox.md` |
| 8 | Spesifikasi Prosedur Uji | Dilewati | Kasus uji berdiri sendiri. Urutan eksekusi dicatat di kolom Prasyarat dan di Catatan Eksekusi. | - |
| 9 | Kebutuhan Data Uji | Digabung | Proyek kecil, data uji dicatat di Test Plan bagian 3.6. | Dok. 3 §3.6 |
| 10 | Kebutuhan Lingkungan Uji | Digabung | Dicatat di Test Plan bagian 3.5. | Dok. 3 §3.5 |
| 11 | Laporan Kesiapan Data Uji | Digabung | Cukup satu entri di Catatan Eksekusi. | Dok. 14 |
| 12 | Laporan Kesiapan Lingkungan Uji | Digabung | Cukup satu entri di Catatan Eksekusi. | Dok. 14 |
| 13 | Hasil Aktual dan Hasil Uji | **Dipakai** | Bukti pelaksanaan. | Dok. 13 |
| 14 | Catatan Eksekusi Uji | **Dipakai (ringkas)** | Kronologi pengujian. | Dok. 14 |
| 15 | Laporan Insiden | **Dipakai** | Setiap temuan dicatat sebagai bug. | Dok. 15 |

- [ ] Hapus bagian "PANDUAN MEMBACA" dan semua tanda 🟡 / ⚠️ / 📝, lalu pecah ke folder repo
