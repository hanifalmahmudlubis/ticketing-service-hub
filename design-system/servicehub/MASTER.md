# Design System ServiceHub

Disusun dengan UI/UX Pro Max (query: *internal operations ticketing admin*; density 8, motion 2, variance 3), lalu disesuaikan. Aturan khusus halaman ditaruh di `pages/<halaman>.md` dan mengalahkan dokumen ini.

## 1. Arah

**Tenang, padat, dan jelas.** Pengguna harus langsung melihat apa yang mendesak dan siapa yang menangani.

- **Konsol IT:** padat, cepat dipindai, dapat dipakai dengan keyboard.
- **Portal karyawan:** lapang, satu tujuan per layar, nyaman di ponsel.
- Warna kuat hanya untuk makna, seperti SLA dan prioritas, bukan hiasan.

Penyesuaian dari hasil pencarian:

- Font yang disarankan untuk query sistem desain (Outfit/Work Sans) diganti pasangan "Corporate Trust" dari pencarian tipografi, karena lebih cocok untuk teks padat di aplikasi perusahaan.
- Aksen oranye tidak dipakai, supaya tidak tertukar dengan status peringatan.
- Animasi saat scroll tidak dipakai.
- Palet gelap dan warna status adalah tambahan; semua pasangan di bawah sudah dihitung kontrasnya.

## 2. Warna

| Token | Terang | Gelap | Kontras terang / gelap |
|---|---|---|---|
| `background` | `#F8FAFC` | `#0B1220` | |
| `foreground` | `#1E293B` | `#E2E8F0` | 13,98 / 15,19 |
| `card` | `#FFFFFF` | `#131C2E` | |
| `muted` | `#E9EFF8` | `#1E293B` | |
| `muted-foreground` | `#475569` | `#A9B6C8` | 6,56 / 7,11 di atas `muted` |
| `border` (garis hias) | `#E2E8F0` | `#1E293B` | |
| `input-border` | `#64748B` | `#64748B` | 4,76 / 3,58 di atas `card` |
| `primary` | `#2563EB` | `#60A5FA` | 5,17 / 6,70 di atas `card` |
| `on-primary` | `#FFFFFF` | `#0B1220` | 5,17 / 7,36 |
| `destructive` | `#DC2626` | `#F87171` | |
| `on-destructive` | `#FFFFFF` | `#0B1220` | 4,83 / 6,77 |

`primary` adalah satu-satunya warna yang diganti klien. Turunannya mengikuti [WHITE-LABEL.md](../../docs/WHITE-LABEL.md).

### Status

| Status | Teks / latar terang | Teks / latar gelap | Ikon Lucide |
|---|---|---|---|
| Baru | `#1E40AF` / `#DBEAFE` | `#BFDBFE` / `#1E3A8A` | `inbox` |
| Dikerjakan | `#3730A3` / `#E0E7FF` | `#C7D2FE` / `#312E81` | `wrench` |
| Menunggu | `#92400E` / `#FEF3C7` | `#FDE68A` / `#78350F` | `pause` |
| Selesai | `#166534` / `#DCFCE7` | `#BBF7D0` / `#14532D` | `check` |
| Ditutup | `#334155` / `#E2E8F0` | `#CBD5E1` / `#334155` | `lock` |
| Dibatalkan | `#475569` / `#F1F5F9` | `#CBD5E1` / `#1E293B` | `x` |

### Prioritas

| Prioritas | Terang | Gelap |
|---|---|---|
| P1 Kritis | `#FFFFFF` / `#B91C1C` | `#0B1220` / `#F87171` |
| P2 Tinggi | `#9A3412` / `#FFEDD5` | `#FED7AA` / `#7C2D12` |
| P3 Sedang | `#1E40AF` / `#DBEAFE` | `#BFDBFE` / `#1E3A8A` |
| P4 Rendah | `#334155` / `#E2E8F0` | `#CBD5E1` / `#334155` |

Semua pasangan status dan prioritas memiliki kontras minimal 6,3:1. Status, prioritas, dan SLA selalu memakai teks, tidak hanya warna.

## 3. Tipografi

**Lexend** untuk judul dan **Source Sans 3** untuk isi. Keduanya berlisensi SIL OFL dan disimpan di aplikasi, tanpa Google Fonts, agar berjalan di jaringan internal.

| Gaya | Ukuran / tinggi baris | Bobot |
|---|---|---|
| Judul halaman | 24 / 32 | Lexend 600 |
| Judul bagian | 18 / 28 | Lexend 600 |
| Isi | 16 / 24 | 400 |
| Tabel konsol | 14 / 20 | 400 |
| Keterangan | 13 / 18 | 400 |

