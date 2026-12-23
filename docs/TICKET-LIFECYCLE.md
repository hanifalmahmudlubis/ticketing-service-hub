# Siklus Tiket dan Aturan SLA

Dokumen ini adalah acuan tunggal untuk status, prioritas, dan perhitungan SLA.

## 1. Status

| Kode | Label | Arti |
|---|---|---|
| `new` | Baru | Sudah di antrean tim, belum ada teknisi |
| `in_progress` | Dikerjakan | Ada teknisi yang bertanggung jawab |
| `pending` | Menunggu | Menunggu pelapor atau vendor |
| `resolved` | Selesai | Solusi diberikan, menunggu konfirmasi |
| `closed` | Ditutup | Final |
| `cancelled` | Dibatalkan | Final, dengan alasan |

Kode status dikunci di aplikasi. Labelnya dapat diterjemahkan.

```mermaid
stateDiagram-v2
    [*] --> new
    new --> in_progress: diambil / ditugaskan
    new --> cancelled
    in_progress --> pending: perlu info atau vendor
    pending --> in_progress: dilanjutkan
    in_progress --> new: dialihkan ke tim lain
    pending --> new: dialihkan ke tim lain
    in_progress --> resolved
    pending --> resolved
    in_progress --> cancelled
    pending --> cancelled
    resolved --> in_progress: dibuka lagi
    resolved --> new: dibuka lagi, teknisi tidak tersedia
    resolved --> closed: konfirmasi / otomatis
    closed --> [*]
    cancelled --> [*]
```

## 2. Transisi

| Dari → ke | Pelaku | Syarat |
|---|---|---|
| `new` → `in_progress` | Teknisi tim, supervisor | Teknisi aktif dan anggota tim |
| `new` → `cancelled` | Pelapor, supervisor | Alasan |
| `in_progress` → `pending` | Teknisi tiket, supervisor | `requester` atau `vendor`, beserta catatan |
| `pending` → `in_progress` | Teknisi tiket, supervisor, sistem | Otomatis saat pelapor membalas dan alasannya `requester` |
| `in_progress`/`pending` → `new` | Teknisi tiket, supervisor | Tim tujuan dan alasan; teknisi dikosongkan |
| `in_progress`/`pending` → `resolved` | Teknisi tiket, supervisor | Catatan solusi yang terlihat pelapor |
| `in_progress`/`pending` → `cancelled` | Supervisor | Alasan |
| `resolved` → `in_progress` | Pelapor, supervisor | Alasan; `reopen_count` bertambah |
| `resolved` → `new` | Pelapor, supervisor | Sama seperti di atas, bila teknisi terakhir nonaktif atau keluar dari tim |
| `resolved` → `closed` | Pelapor, sistem | Sistem menutup setelah 3 hari kerja (dapat diatur) |

Batas 3 hari kerja memakai kalender clock penyelesaian tiket tersebut.

Transisi di luar tabel ditolak. Masalah yang muncul lagi setelah `closed` dibuat sebagai tiket baru.

Tiga hal tidak mengubah status tetapi tetap dicatat dengan alasan: mengganti teknisi dalam tim yang sama, memindahkan tiket `new` ke tim lain, serta mengoreksi dampak atau urgensi.

Setiap transisi berjalan dalam satu transaksi: kunci baris tiket, cek izin dan syarat, ubah status, ubah clock SLA, lalu catat kejadian. Notifikasi dikirim setelah transaksi berhasil.

## 3. Prioritas

Pelapor menjawab dua pertanyaan:

- **Siapa yang terdampak?** Saya saja · Tim saya · Banyak departemen
- **Seberapa terganggu pekerjaannya?** Masih bisa bekerja · Terhambat · Berhenti total

| Dampak \ Urgensi | Masih bisa | Terhambat | Berhenti |
|---|---|---|---|
| Saya saja | P4 | P3 | P3 |
| Tim saya | P4 | P3 | P2 |
| Banyak departemen | P3 | P2 | P1 |

Teknisi dapat mengoreksi dampak atau urgensi dengan alasan. Prioritas tidak diubah langsung, supaya selalu dapat dijelaskan.

## 4. Target awal

Nilai ini hanya isian awal dan dapat diubah Admin.

| Prioritas | Respons | Penyelesaian | Kalender |
|---|---|---|---|
| P1 Kritis | 15 menit | 4 jam | 24 × 7 |
| P2 Tinggi | 1 jam | 8 jam | Jam kerja |
| P3 Sedang | 4 jam | 24 jam | Jam kerja |
| P4 Rendah | 8 jam | 40 jam | Jam kerja |

Target memakai **jam kerja**: 24 jam kerja berarti 3 hari pada kalender 8 jam per hari.

## 5. Aturan clock

Setiap tiket punya clock `response` dan `resolution`, keduanya mulai saat tiket dibuat.

| Kejadian | `response` | `resolution` |
|---|---|---|
| Balasan publik pertama dari teknisi | Terpenuhi | Berjalan |
| `pending` karena pelapor | Berjalan | **Berhenti sementara** |
| `pending` karena vendor | Berjalan | Berjalan |
| Dialihkan ke tim lain | Berjalan | Berjalan, tidak diulang |
| `resolved` | Terpenuhi bila belum | Berhenti |
| Dibuka lagi | Tidak berubah | Lanjut dari sisa waktu |
| `cancelled` | Dihentikan | Dihentikan, tidak masuk laporan |

Mengambil tiket **tidak** dihitung sebagai respons, karena pelapor belum menerima jawaban.

- **Jeda:** simpan sisa menit kerja dan kosongkan `due_at`. Saat lanjut, `due_at` dihitung dari sekarang ditambah sisa menit.
- **Prioritas berubah:** sisa baru = target baru − menit kerja yang sudah terpakai. Hasilnya boleh negatif, artinya langsung terlewat.
- **Peringatan:** dikirim sekali saat 75% target terpakai, lalu sekali saat terlewat.
- **Pernah terlewat tetap tercatat**, meskipun kemudian selesai.
- **Kebijakan berubah:** target tiket lama tidak ikut berubah karena nilainya disalin saat tiket dibuat.
- **Hari libur berubah:** berlaku untuk clock yang mulai atau lanjut sesudahnya. Clock berjalan hanya dihitung ulang bila Admin memilihnya, dan tindakan itu masuk audit.

### Contoh untuk test

Kalender Senin–Jumat 08.00–12.00 dan 13.00–17.00, tanpa hari libur.

1. Tiket P2 dibuat **Jumat 16.30**.
   - Respons 1 jam: 30 menit Jumat + 30 menit Senin → **Senin 08.30**.
   - Penyelesaian 8 jam: 0,5 jam Jumat + 4 jam Senin pagi + 3,5 jam Senin siang → **Senin 16.30**.
2. Tiket yang sama menunggu pelapor sejak **Senin 10.00** dan dilanjutkan **Selasa 09.00**.
   - Terpakai 2,5 jam, sisa 5,5 jam: 3 jam Selasa pagi + 2,5 jam siang → **Selasa 15.30**.
3. Tiket dibuat **Sabtu 10.00** → mulai dihitung **Senin 08.00**.
