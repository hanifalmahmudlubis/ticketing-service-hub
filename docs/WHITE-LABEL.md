# White-label dan Pemasangan

Prinsipnya: **satu kode untuk semua klien, satu instalasi dan satu database untuk setiap klien.**

## 1. Yang dapat diganti

| Kelompok | Isi | Tempat |
|---|---|---|
| Identitas | Nama perusahaan, nama aplikasi, logo terang/gelap, favicon, warna utama | Admin |
| Wilayah | Bahasa, zona waktu, format tanggal | Admin |
| Organisasi | Departemen, tim, pengguna, peran | Admin |
| Tiket | Kategori, prefix nomor, lama tutup otomatis | Admin |
| SLA | Target, jam kerja, hari libur | Admin |
| Notifikasi | Nama dan alamat pengirim, template | Admin |
| Modul | Aktif atau nonaktif | Admin |
| Server | Domain, database, SMTP, penyimpanan, `APP_KEY` | Environment server |

Password SMTP sengaja tidak ada di menu Admin, sehingga tidak dapat dibaca lewat aplikasi.

## 2. Yang tidak dapat diganti

- Alur status tiket dan rumus prioritas.
- Audit trail dan pemeriksaan hak akses.
- Warna status dan peringatan, agar maknanya selalu sama.

## 3. Warna merek

Admin memilih satu warna. Sistem menghitung turunannya:

1. Teks di atas warna merek memakai hitam atau putih, mana yang kontrasnya lebih tinggi.
2. Untuk tautan, warna digelapkan atau dicerahkan sampai kontrasnya minimal 4,5:1.
3. Pratinjau tampil sebelum disimpan, dan tersedia tombol kembali ke bawaan.

## 4. Pemasangan pertama

1. Siapkan server dengan Docker Engine, domain, dan sertifikat HTTPS.
2. Isi file environment dari contoh yang disediakan.
3. Jalankan perintah pemasangan. Perintah ini membuat database dan mencetak **token sekali pakai**.
4. Buka wizard dan masukkan token.
5. Isi identitas, akun Admin beserta 2FA, zona waktu, jam kerja, SLA, tim, dan kategori pertama.
6. Kirim email percobaan. Wizard terkunci permanen setelah selesai.

## 5. Pembaruan dan pemulihan

- Rilis memakai Semantic Versioning dan catatan perubahan.
- Urutannya: backup → mode pemeliharaan → image baru → migration → cek kesehatan → buka kembali.
- Jika gagal, kembalikan image **dan** database dari backup yang baru dibuat.
- Backup mencakup database, lampiran, dan `APP_KEY`. Restore diuji sebelum setiap rilis besar.

## 6. Permintaan khusus klien

| Permintaan | Jawaban |
|---|---|
| Berguna untuk banyak klien | Masuk produk sebagai pengaturan atau modul |
| Hanya data atau istilah | Selesaikan lewat pengaturan |
| Hanya untuk satu klien | Integrasi lewat API (Rilis 3), bukan percabangan kode |

`if` berdasarkan nama klien dilarang.

## 7. Sebelum dijual

- [ ] Lisensi semua dependensi, font, dan ikon diperiksa; pemberitahuan lisensi disertakan.
- [ ] Tidak ada data klien, rahasia, atau akun contoh di repo dan image.
- [ ] Perjanjian lisensi, dukungan, dan pengolahan data ditinjau ahli hukum.
- [ ] Panduan pemasangan diuji di server kosong oleh orang yang belum pernah memasangnya.
- [ ] Restore dan pembaruan versi pernah diuji.

Server klien memakai Docker Engine. Docker Desktop memiliki syarat langganan sendiri untuk perusahaan tertentu.

Kode PHP yang dipasang di server klien dapat dibaca klien. Perlindungan utamanya adalah kontrak, bukan penyamaran kode. Sistem kunci lisensi menunggu pembeli pertama.
