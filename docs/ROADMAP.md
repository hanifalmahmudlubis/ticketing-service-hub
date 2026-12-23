# Roadmap

Ukuran bersifat relatif: S kecil, M sedang, L besar. Tahap dianggap selesai hanya jika semua kriterianya terbukti.

## Rilis 1 — Tiket insiden yang dapat dipercaya

| Tahap | Isi | Ukuran | Kebutuhan PRD | Selesai bila |
|---|---|:-:|---|---|
| **M0 Fondasi** | Proyek Laravel, struktur modul, token desain, komponen dasar, CI | M | WL-3 | CI hijau; test arsitektur menolak ketergantungan yang salah |
| **M1 Identitas** | Login, 2FA, pengguna, departemen, tim, peran, audit, branding | L | AK-1–AK-4, AK-6, AU-1, WL-1 | Semua penolakan akses teruji; perubahan peran tercatat |
| **M2 Tiket** | Kategori, lapor, antrean, detail, komentar, lampiran, transisi | L | AK-5, TK-1–TK-7, TK-9, TK-10, konfirmasi dan buka lagi dari TK-8 | Alur lapor sampai konfirmasi lolos test browser; catatan internal tidak bocor |
| **M3 SLA** | Kalender, kebijakan, clock, peringatan, tutup otomatis | M | SL-1–SL-3, penghitungan SL-4, tutup otomatis TK-8 | Semua contoh hitungan lolos |
| **M4 Notifikasi** | Aplikasi, email, template, status sistem | M | NT-1–NT-3, pengiriman SL-4, WL-4 | SMTP mati tidak menggagalkan aksi; email dapat dikirim ulang |
| **M5 Dashboard** | Dashboard, ekspor, layar audit | M | DB-1–DB-3, AU-2 | Setiap angka cocok dengan daftarnya |
| **M6 Siap jual** | Wizard, Docker, backup, pembaruan, panduan, uji beban | L | WL-2, non-fungsional | Pemasangan di server kosong dan restore berhasil |

```mermaid
flowchart LR
    M0 --> M1 --> M2 --> M3 --> M4 --> M5 --> M6
```

Setelah M2, alur lapor diuji dengan calon pengguna sebelum M3 dimulai.

## Rilis 2 — Permintaan layanan

| Tahap | Isi | Bergantung pada |
|---|---|---|
| M7 | Approval dan delegasi | Rilis 1 |
| M8 | Katalog layanan | M7 |
| M9 | Knowledge base | Rilis 1 |
| M10 | Kepuasan, balasan siap pakai, insiden massal, tiket rahasia, masa simpan data | Rilis 1 |

## Rilis 3 — Pengelolaan IT menyeluruh

| Tahap | Isi | Bergantung pada |
|---|---|---|
| M11 | Aset IT | Rilis 1 |
| M12 | Problem management | M9 |
| M13 | Change management | M7, M11 |
| M14 | SSO, email menjadi tiket, API, webhook | Rilis 1 |

Isi Rilis 2 dan 3 ditinjau ulang berdasarkan pemakaian Rilis 1.

## Cara kerja setiap tahap

1. Buat rencana kecil dan setujui.
2. Tulis test, lalu implementasi.
3. Jalankan seluruh test dan cek langsung di browser.
4. Perbarui dokumen yang berubah.
5. Tinjau risiko, lalu minta persetujuan tahap berikutnya.
