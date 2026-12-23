# Penilaian Awal

23 Desember 2026

## Kondisi

| Hal | Temuan |
|---|---|
| Repo | Baru, belum ada kode aplikasi, database, atau pengguna |
| PRD | Tidak ada sebelumnya; disusun di [PRD.md](PRD.md) |
| Sumber kebutuhan | Pedoman pengembangan dan jawaban pemilik produk |
| Perilaku lama yang harus dijaga | Tidak ada |

## Yang sudah diputuskan pemilik produk

1. Satu perusahaan per instalasi.
2. Identitas dan aturannya dapat diganti, sehingga aman dijual ke perusahaan lain.
3. Dibangun dengan Laravel dan Livewire.
4. Desain memakai UI/UX Pro Max.
5. Fondasi dan dokumen disetujui dulu, baru implementasi.

## Yang masih asumsi

| Asumsi | Dampak bila salah |
|---|---|
| Masalah utama: laporan tersebar dan tidak terpantau | Prioritas fitur berubah |
| Pemakainya karyawan internal, bukan pelanggan luar | Pendaftaran dan keamanan berubah |
| Kapasitas 2.000 karyawan dan 50 teknisi | Kebutuhan server dan queue berubah |
| Klien memasang di server sendiri atau server khusus | Cara distribusi berubah |
| Bahasa Indonesia dan Inggris cukup | Pekerjaan terjemahan bertambah |

## Kondisi komputer pengembangan

- PHP 8.4, Composer 2.8, Node 22, dan PostgreSQL 16 tersedia.
- Docker terpasang, tetapi layanannya tidak merespons saat dicek. Docker dibutuhkan mulai tahap pengemasan (M6).
- MariaDB dari XAMPP tidak dipakai proyek ini.
