# Arsitektur

## 1. Keputusan utama

| # | Keputusan | Alasan | Konsekuensi |
|---|---|---|---|
| K1 | Satu aplikasi Laravel dengan modul terpisah | Satu yang dipasang dan diperbarui per klien | Batas modul harus dijaga oleh test |
| K2 | Livewire untuk antarmuka | Disepakati; dekat dengan pengalaman Laravel dan Blade | Interaksi rumit memakai Alpine secukupnya |
| K3 | PostgreSQL | Constraint kuat, JSONB, dan pencarian teks bawaan | Pengembang perlu PostgreSQL, bukan MariaDB XAMPP |
| K4 | Satu instalasi dan satu database per klien | Data antar klien tidak mungkin tercampur lewat bug query | Pembaruan dilakukan per instalasi |
| K5 | Queue, cache, dan session di PostgreSQL | Tidak perlu Redis pada skala awal | Dipindah ke Redis bila pengukuran menunjukkan perlu |
| K6 | Pembaruan layar dengan polling 30 detik | Tidak perlu server WebSocket | Ada jeda kecil; Reverb menjadi opsi lanjutan |
| K7 | Alur status dikunci di kode | Laporan dan SLA konsisten di semua klien | Klien tidak dapat membuat status baru |

## 2. Teknologi

Versi dan lisensi dicek di Packagist dan npm pada 23 Desember 2026.

| Komponen | Versi | Lisensi |
|---|---|---|
| PHP | 8.4 | PHP License |
| Laravel | 13 | MIT |
| Livewire | 4 | MIT |
| Laravel Fortify | 1 | MIT |
| spatie/laravel-permission | 8 | MIT |
| spatie/laravel-settings | 3 | MIT |
| Tailwind CSS | 4 | MIT |
| Chart.js | 4 | MIT |
| mallardduck/blade-lucide-icons | 2 | MIT |
| Pest, Larastan, Pint | 5, 3, 1 | MIT (hanya development) |
| Playwright | 1 | Apache-2.0 (hanya development) |

PHP 8.4 dipilih karena Pest 5 mensyaratkannya.

**Tidak dipakai:** Flux UI (lisensi proprietary) dan ApexCharts (lisensi khusus, bukan MIT). Library baru wajib dicek lisensinya sebelum ditambahkan.

## 3. Susunan sistem

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| P[Reverse proxy]
    P --> A[app: Laravel + Livewire]
    A --> D[(PostgreSQL)]
    A --> F[(Penyimpanan lampiran privat)]
    W[worker: queue] --> D
    W --> M[Server SMTP klien]
    S[scheduler] --> D
```

`app`, `worker`, dan `scheduler` memakai image Docker yang sama dengan perintah berbeda.

## 4. Peta modul

```mermaid
flowchart BT
    Platform
    Identity --> Platform
    Sla --> Platform
    Ticketing --> Identity
    Ticketing --> Sla
    Ticketing --> Platform
    Notification --> Ticketing
    Notification --> Identity
    Notification --> Platform
    Reporting --> Ticketing
    Reporting --> Identity
    Setup --> Identity
    Setup --> Ticketing
    Setup --> Sla
    Setup --> Platform
