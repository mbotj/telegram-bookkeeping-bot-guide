# Telegram Bot pembukuan · Panduan penggunaan

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · **Bahasa Indonesia** · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Catatkan pendapatan dan pengeluaran kelompok dengan nama. Lihat buku besar dan tata izin dan pengaturan bot di dashboard khusus.

[Halaman produk](https://krgbot.com/intl/id/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_id) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Semua bot](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/id.md)

## Fitur

- Catatkan pendapatan, pengeluaran, nama dan catatan. Hitung jumlah sebelum merekam jika diperlukan.
- Lihat semua entri, 1 sampai 7 hari terakhir atau rekaman untuk nama tertentu.
- Batalkan entri terakhir atau hapus buku besar grup yang dipilih. Pralihat dan konfirmasi aksi web terlebih dahulu.
- Atur operator dan kontrol akses dan izin buku besar oleh kelompok.
- Sunting nama bot dan perintah. Bot dan situs web berbagi satu buku besar.

## Panduan penggunaan

### 1. Operasi harian

Tambahkan bot dengan izin mengirim pesan. Pemilik memulai lewat 开始记账; operator lain perlu izin. +100#货款 mencatat masuk, -50#运费 keluar, +1000 张三 menurut nama. +89\*6.3#货款 menghitung dan mencatat; 2+5\*3 hanya menghitung. Periksa jumlah, catatan dan total balasan.

### 2. Pesan dan pengaturan

查账 menampilkan semua, 查账3 tiga hari terakhir, 查账/张三 mencari nama atau catatan; rentang 1–7 hari. Perintah dapat diubah di pengaturan; gunakan nilai tersimpan. /start dan /help muncul di menu jika format valid; perintah Tionghoa dikirim langsung tanpa garis miring tambahan. Mengisi perintah web hanya menyiapkan, tidak menjalankan.

### 3. Pemeriksaan dan izin

Pilih grup atau masukkan ID terverifikasi, isi arah, jumlah, catatan dan pengali opsional, pratinjau perintah asli lalu konfirmasi. Hasil web hanya di ruang kerja tanpa pesan grup tambahan. 撤回 menghapus catatan terakhir; 清账 mengosongkan grup terpilih. Operator grup tidak dapat mengosongkan buku atau mengelola akses. Beri kunci individual hanya ke staf berwenang; kunci dicabut berhenti bekerja. Status antre belum berarti selesai.

## Pertanyaan umum

### Apakah perintah web mengirim pesan ke kelompok?

Hasilnya hanya muncul di dashboard. Tidak ada pesan tambahan yang dikirim ke kelompok.

### Kenapa buku besar kelompok hilang?

Tambahkan bot ke kelompok. Pemilik atau operator yang diizinkan harus mulai merekam entri. Lalu isi ulang daftar kelompok.

### Dapatkah operator kelompok mengelola setiap kelompok?

Mereka hanya bisa mengakses kelompok yang telah ditentukan. Mereka tidak dapat menghapus buku besar, mengubah pengaturan global atau mengelola izin.

### Apakah data dibagikan dengan bot yang semuanya dalam satu?

Tidak. Setiap bot akuntansi memiliki buku besar dan izinnya sendiri.
