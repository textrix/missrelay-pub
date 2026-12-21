---
title: "Panduan Pengguna MissRelay"
lang: id
permalink: /id/manual/
---

# Panduan Pengguna MissRelay

> 2026-12-20 · Untuk aplikasi versi 1.0. Fitur yang ditandai **Pro** di tabel akan terbuka setelah Anda membeli Pro.

## 1. Apa yang dilakukan MissRelay

Saat ponsel Anda tertinggal di rumah, atau ponsel kantor ada di dalam tas, MissRelay memberi tahu Anda di tempat lain **hanya tentang hal yang terlewat**.

- MissRelay meneruskan panggilan tak terjawab, SMS, dan notifikasi dari messenger seperti WhatsApp, Signal, atau LINE ke **Telegram** atau **email**.
- Anda bisa memilih agar hanya notifikasi yang **belum Anda lihat selama 1 menit (atau waktu lain yang Anda pilih)** yang diteruskan, jadi Anda tidak dibanjiri pesan yang masuk saat Anda sedang memegang ponsel.
- Tidak ada server perantara. Ponsel mengirim langsung ke bot Telegram milik Anda sendiri dan ke akun email Anda sendiri. Tanpa iklan.

Yang tidak bisa dilakukan:

- MissRelay tidak bisa mengetahui apa pun yang **tidak menampilkan notifikasi** di ponsel. Chat yang dibisukan dan aplikasi yang menyembunyikan pratinjau pesan tidak mengirim isi, atau tidak mengirim apa-apa sama sekali.
- MissRelay tidak bisa mengirim saat ponsel mati atau offline (setelah kembali online, MissRelay mencoba lagi selama beberapa waktu).
- MissRelay tidak bisa membalas. MissRelay hanya memberi tahu.

## 2. Mulai dalam 5 menit

<img src="{{ site.baseurl }}/manual-img/id/1-top.jpg" alt="Mulai dalam 5 menit" width="300">