```

Panah berarti "bergantung pada". Tidak boleh ada lingkaran.

| Modul | Tanggung jawab | Pemilik tabel |
|---|---|---|
| **Platform** | Pengaturan, branding, audit, nomor urut, aktivasi modul | `settings`, `audit_logs`, `number_sequences` |
| **Identity** | Login, pengguna, departemen, tim, peran | `users`, `departments`, `teams`, `team_user`, tabel izin |
| **Sla** | Kebijakan, kalender, perhitungan waktu | `sla_policies`, `sla_targets`, `business_calendars`, `business_hours`, `holidays` |
| **Ticketing** | Tiket, kategori, komentar, lampiran, transisi, clock | `tickets`, `ticket_*` |
| **Notification** | Notifikasi aplikasi, email, template | `notifications`, `notification_templates` |
| **Reporting** | Dashboard dan ekspor, hanya membaca | Tidak ada |
| **Setup** | Wizard pemasangan | Tidak ada |

`Sla` hanya menghitung dan tidak mengenal tiket. `Ticketing` menyimpan hasilnya di `ticket_sla_clocks`. Pembagian ini mencegah ketergantungan melingkar.

Bila modul bawah perlu tahu keadaan modul atas, dipakai event. Contohnya, sebelum menonaktifkan akun, `Identity` mengirim event `UserDeactivating`; `Ticketing` mendengarkannya dan menolak bila akun itu masih memegang tiket.

### Modul berikutnya

| Modul | Bergantung pada | Rilis |
|---|---|---|
| Approval | Identity, Platform | 2 |
| Catalog | Ticketing, Approval | 2 |
| Knowledge | Identity, Platform | 2 |
| Asset | Identity, Platform | 3 |
| Problem | Ticketing, Knowledge | 3 |
| Change | Ticketing, Approval, Asset | 3 |
| Integration | Ticketing, Identity | 3 |

## 5. Struktur kode

```text
app/Modules/Ticketing/
├── Actions/      # satu kelas per aksi: CreateTicket, ClaimTicket, ResolveTicket
├── Enums/        # TicketStatus, Priority, Impact, Urgency
├── Events/       # TicketCreated, TicketResolved, SlaBreached
├── Livewire/     # layar; tipis, memanggil Actions
├── Models/
└── Policies/
```

Migration tetap di `database/migrations`, dan test di `tests/Feature/<Modul>` serta `tests/Unit/<Modul>`.

### Aturan

1. Komponen Livewire memvalidasi bentuk input dan memanggil Action. Aturan bisnis tidak ditulis di komponen.
2. Setiap Action memeriksa izin lewat Policy, juga saat tombolnya sudah disembunyikan.
3. Modul lain dipanggil lewat Action, Event, atau relasi model sesuai arah peta. Test arsitektur Pest menjaga aturan ini.
4. Status tiket hanya berubah lewat Action transisi.
5. Tidak ada repository atau interface dengan satu implementasi, kecuali untuk layanan luar.

## 6. Alur contoh: mengambil tiket

```mermaid
sequenceDiagram
    actor T as Teknisi
    participant L as Livewire
    participant A as ClaimTicket
    participant D as PostgreSQL
    participant Q as Worker
    T->>L: Ambil tiket
    L->>A: jalankan
    A->>D: mulai transaksi, kunci baris
    alt sudah diambil orang lain
        A-->>L: ditolak
        L-->>T: "Sudah diambil Rina"
    else masih tersedia
        A->>D: ubah status, catat kejadian
        A->>Q: event setelah commit
        L-->>T: tiket tampil di "Tiket saya"
        Q-->>T: notifikasi ke pelapor
    end
```

## 7. Error dan log

- Kesalahan yang dapat diperbaiki pengguna tampil di dekat isian. Kesalahan sistem tampil dengan kode referensi.
- Log terstruktur JSON memuat `request_id` dan ID pengguna, tanpa isi tiket, password, atau token.
- Pengecekan `/up` untuk aplikasi. Halaman Status Sistem untuk Admin menampilkan antrean, job gagal, scheduler terakhir, dan versi.

## 8. Pengujian

| Jenis | Cakupan |
|---|---|
| Unit | Kalender kerja, clock SLA, matriks prioritas |
| Feature | Setiap Action, termasuk **penolakan akses** |
| Arsitektur | Arah ketergantungan modul |
| Browser | Lapor → ambil → selesai → konfirmasi, serta wizard |
| Konkurensi | Dua teknisi mengambil tiket yang sama; nomor tiket bersamaan |

Test memakai PostgreSQL, bukan SQLite, karena constraint dan pencarian bergantung padanya. CI menjalankan Pint, Larastan, Pest, dan pemeriksaan kerentanan dependensi.
