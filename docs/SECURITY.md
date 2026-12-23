# Keamanan dan Hak Akses

## 1. Peran awal

Peran adalah kumpulan izin dan dapat disusun ulang Admin.

| Izin | Karyawan | Teknisi | Supervisor | Admin |
|---|:-:|:-:|:-:|:-:|
| Membuat tiket dan melihat tiket sendiri | ✓ | ✓ | ✓ | ✓ |
| Melihat dan menangani tiket timnya | – | ✓ | ✓ | – |
| Menulis dan membaca catatan internal timnya | – | ✓ | ✓ | – |
| Menugaskan, membatalkan, dashboard tim | – | – | ✓ | – |
| Melihat semua tiket | – | – | – | – |
| Mengelola pengguna, tim, peran | – | – | – | ✓ |
| Mengelola pengaturan, SLA, kategori | – | – | – | ✓ |
| Membaca log audit | – | – | – | ✓ |

- **Admin tidak otomatis dapat membaca semua tiket**, karena tiket bisa berisi hal pribadi. Izin "melihat semua tiket" diberikan terpisah dan pemberiannya tercatat.
- Akses teknisi dan supervisor dibatasi keanggotaan tim, bukan hanya peran.
- Saat tiket pindah tim, tim lama kehilangan akses. Pelapor selalu dapat melihat tiketnya.
- Peran Approver ditambahkan bersama modul Approval di Rilis 2.

## 2. Ancaman utama

| Ancaman | Pencegahan | Bukti |
|---|---|---|
| Membuka tiket orang lain lewat URL | Policy di setiap aksi dan query yang sudah dibatasi | Test penolakan per peran |
| Catatan internal bocor | Disaring di query, notifikasi, pencarian, ekspor, dan lampiran | Test di setiap jalur keluar |
| Properti Livewire diubah dari browser | ID dikunci, izin dicek ulang di Action | Test manipulasi properti |
| Percobaan password | Batas per akun dan IP, 2FA wajib untuk Admin | Test pembatasan |
| Menebak email terdaftar | Pesan login dan reset selalu sama | Test respons |
| File berbahaya | Daftar tipe yang diizinkan, cek isi file, batas 10 MB, nama acak, penyimpanan privat | Test unggah |
| Skrip di deskripsi atau komentar | Disimpan sebagai teks dan selalu di-escape | Test XSS |
| Logo berisi skrip | Hanya PNG dan WebP, SVG ditolak | Test unggah |
| Rumus berbahaya di CSV | Nilai berawalan `=`, `+`, `-`, `@` dinetralkan | Test ekspor |
| Penyalahgunaan template email | Hanya variabel yang terdaftar | Test template |
| Wizard diambil alih orang lain | Token sekali pakai dari terminal server, lalu wizard terkunci | Test WL-2 |
| Admin menaikkan hak diam-diam | Semua perubahan peran masuk audit | Test audit |

## 3. Aturan dasar

- HTTPS wajib. Cookie `Secure`, `HttpOnly`, `SameSite=Lax`.
- Header CSP, `X-Content-Type-Options`, `Referrer-Policy`, dan larangan dibingkai situs lain.
- Password minimal 12 karakter dan disimpan sebagai hash.
- Rahasia hanya ada di environment server, tidak di repo, log, atau image Docker.
- `APP_KEY` berbeda untuk setiap klien dan dicadangkan **terpisah** dari database. Tanpa key ini, data 2FA tidak dapat dibaca.
- `APP_DEBUG=false` di production; pemasangan gagal bila masih aktif.
- Dependensi diperiksa di setiap CI.

## 4. Data pribadi

Data yang disimpan: nama, email, nomor pegawai, telepon, jabatan, departemen, dan isi tiket.

- Admin dapat menganonimkan akun nonaktif. Riwayat tiket tetap utuh tanpa identitasnya.
- Isi tiket dan lampiran dapat tetap memuat data pribadi, jadi perlu ditinjau terpisah.
- Masa simpan data ditentukan setiap perusahaan. Penghapusan terjadwal masuk Rilis 2.
- Penjualan di Indonesia perlu memperhatikan UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi. Kontrak dan kebijakannya sebaiknya ditinjau ahli hukum.
