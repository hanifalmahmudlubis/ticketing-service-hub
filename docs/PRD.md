# PRD — ServiceHub

Status: **draf, menunggu persetujuan** · 23 Desember 2026

PRD ini arah awal, bukan batas kaku. Bagian bertanda **(asumsi)** adalah usulan penyusun dan boleh dicoret.

## 1. Ringkasan

ServiceHub adalah aplikasi IT Service Management. Karyawan melaporkan gangguan, tim IT menanganinya sesuai target waktu, dan atasan melihat kondisi layanan dari data nyata.

Satu instalasi melayani **satu perusahaan**. Identitas dan aturan perusahaan diubah lewat menu Admin, sehingga produk yang sama dapat dijual ke perusahaan lain sebagai instalasi terpisah.

## 2. Masalah (asumsi)

- Permintaan ke IT masuk lewat chat, telepon, dan lisan, sehingga ada yang terlewat.
- Pelapor tidak tahu siapa yang menangani dan kapan selesai.
- Teknisi mengerjakan yang paling ramai ditanyakan, bukan yang paling mendesak.
- Atasan tidak punya data beban kerja dan ketepatan waktu.

## 3. Pengguna (asumsi)

| Peran | Tujuan | Layar utama |
|---|---|---|
| Karyawan | Melapor cepat, tahu status | Portal: lapor, tiket saya |
| Teknisi | Tahu apa yang dikerjakan berikutnya | Antrean tim, detail tiket |
| Supervisor | Membagi beban, mencegah SLA terlewat | Dashboard, antrean semua timnya |
| Approver | Menyetujui permintaan (Rilis 2) | Daftar persetujuan |
| Admin | Mengatur aplikasi tanpa menyentuh kode | Pengaturan |

Satu orang dapat memegang beberapa peran.

## 4. Sasaran

1. Setiap tiket selalu punya tim penanggung jawab sejak dibuat.
2. Risiko pelanggaran SLA terlihat **sebelum** terjadi.
3. Karyawan dapat membuat laporan dalam satu layar, dengan paling banyak lima isian wajib.
4. Instalasi untuk klien baru tidak membutuhkan perubahan kode.
5. Setiap perubahan tiket, hak akses, dan pengaturan dapat ditelusuri pelakunya.

### Ukuran keberhasilan

| Ukuran | Cara hitung |
|---|---|
| Tiket tanpa teknisi | Jumlah tiket `new` yang melewati target respons |
| Ketepatan SLA | Clock terpenuhi ÷ clock selesai, per prioritas |
| Waktu penyelesaian | Median menit kerja sampai `resolved` |
| Dibuka lagi | Tiket dengan `reopen_count > 0` ÷ tiket `resolved` |

Target angkanya ditetapkan tiap perusahaan setelah punya data awal.

## 5. Bukan sasaran

- Multi-tenant, yaitu banyak perusahaan dalam satu database.
- Aplikasi mobile native. Portal harus nyaman di browser ponsel.
- Remote desktop, monitoring server, atau pemindaian jaringan.
- Perancang workflow bebas. Alur status dikunci agar laporan dapat dipercaya.

### Yang membuat produk ini gagal walau berjalan

- Formulir panjang yang membuat karyawan kembali ke chat.
- Menu atau tombol yang tampil tetapi belum berfungsi.
- Kode khusus untuk satu klien, sehingga pembaruan tidak bisa dipakai bersama.

## 6. Kebutuhan Rilis 1

ID dipakai sebagai acuan di roadmap dan test.

### Akun dan akses
- **AK-1** Login email dan password, lupa password, dan batas percobaan login.
- **AK-2** Autentikasi dua langkah (TOTP), wajib untuk peran Admin.
- **AK-3** Akun dibuat Admin atau diimpor lewat CSV. Tidak ada pendaftaran umum.
- **AK-4** Admin mengatur departemen, tim, peran, dan izin.
- **AK-5** Akun dapat dinonaktifkan. Tiket yang masih dipegang harus dialihkan dulu.
- **AK-6** Admin aktif terakhir tidak dapat dinonaktifkan atau dicabut perannya.