Nomor tiket, waktu, dan angka tabel memakai `tabular-nums`.

## 4. Ukuran

- Jarak: 4, 8, 12, 16, 24, 32 px.
- Sudut: 6 px untuk kontrol, 8 px untuk kartu.
- Pemisah memakai garis 1 px; bayangan hanya untuk elemen melayang.
- Baris tabel 40 px di konsol. Target sentuh minimal 44 px di portal dan ponsel.
- Sidebar 240 px, header 56 px.
- Diuji pada 375, 768, 1024, dan 1440 px.

## 5. Layar utama

### Antrean teknisi

```text
┌────────────┬──────────────────────────────────────────────────────────┐
│ [Logo]     │ Antrean tim Jaringan            [Cari tiket…]   [+ Tiket] │
│            ├──────────────────────────────────────────────────────────┤
│ Antrean 12 │ Belum diambil 5 │ Tiket saya 7 │ Hampir terlewat 2       │
│ Tiket saya │ Status ▾  Prioritas ▾  Kategori ▾            Hapus filter │
│ Dashboard  ├──────────────────────────────────────────────────────────┤
│            │ Prioritas  Tiket                       Sisa waktu  Status │
│            │ P1 Kritis  INC-2026-000123             24 menit    Baru   │
│            │            Internet lantai 3 mati                 [Ambil] │
│            │ P3 Sedang  INC-2026-000119             5 j 10 m    Baru   │
│            │            Printer tidak terdeteksi               [Ambil] │
└────────────┴──────────────────────────────────────────────────────────┘
```

Urutan bawaan: sisa waktu penyelesaian paling sedikit.

### Lapor, di ponsel

```text
┌──────────────────────────────┐
│ ← Laporkan masalah           │
│ Apa yang terjadi?            │
│ [Internet tidak tersambung ] │
│ Jelaskan singkat             │
│ [                          ] │
│ Kategori          [Pilih ▾]  │
│ Siapa yang terdampak?        │
│ (•) Saya  ( ) Tim  ( ) Banyak│
│ Pekerjaan Anda?              │
│ ( ) Masih bisa  (•) Terhambat│
│ ( ) Berhenti total           │
│ [+ Tambah foto atau file]    │
│ [      Kirim laporan      ]  │
└──────────────────────────────┘
```

### Detail tiket

Dua kolom: percakapan dan riwayat di kiri; status, SLA, prioritas, tim, dan pelapor di kanan. Kotak balasan memiliki pilihan **Balas pelapor** dan **Catatan internal**. Mode internal berlatar kuning, dan tombolnya berbunyi "Simpan catatan internal".

## 6. Komponen dan perilaku

- **Tabel:** kepala lengket, urutan memakai `aria-sort`, filter tersimpan di URL. Di ponsel berubah menjadi kartu.
- **Formulir:** label selalu terlihat. Kesalahan tampil di dekat isian dan dalam ringkasan yang menerima fokus. Isian tidak hilang saat gagal.
- **Aksi server:** tombol nonaktif dan menampilkan status proses lewat `wire:loading`.
- **Konfirmasi:** hanya untuk tindakan yang sulit dibatalkan, dengan tombol yang menyebut tindakannya.
- **Kosong:** jelaskan sebabnya dan langkah berikutnya.
- **Pembaruan berkala:** tidak memindahkan baris yang sedang dibaca. Tampilkan "3 tiket baru — muat".
- **Pengumuman:** satu `role="status"` dengan kalimat lengkap, bukan angka saja.
- **Gerak:** 150–200 ms, hanya opacity dan transform, mengikuti `prefers-reduced-motion`.
- **Fokus:** cincin 2 px selalu terlihat dan tidak tertutup header.

## 7. Grafik

- Tren memakai garis, perbandingan memakai batang terurut, paling banyak enam seri.
- Setiap grafik punya judul, label langsung, dan tabel data.
- Di bawah empat titik data, tampilkan angka saja.

## 8. Cek sebelum selesai

- [ ] Dapat dipakai penuh dengan keyboard
- [ ] Kontras teks 4,5:1 dan batas kontrol 3:1 di mode terang dan gelap
- [ ] Tidak ada makna yang hanya disampaikan lewat warna
- [ ] Keadaan memuat, kosong, gagal, dan tanpa akses tersedia
- [ ] Tidak ada scroll mendatar pada 375 px
- [ ] Teks bahasa Indonesia dan Inggris tidak terpotong
- [ ] Ikon dari Lucide, bukan emoji