1. **Izinkan akses notifikasi** · Buka aplikasi, ketuk **Setelan akses notifikasi**, lalu aktifkan MissRelay. Selesai jika bagian atas layar menampilkan "Akses notifikasi diizinkan".
2. **Pilih tempat menerima** · Siapkan Telegram ([bagian 3](#3-menerima-di-telegram)), email ([bagian 4](#4-menerima-lewat-email--pro)), atau keduanya, lalu periksa pengiriman dengan **Kirim pesan uji** / **Kirim email uji**.
3. **Pilih apa yang diteruskan** · Di **Aturan penerusan**, atur panggilan tak terjawab, SMS, dan aplikasi lain ([bagian 5](#5-aturan-penerusan)).
4. **Aktifkan** · Aktifkan **Teruskan otomatis** di bagian bawah, lalu ketuk **Simpan setelan**. Selesai jika muncul "Tersimpan · berlaku untuk notifikasi baru".

Perubahan baru berlaku setelah Anda mengetuk **Simpan setelan**. Menyimpan akan membatalkan notifikasi yang sedang menunggu, dan notifikasi baru mengikuti setelan baru.

## 3. Menerima di Telegram

Anda memerlukan akun Telegram dan **bot** yang hanya Anda gunakan. Membuat bot itu gratis dan hanya butuh satu menit.

### 3-1. Membuat bot

1. Di Telegram, cari **@BotFather** dan buka chat-nya (akun resmi dengan tanda centang biru).
2. Kirim `/newbot`, lalu pilih nama bot dan nama pengguna yang diakhiri `_bot`.
3. Salin **token** yang diberikan BotFather (bentuknya seperti `123456789:AA...`).
   Token berfungsi seperti sandi. Jangan tunjukkan kepada siapa pun.
4. Bot hanya bisa mengirim pesan kepada Anda setelah Anda mengirim pesan lebih dulu. Itu akan Anda lakukan di langkah berikutnya.

### 3-2. Menambahkannya ke aplikasi

<img src="{{ site.baseurl }}/manual-img/id/2-telegram-email.jpg" alt="Menambahkannya ke aplikasi" width="300">

1. Aktifkan **Kirim lewat Telegram**.
2. Masukkan **Token bot**.
3. Di **Telegram tempat Anda ingin menerima notifikasi** (ponsel lain atau komputer), buka chat dengan bot Anda dan ketuk **Mulai (/start)** atau kirim pesan apa saja.
4. Di aplikasi, ketuk **Temukan ID chat otomatis**. Akan muncul "Ditemukan: nama" dan kolom **ID chat pribadi** terisi. Pastikan nama itu adalah nama Anda.
5. Ketuk **Kirim pesan uji**. Jika "MissRelay · uji koneksi" masuk di Telegram, berarti sudah berfungsi.
6. Ketuk **Simpan setelan** di bagian bawah untuk menyimpannya.

- Pesan yang dikirim ke bot hanya disimpan di server Telegram selama 24 jam. Ketuk tombolnya tidak lama setelah mengirim pesan.
- Siapa pun bisa mencari nama pengguna bot, jadi mungkin ada orang lain yang mengirim pesan ke bot Anda. Jika beberapa orang mengirim pesan, aplikasi mengisi yang terbaru dan memberi tahu Anda, jadi selalu periksa namanya.
- Jika muncul "Bot ini memakai webhook, jadi chatnya tidak dapat dibaca", bot tersebut sudah dipakai untuk keperluan lain. Buat bot baru khusus untuk notifikasi.
- Untuk memasukkan sendiri: buka `https://api.telegram.org/bot<token>/getUpdates` di browser dan gunakan angka setelah `"chat":{"id":` pada hasilnya.

Token disimpan terenkripsi di ponsel dan tidak ditampilkan lagi ("Token tersimpan · masukkan untuk mengubah"). Masukkan lagi hanya jika ingin mengubahnya.

> Kami menyarankan membaca notifikasi di Telegram pada **perangkat lain** (ponsel lain atau komputer). Jika Anda menerimanya di Telegram pada ponsel yang sama, Anda hanya akan mendapat notifikasi dua kali. Dalam hal itu, aplikasi tidak meneruskan lagi notifikasi yang kembali ([bagian 8](#8-privasi-dan-keamanan)).

## 4. Menerima lewat email · Pro

MissRelay **mengirim email dari akun email Anda sendiri ke diri Anda sendiri** (atau ke alamat lain). Untuk itu Anda memerlukan **sandi aplikasi** untuk akun email tersebut.

### 4-1. Apa itu sandi aplikasi?

Ini bukan sandi yang Anda pakai untuk login. Ini adalah **sandi terpisah yang dibuat layanan email Anda untuk program lain**. Sebagian besar layanan mengharuskan verifikasi 2 langkah aktif sebelum Anda bisa membuatnya. Jika nanti sandi aplikasi itu Anda hapus, MissRelay juga kehilangan akses.

Sandi aplikasi adalah kunci untuk seluruh kotak surat tersebut. Sandi disimpan terenkripsi di ponsel, tetapi kami menyarankan **akun email terpisah khusus untuk notifikasi**.

### 4-2. Persiapan untuk tiap layanan

<img src="{{ site.baseurl }}/manual-img/id/5-mail-providers.jpg" alt="Persiapan untuk tiap layanan" width="300">

Saat Anda memasukkan alamat, layanan dipilih otomatis dan langkah-langkah penyiapan muncul di layar. Gmail ada di urutan pertama, lalu layanan dari negara ponsel Anda.

| Layanan | Yang perlu dilakukan |
|---|---|
| Gmail | Akun Google → Keamanan → aktifkan Verifikasi 2 Langkah, lalu buat **Sandi aplikasi** |
| iCloud | Akun Apple → Masuk dan Keamanan → **Kata Sandi Khusus App** |
| Yahoo | Keamanan akun → Sandi aplikasi |
| AOL | Keamanan akun → Sandi aplikasi |
| Zoho Mail | Dengan verifikasi 2 langkah aktif, Zoho Accounts → Keamanan → sandi khusus aplikasi (akun zoho.com; untuk wilayah lain gunakan Kustom) |
| GMX, WEB.DE | Setelan → POP3 & IMAP: izinkan akses dari program email eksternal; jika verifikasi 2 langkah aktif, gunakan sandi khusus aplikasi |
| T-Online | Setelan login Telekom: sandi untuk program email (E-Mail-Passwort) |
| Yandex | Yandex ID → Keamanan → Sandi aplikasi (untuk Mail), dan di setelan email izinkan akses dari program email |
| Mail.ru | Setelan → Keamanan → Sandi untuk aplikasi eksternal (harus ada nomor telepon yang terhubung) |
| ukr.net | Di setelan email, izinkan akses dari program email (IMAP) |
| Yahoo! JAPAN | Setelan email → izinkan akses IMAP/POP/SMTP |
| Naver, Daum, Kakao Mail, Nate (Korea) | Di setelan email, aktifkan IMAP/SMTP; Naver, Daum, dan Kakao juga memerlukan sandi aplikasi setelah verifikasi 2 langkah |
| Kustom | Email kantor dan lainnya. Masukkan alamat server, port, dan enkripsi (465 TLS sejak awal / 587 STARTTLS) |

**Tidak didukung:** Akun Outlook, Hotmail, dan Microsoft 365 kantor memblokir login dengan sandi aplikasi, jadi tidak bisa digunakan. Server email tanpa enkripsi juga tidak akan dihubungkan.

### 4-3. Menambahkannya ke aplikasi

1. Aktifkan **Kirim lewat email**.
2. Masukkan **Alamat pengirim (akun login)** dan **Sandi aplikasi**. Jika sandi aplikasi berisi spasi, Anda bisa memasukkannya apa adanya.
3. Kosongkan **Penerima** untuk mengirim ke diri sendiri.
4. Periksa pengiriman dengan **Kirim email uji**. Periksa juga folder spam.

**Subjek email adalah baris pertama** dari teks yang diteruskan, dan isi email adalah sisanya. Nama pengirim ditampilkan sebagai "MissRelay".

## 5. Aturan penerusan

### 5-1. Panggilan tak terjawab

<img src="{{ site.baseurl }}/manual-img/id/3-rules.jpg" alt="Panggilan tak terjawab" width="300">

| Setelan | Penjelasan | |
|---|---|---|
| Langsung teruskan panggilan tak terjawab | Mengirim begitu aplikasi telepon default menampilkan notifikasi panggilan tak terjawab | |
| Sertakan penelepon | Nama jika nomornya ada di kontak, jika tidak, nomornya | |
| Awalan nomor yang diabaikan | Mis. `0800,0809`. Panggilan tak terjawab dari nomor yang diawali angka ini tidak diteruskan | Pro |

- Aturan abaikan hanya berlaku untuk panggilan tak terjawab.
- Nomor yang tersimpan di kontak hanya muncul sebagai nama di notifikasi aplikasi telepon, jadi aturan abaikan tidak bisa menyaringnya. Gunakan aturan abaikan untuk nomor yang tidak ada di kontak.
- Menampilkan nomor, bukan nama kontak, untuk panggilan tak terjawab memerlukan izin log panggilan, jadi fitur ini tidak ada di versi 1.0.
- Panggilan yang tidak dijawab dan yang ditolak tidak dibedakan (mengikuti notifikasi aplikasi telepon).

### 5-2. SMS (aplikasi SMS default)

| Setelan | Penjelasan | |
|---|---|---|
| Jangan teruskan / Langsung teruskan / Teruskan jika belum dibaca | Lihat [5-4](#5-4-langsung-teruskan-dan-teruskan-jika-belum-dibaca) | |
| Tunggu (menit) | Berapa lama mode Teruskan jika belum dibaca menunggu, 1–1440 menit | |
| Sertakan pengirim | Nama kontak atau nomor | |
| Tampilkan nomor, bukan nama | Mengirim nomor meskipun kontaknya tersimpan (tanpa izin tambahan) | Pro |
| Sertakan isi | Ikut mengirim teks pesan | |

### 5-3. Aplikasi lain (WhatsApp, Signal, LINE, dan lainnya)

<img src="{{ site.baseurl }}/manual-img/id/4-apps.jpg" alt="Aplikasi lain (WhatsApp, Signal, LINE, dan lainnya)" width="300">

1. Ketuk **Pilih aplikasi** dan pilih aplikasi yang notifikasinya ingin Anda terima. Aplikasi yang baru-baru ini menampilkan notifikasi pesan ada di paling atas, dengan tanda "pesan terbaru".
2. Semua aplikasi yang dipilih **memakai bersama** aturan di bawah (mode penerusan, waktu tunggu, pengirim, isi).

| Setelan | Penjelasan | |
|---|---|---|
| 1 aplikasi | | Gratis |
| 2 aplikasi atau lebih | | Pro |
| Sertakan pengirim | Ditambah nama chat untuk chat grup | |
| Sertakan isi | Teks pesan | |
| Teruskan juga notifikasi selain pesan dari aplikasi yang dipilih | Secara default hanya notifikasi pesan yang dikirim. Aktifkan ini untuk ikut mengirim notifikasi lain dari aplikasi tersebut (mis. email baru di aplikasi email) | Pro |

- Sebagian besar messenger **tidak memberikan nomor telepon**, jadi hanya nama yang dikirim.
- Balasan Anda sendiri tidak diteruskan.
- Pesan dari chat yang sama yang sudah diteruskan tidak dikirim lagi; hanya pesan baru yang dikirim.

### 5-4. Langsung teruskan dan Teruskan jika belum dibaca

- **Langsung teruskan** · Mengirim saat notifikasi muncul.
- **Teruskan jika belum dibaca** · Mengirim hanya jika notifikasi **masih ada** setelah **waktu tunggu** habis. Jika sebelum itu Anda membaca pesannya atau menutup notifikasinya, tidak ada yang dikirim.
  - Sangat berguna untuk messenger yang menghapus notifikasi di ponsel saat Anda membaca chat di komputer.
  - Saat ponsel dalam mode hemat baterai, pengiriman bisa terlambat beberapa menit.

### 5-5. Baterai

Aktifkan **Beri tahu saat baterai lemah**, pilih level di samping **Beri tahu pada** (20% dan 10% aktif secara bawaan), lalu ketuk **Simpan setelan**.

- Setiap level dikirim **sekali saja** per pengosongan. Jika baterai naik turun di sekitar 20%, tidak dikirim lagi.
- Tidak ada yang dikirim saat mengisi daya. Setelah diisi 10% di atas suatu level (misalnya sampai 30% untuk level 20%), level itu bisa dikirim lagi.
- **Beri tahu saat terisi penuh** mengirim satu pesan per pengisian. Ponsel yang berhenti mengisi lebih awal untuk melindungi baterai mungkin tidak pernah melaporkan penuh.
- Ponsel memberi tahu MissRelay setiap kali baterai berubah. Aplikasi tidak memeriksa secara berkala, jadi hampir tidak memakai baterai.
- Pemberitahuan baterai gratis dan dikirim ke chat Telegram atau email yang sama, hanya saat **Teruskan otomatis** aktif.

```
Baterai lemah · 10%
```

## 6. Tampilan pesan yang diteruskan

Baris pertama berbentuk `jenis · pengirim · nama chat`, dan isinya dimulai di baris berikutnya (hanya item yang Anda aktifkan yang disertakan).

```
SMS · Budi Santoso
Rapatnya dipindah ke jam 15.00
```
```
WhatsApp · Sari · Keluarga
Sari: Makan malam jam 7?
```
```
Panggilan tak terjawab · +62 800-0000-0000
```

- Notifikasi Teruskan jika belum dibaca dengan pengirim dan isi sama-sama nonaktif tampil seperti `SMS · ada notifikasi belum dibaca`.
- Jika notifikasi dikirim lebih dari 5 menit setelah notifikasi aslinya masuk, waktu aslinya ditambahkan di akhir baris pertama, seperti `· diterima 14.10` (beserta tanggal jika bukan hari ini).
- Untuk aplikasi lain, nama aplikasi menggantikan jenisnya (mis. `WhatsApp · ...`).

## 7. Membaca baris status

Hasil terakhir ditampilkan di bawah setelan Telegram dan email.

| Yang ditampilkan | Artinya |
|---|---|
| terkirim | Sudah terkirim |
| coba lagi dalam N mnt | Gagal (misalnya karena masalah jaringan) dan akan dicoba lagi setelah 1, 5, 15, dan 30 menit |
| dihentikan | Terjadi kesalahan yang tidak akan teratasi dengan mencoba lagi (token, sandi, dan sebagainya), jadi pengiriman dihentikan |
| kedaluwarsa setelah 1 jam | Tidak bisa dikirim selama lebih dari satu jam, jadi pengiriman dibatalkan |
| respons hilang · mungkin terkirim ganda | Sudah dikirim tetapi konfirmasinya tidak kembali. Notifikasi yang sama mungkin masuk dua kali |
| Terakhir diabaikan · panggilan tak terjawab … | Cocok dengan nomor yang diabaikan, jadi tidak dikirim |
| Pantulan terakhir yang dilewati · … | Pesan yang diteruskan kembali ke ponsel ini sebagai notifikasi, jadi tidak dikirim lagi |

## 8. Privasi dan keamanan

- MissRelay **tidak punya server.** Ponsel mengirim langsung ke server Telegram atau server email Anda.
- Jika Anda mengaktifkan pengirim atau isi, informasi itu **tersimpan di chat Telegram atau kotak surat penerima.** Jika dinonaktifkan, hanya fakta seperti "ada SMS masuk" yang dikirim.
- Token bot dan sandi aplikasi dienkripsi dengan penyimpanan aman ponsel (Android Keystore).
- Isi notifikasi tidak disimpan di ponsel. Hanya waktunya yang dicatat, untuk mengetahui pesan mana yang sudah dikirim.
- Untuk daftar "pesan terbaru", hanya **nama aplikasi dan waktu** notifikasi pesan yang dicatat (disimpan 30 hari, tidak pernah dikirim ke mana pun).
- Jika pesan yang diteruskan kembali sebagai notifikasi di Telegram atau aplikasi email di ponsel ini, pesan itu tidak dikirim lagi. Untuk itu, baris pertama pesan yang dikirim dalam 10 menit terakhir disimpan sebentar hanya di memori.
- Tanpa iklan dan tanpa alat analitik.
- Di Android 15 dan yang lebih baru, isi notifikasi yang sensitif seperti kode verifikasi bisa disembunyikan dari aplikasi lain. Dalam hal itu, notifikasi dikirim tanpa isi.

## 9. Menjeda dan menonaktifkan

- **Hentikan penerusan otomatis sekarang** · Langsung berhenti dan membatalkan semua notifikasi yang menunggu serta percobaan ulang.
- Nonaktifkan **Teruskan otomatis** lalu ketuk **Simpan setelan** · Hasilnya sama.
- Untuk berhenti sepenuhnya, nonaktifkan **akses notifikasi** MissRelay di setelan ponsel, atau hapus instalan aplikasi.
- Tombol uji tetap berfungsi meskipun penerusan otomatis nonaktif.

## 10. Bahasa

<img src="{{ site.baseurl }}/manual-img/id/6-languages.jpg" alt="Bahasa" width="300">

Di **Bahasa** di bagian atas layar setelan, pilih Default sistem atau salah satu dari 12 bahasa (English, Español, Português (Brasil), Français, Deutsch, Türkçe, Русский, Українська, Bahasa Indonesia, Tiếng Việt, 한국어, 日本語). Teks yang diteruskan (seperti "SMS" dan "Panggilan tak terjawab") juga mengikuti bahasa ini. Di Android 12 dan yang lebih lama, aplikasi mengikuti bahasa ponsel.

## 11. Gratis dan Pro

| | Gratis | Pro |
|---|---|---|
| Panggilan tak terjawab, SMS | ✓ | ✓ |
| Aplikasi lain | 1 | Tanpa batas |
| Menerima di Telegram | ✓ | ✓ |
| Menerima lewat email, juga bersamaan dengan Telegram | | ✓ |
| Langsung teruskan / jika belum dibaca | ✓ | ✓ |
| Sertakan pengirim dan isi | ✓ | ✓ |
| Pemberitahuan baterai | ✓ | ✓ |
| Nomor sebagai ganti nama, nomor yang diabaikan | | ✓ |
| Teruskan notifikasi selain pesan | | ✓ |

Pro adalah pembelian sekali bayar. Dengan akun Google yang sama, Pro dipulihkan otomatis setelah instal ulang atau di ponsel baru. Jika Anda kembali ke versi gratis, setelan Pro Anda tidak dihapus; setelan itu tetap nonaktif dan kembali seperti semula saat Anda membeli lagi.

## 12. Pemecahan masalah

**Pesan uji tidak masuk (Telegram)**
- "Gagal mengirim · periksa jaringan dan token": salin token lagi dan masukkan ulang. Periksa juga koneksi internet Anda.
- "Gagal mengirim · HTTP 400/403": ID chat salah, atau Anda belum mengetuk **Mulai (/start)** di chat dengan bot. Coba isi ulang dengan **Temukan ID chat otomatis**.

**Email uji tidak masuk**
- "login gagal · periksa alamat dan sandi aplikasi": pastikan yang Anda masukkan adalah **sandi aplikasi**, bukan sandi biasa.
- "login ditolak · periksa setelan SMTP akun": Naver, Daum, Kakao, dan Nate memerlukan IMAP/SMTP diaktifkan di setelan email.
- "koneksi aman gagal": periksa alamat server, port, dan enkripsi yang Anda masukkan untuk Kustom.
- Periksa folder spam.

**Penerusan otomatis tidak masuk**
- Pastikan bagian atas layar menampilkan "Akses notifikasi diizinkan", **Teruskan otomatis** di bagian bawah aktif, dan Anda sudah mengetuk **Simpan setelan**.
- Dengan Teruskan jika belum dibaca, pastikan Anda tidak membuka atau menutup notifikasi dalam waktu tunggu.
- Pastikan aplikasi tersebut menampilkan notifikasi di ponsel. Chat yang dibisukan tidak diteruskan.
- Untuk aplikasi lain, pastikan Anda sudah memilih aplikasi itu di **Pilih aplikasi**.
- Di beberapa ponsel, penghemat baterai bisa memblokir proses di latar belakang. Mengatur Setelan ponsel → Aplikasi → MissRelay → Baterai ke **Tidak dibatasi** mungkin membantu.

**Notifikasi yang sama masuk dua kali**
- Jika baris status menampilkan "respons hilang · mungkin terkirim ganda", notifikasi dikirim ulang karena masalah jaringan.
- Jika Telegram dan email sama-sama aktif, Anda menerima satu dari masing-masing.

**Nomor tidak tampil sebagai ganti nama**
- Sebagian besar aplikasi messenger tidak memberikan nomor.
- Di versi 1.0, panggilan tak terjawab dari kontak tersimpan menampilkan nama (beralih ke nomor belum tersedia).

## 13. Batasan yang diketahui

- MissRelay bekerja berdasarkan notifikasi, jadi tergantung merek ponsel dan versi aplikasi, ada kemungkinan sesuatu terlewat atau salah dikenali. MissRelay sudah diperiksa di Galaxy S20 FE (Android 13) dengan Samsung Phone, Samsung Messages, dan KakaoTalk.
- Setelah ponsel dimulai ulang, atau jika aplikasi dihentikan paksa, notifikasi yang menunggu dan percobaan ulang bisa hilang.
- Jika beberapa panggilan tak terjawab digabung menjadi satu notifikasi ("3 panggilan tak terjawab"), hanya yang terbaru yang digunakan.

## 14. Hubungi kami

Kirim pertanyaan, laporan bug, saran, dan perbaikan terjemahan lewat [GitHub Issues](https://github.com/textrix/missrelay-pub/issues/new/choose). Pilih formulir yang sesuai dan isi semua kolom. Anda boleh menulis dalam bahasa Indonesia.

Issue dapat dilihat siapa saja. Jangan pernah memposting hal berikut; ganti dengan `xxx`, termasuk di tangkapan layar: token bot, sandi aplikasi, ID chat pribadi, alamat email, nomor telepon, nama kontak, isi pesan.

Untuk hal yang tidak bisa dibagikan secara publik, gunakan alamat email di [Kebijakan Privasi (bahasa Inggris)](https://textrix.github.io/missrelay-pub/privacy/).