### Tiket insiden
- **TK-1** Isian wajib: judul, deskripsi, kategori, dampak, urgensi. Lampiran opsional.
- **TK-2** Dampak dan urgensi memakai pertanyaan sederhana; prioritas dihitung sistem.
- **TK-3** Kategori menentukan tim tujuan otomatis.
- **TK-4** Teknisi dapat membuat tiket atas nama karyawan.
- **TK-5** Teknisi mengambil tiket; dua orang tidak dapat mengambil tiket yang sama.
- **TK-6** Balasan publik terlihat pelapor. Catatan internal **tidak pernah** terlihat pelapor.
- **TK-7** Tiket dapat dialihkan ke teknisi atau tim lain dengan alasan.
- **TK-8** Pelapor mengonfirmasi selesai atau membuka lagi. Tanpa jawaban, tiket ditutup otomatis.
- **TK-9** Pencarian dan filter: nomor, kata kunci, status, prioritas, tim, teknisi, kategori, tanggal.
- **TK-10** Tiket tidak dapat dihapus dari aplikasi, hanya dibatalkan dengan alasan.

Aturan lengkapnya ada di [TICKET-LIFECYCLE.md](TICKET-LIFECYCLE.md).

### SLA
- **SL-1** Target respons dan penyelesaian per prioritas.
- **SL-2** Hitungan memakai jam kerja, istirahat, dan hari libur.
- **SL-3** Waktu penyelesaian berhenti saat menunggu pelapor.
- **SL-4** Peringatan muncul sebelum batas waktu dan saat terlewat.

### Notifikasi
- **NT-1** Notifikasi di aplikasi dan email untuk tiket baru, penugasan, balasan, perubahan status, dan SLA.
- **NT-2** Kegagalan email tidak menggagalkan aksi pengguna, dan dapat dikirim ulang.
- **NT-3** Template email dapat diubah Admin.

### Dashboard dan audit
- **DB-1** Dashboard supervisor: tiket terbuka, belum diambil, hampir terlewat, terlewat, beban per teknisi, tren.
- **DB-2** Setiap angka dapat diklik menuju daftar tiket yang membentuknya.
- **DB-3** Ekspor daftar tiket ke CSV sesuai hak akses.
- **AU-1** Riwayat tiket dan log audit tidak dapat diubah dari aplikasi.
- **AU-2** Pemegang izin audit dapat mencari log berdasarkan pelaku, kejadian, dan tanggal.

### Pengaturan perusahaan
- **WL-1** Nama, logo, warna utama, bahasa, dan zona waktu.
- **WL-2** Wizard pemasangan pertama, tanpa akun bawaan.
- **WL-3** Modul nonaktif hilang dari menu dan rutenya tidak dapat diakses.

- **WL-4** Halaman Status Sistem: versi, antrean, job gagal, scheduler, dan email.

Rinciannya ada di [WHITE-LABEL.md](WHITE-LABEL.md).

## 7. Kebutuhan non-fungsional

| Aspek | Syarat Rilis 1 |
|---|---|
| Kapasitas uji (asumsi) | 2.000 karyawan, 50 teknisi, 200.000 tiket |
| Kecepatan | Daftar tiket p95 di bawah 500 ms di server pada kapasitas uji |
| Aksesibilitas | WCAG 2.2 AA pada alur utama |
| Bahasa | Indonesia dan Inggris, semua teks lewat file terjemahan |
| Browser | Dua versi terakhir Chrome, Edge, Firefox, Safari |
| Pemulihan | Backup harian, dan restore pernah diuji sebelum rilis |

## 8. Rilis berikutnya

- **Rilis 2:** katalog layanan, approval, knowledge base.
- **Rilis 3:** aset IT, problem dan change management, SSO, email menjadi tiket, API.

Alasan urutannya ada di [FEATURES.md](FEATURES.md) dan [ROADMAP.md](ROADMAP.md).
