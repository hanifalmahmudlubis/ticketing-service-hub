# Desain ServiceHub

Status: **menunggu persetujuan pemilik produk**

Dokumen ini adalah pintu masuk untuk persetujuan. Rinciannya ada di dokumen yang ditautkan.

## Tujuan

Permintaan ke IT tercatat, punya penanggung jawab, dan selesai tepat waktu. Produk dipakai satu perusahaan per instalasi dan dapat dijual ke perusahaan lain tanpa mengubah kode.

Pengguna, sasaran, dan batasan: [PRD](../../PRD.md).

## Pendekatan yang dipertimbangkan

| | Kelebihan | Kekurangan |
|---|---|---|
| **A. Laravel + Livewire, satu aplikasi bermodul — dipilih** | Satu aplikasi untuk dipasang dan dirawat | Interaksi sangat rumit perlu JavaScript tambahan |
| B. Laravel + React (Inertia) | Lebih interaktif | Dua bahasa untuk dirawat |
| C. API Laravel + frontend terpisah | Siap untuk mobile | Dua aplikasi per klien |

Pemilik produk memilih A pada 23 Desember 2026.

## Rancangan

- [Arsitektur dan peta modul](../../ARCHITECTURE.md)
- [Database](../../DATABASE.md)
- [Siklus tiket dan SLA](../../TICKET-LIFECYCLE.md)
- [Keamanan dan hak akses](../../SECURITY.md)
- [White-label dan pemasangan](../../WHITE-LABEL.md)
- [Design system](../../../design-system/servicehub/MASTER.md)
- [Roadmap](../../ROADMAP.md), [fitur](../../FEATURES.md), [risiko](../../RISKS.md)

## Keputusan penyusun yang perlu dicek

1. Admin tidak otomatis dapat membaca semua tiket.
2. Alur status dan rumus prioritas sama untuk semua klien.
3. Hanya balasan ke pelapor yang dihitung sebagai respons SLA, bukan mengambil tiket.
4. Waktu berhenti saat menunggu pelapor, tetapi tetap berjalan saat menunggu vendor.
5. Tiket tertutup otomatis setelah 3 hari kerja tanpa konfirmasi.
6. Komentar tidak dapat diedit dan tiket tidak dapat dihapus.
7. SSO masuk Rilis 3, kecuali pembeli pertama mensyaratkannya.

## Diserahkan kepada pelaksana

Nama kelas internal, susunan komponen Blade, teks antarmuka, dan rincian index tambahan setelah pengukuran.

## Langkah setelah disetujui

Rencana implementasi M0 disusun dan disetujui, lalu dikerjakan. Tahap lain tidak dimulai bersamaan.
