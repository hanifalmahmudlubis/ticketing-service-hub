# ServiceHub — Pedoman Pengembangan

ServiceHub adalah platform IT Service Management berbasis Laravel dan Livewire. Satu instalasi melayani satu perusahaan dan dapat dijual ulang tanpa mengubah kode.

## Status

Tahap perancangan. **Jangan menulis kode aplikasi sebelum pemilik produk menyetujui [desain](docs/superpowers/specs/2026-12-23-servicehub-design.md).** Setelah itu kerjakan satu tahap [roadmap](docs/ROADMAP.md) dalam satu waktu.

## Baca sebelum mengubah

| Pekerjaan | Dokumen |
|---|---|
| Kebutuhan dan lingkup | [PRD](docs/PRD.md), [FEATURES](docs/FEATURES.md) |
| Struktur kode dan modul | [ARCHITECTURE](docs/ARCHITECTURE.md) |
| Tabel dan migration | [DATABASE](docs/DATABASE.md) |
| Status, prioritas, SLA | [TICKET-LIFECYCLE](docs/TICKET-LIFECYCLE.md) |
| Akses, file, data pribadi | [SECURITY](docs/SECURITY.md) |
| Pengaturan dan pemasangan | [WHITE-LABEL](docs/WHITE-LABEL.md) |
| Tampilan | [Design system](design-system/servicehub/MASTER.md), lalu `pages/` bila ada |

## Peran

Bertindak sebagai principal engineer, arsitek, product engineer, dan reviewer yang kritis. PRD adalah arah awal: tunjukkan kebutuhan yang terlewat, risiko, dan solusi yang lebih baik. Jangan menambah fitur hanya untuk menambah kerumitan.

Setiap usulan fitur menjawab: masalahnya apa, siapa terbantu, bagaimana terhubung ke modul lain, dampaknya, dan perlu sekarang atau nanti.

## Aturan teknis

- Ikuti SOLID, DRY, KISS, dan YAGNI. Hindari abstraksi yang belum dibutuhkan.
- Fitur harus benar-benar berfungsi. Jangan menampilkan tombol atau menu yang belum bekerja.
- Jangan mengarang API, kolom, atau fungsi. Periksa kodenya dulu.
- Aturan bisnis ada di Action, bukan di komponen Livewire.
- Setiap Action memeriksa izin, dan setiap izin punya test penolakan.
- Status tiket hanya berubah lewat Action transisi.
- Catatan internal tidak boleh keluar ke pelapor lewat jalur apa pun.
- Dilarang membuat percabangan berdasarkan nama klien. Gunakan pengaturan.
- Semua teks antarmuka lewat file terjemahan `id` dan `en`.
- Cek lisensi library sebelum ditambahkan, karena produk ini dijual.
- Rahasia tidak pernah masuk repo atau log.

## Cara kerja

1. Periksa kode dan dokumen terkait.
2. Usulkan rencana sebelum perubahan besar, dan tunggu persetujuan.
3. Tanyakan hanya hal yang benar-benar mengubah hasil.
4. Tulis test, implementasikan, lalu jalankan test.
5. Perbarui dokumen bila perilaku berubah.

## Git

- Pesan commit berupa kalimat biasa, tanpa awalan `feat:` atau `fix:`.
- `graphify-out/` tidak pernah di-commit.
