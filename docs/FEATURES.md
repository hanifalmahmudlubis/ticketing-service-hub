# Fitur yang Terlewat dan Usulan

Permintaan awal menyebut platform ITSM tanpa daftar fitur. Tabel ini berisi kebutuhan yang ditemukan saat analisis, beserta keputusan waktunya.

## Masuk Rilis 1

| Fitur | Masalah yang diselesaikan | Siapa terbantu | Hubungan modul | Dampak | Mengapa sekarang |
|---|---|---|---|---|---|
| Dampak × urgensi | Semua orang memilih "mendesak" | Teknisi, supervisor | Ticketing, Sla | Prioritas dapat dijelaskan | SLA bergantung padanya |
| Tiket atas nama orang lain | Laporan telepon tidak tercatat | Karyawan, teknisi | Ticketing, Identity | Satu kolom tambahan | Sulit ditambah setelah ada laporan |
| Catatan internal | Diskusi teknis terlihat pelapor | Teknisi | Ticketing, Notification | Perlu disaring di semua jalur | Risiko kebocoran bila menyusul |
| Jam kerja dan hari libur | Tiket Jumat sore dianggap terlambat pada Senin | Semua | Sla | Logika waktu lebih rumit | Tanpa ini angka SLA menyesatkan |
| Peringatan SLA dini | Terlambat baru diketahui setelah terjadi | Supervisor | Sla, Notification | Satu job terjadwal | Sasaran utama produk |
| Pengambilan tiket tanpa rebutan | Dua teknisi mengerjakan hal yang sama | Teknisi | Ticketing | Penguncian baris | Dasar kebenaran data |
| Impor pengguna CSV | Memasukkan ratusan akun satu per satu | Admin | Identity | Validasi impor | Penentu cepatnya pemasangan |
| Wizard dan branding | Klien baru membutuhkan ubahan kode | Penjual, Admin | Setup, Platform | Satu modul kecil | Syarat agar dapat dijual |
| Backup, restore, status sistem | Kerusakan tidak diketahui | Admin | Platform | Perintah dan satu layar | Syarat production |

## Masuk Rilis 2

| Fitur | Masalah yang diselesaikan | Siapa terbantu | Hubungan modul | Dampak | Mengapa menunggu |
|---|---|---|---|---|---|
| Katalog layanan dan approval | Permintaan laptop atau akses tidak berjejak | Karyawan, approver | Catalog, Approval, Ticketing | Modul besar | Butuh tiket yang stabil |
| Delegasi approver | Persetujuan macet saat cuti | Approver | Approval | Aturan tambahan | Ikut modul Approval |
| Knowledge base | Pertanyaan sama berulang | Karyawan, teknisi | Knowledge, Ticketing | Mengurangi tiket | Isinya berasal dari tiket nyata |
| Penilaian kepuasan | Kualitas layanan tidak terukur | Supervisor | Ticketing, Reporting | Kecil | Butuh kebiasaan konfirmasi dulu |
| Balasan siap pakai | Mengetik jawaban yang sama | Teknisi | Ticketing | Kecil | Pola jawaban belum diketahui |
| Insiden massal | Satu gangguan menghasilkan puluhan tiket | Teknisi, karyawan | Ticketing, Notification | Hubungan induk dan anak | Rilis 1 cukup dengan membatalkan duplikat |
| Tiket rahasia | Insiden keamanan terlihat satu tim | Tim keamanan | Ticketing | Mengubah aturan akses | Perlu contoh kasus nyata |
| Masa simpan data | Data pribadi menumpuk | Admin | Platform | Job terjadwal | Belum ada data lama |

## Masuk Rilis 3

| Fitur | Masalah yang diselesaikan | Siapa terbantu | Hubungan modul | Dampak | Mengapa menunggu |
|---|---|---|---|---|---|
| Aset IT | Tidak tahu perangkat mana yang bermasalah | Teknisi | Asset, Ticketing | Modul besar | Bernilai setelah tiket rapi |
| Problem dan change | Gangguan berulang, perubahan tanpa kontrol | Tim IT | Problem, Change | Modul besar | Butuh aset dan approval |
| SSO | Password terpisah | Semua | Identity | Bergantung sistem klien | Dapat dimajukan bila pembeli pertama mensyaratkan |
| Email menjadi tiket | Karyawan tetap memakai email | Karyawan | Integration | Rawan spam dan pemalsuan | Portal dibuktikan dulu |
| API dan webhook | Klien punya sistem lain | Klien | Integration | Kontrak jangka panjang | Struktur harus stabil dulu |

## Sengaja tidak diusulkan

| Ide | Alasan |
|---|---|
| Chatbot AI | Knowledge base belum ada, sehingga jawabannya tidak berdasar |
| Perancang workflow bebas | Rumit dan merusak keseragaman laporan |
| Chat langsung | Mengembalikan masalah laporan tak tercatat |
| Gamifikasi teknisi | Mendorong menutup tiket dengan cepat, bukan dengan benar |
