# Risiko

| # | Risiko | Peluang | Dampak | Penanganan | Tahap |
|---|---|---|---|---|---|
| R1 | Lingkup ITSM terlalu besar sehingga tidak pernah rilis | Tinggi | Tinggi | Rilis bertahap; tahap baru dimulai setelah kriteria tahap sebelumnya terpenuhi | Semua |
| R2 | Kebutuhan masih asumsi | Tinggi | Tinggi | Uji alur utama dengan calon pengguna setelah M2 | M2 |
| R3 | Catatan internal atau tiket orang lain bocor | Sedang | Tinggi | Test penolakan di semua jalur keluar | M2 |
| R4 | Perhitungan SLA salah | Sedang | Tinggi | Contoh hitungan menjadi test; logika waktu dipisah dari layar | M3 |
| R5 | Klien meminta perubahan khusus | Tinggi | Sedang | Aturan di WHITE-LABEL.md; tidak ada percabangan per klien | Setelah 1.0 |
| R6 | Banyak instalasi dengan versi berbeda | Sedang | Tinggi | Versi terlihat di aplikasi, prosedur pembaruan seragam, dukungan versi dibatasi | M6 |
| R7 | Lisensi library melarang penjualan | Rendah | Tinggi | Cek lisensi sebelum menambah library dan di CI | M0 |
| R8 | `APP_KEY` atau backup hilang | Sedang | Tinggi | Key dicadangkan terpisah, restore diuji | M6 |
| R9 | Batas antar modul memudar | Sedang | Sedang | Test arsitektur menggagalkan CI | M0 |
| R10 | Email tidak terkirim tanpa diketahui | Sedang | Sedang | Halaman status menampilkan job gagal dan pengiriman ulang | M4 |
| R11 | Queue di PostgreSQL menjadi lambat | Rendah | Sedang | Uji beban sebelum 1.0; Redis menjadi jalan pindah | M6 |
| R12 | Karyawan tetap memakai chat | Sedang | Tinggi | Formulir satu layar dan tiket atas nama pelapor | M2 |

Risiko ditinjau ulang di akhir setiap tahap.
