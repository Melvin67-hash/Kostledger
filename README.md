KostLedger — Sistem Manajemen & Pembayaran Kos

KostLedger adalah aplikasi web manajemen kos (Boarding House Management & Billing System) yang dirancang untuk mempermudah transparansi tagihan antara penyewa (tenant) dan pemilik kos (owner). Aplikasi ini mencakup alur pembayaran sewa multi-bulan melalui transfer bank maupun QRIS DANA, unggah serta verifikasi bukti pembayaran, hingga pemantauan statistik arus kas dan tunggakan secara terpusat.

Fitur Utama

Portal Penyewa (Tenant Dashboard)

Ringkasan Tagihan & Status Hunian: Menampilkan informasi nomor kamar, tipe kamar, tarif sewa bulanan, tanggal jatuh tempo berikutnya, serta status pembayaran aktif.

Pembayaran Multi-Bulan: Mendukung pembayaran sewa untuk satu maupun beberapa bulan sekaligus dengan pemilihan bulan spesifik dan kalkulasi nominal otomatis.

Metode Pembayaran Fleksibel: Menyediakan detail rekening bank pemilik kos (dilengkapi fitur salin nomor rekening) serta tampilan kode QRIS DANA yang dapat diunduh.

Konfirmasi & Unggah Bukti Bayar: Formulir konfirmasi pembayaran yang mewajibkan pengisian nama pembayar, jumlah bulan, rincian bulan yang dibayar, catatan transaksi, dan lampiran gambar bukti transfer.

Riwayat Transaksi & Kuitansi: Daftar riwayat pembayaran lengkap beserta status verifikasi dan rincian transaksi.

Laporan Keluhan Fasilitas: Sarana pelaporan kerusakan atau kendala fasilitas kamar beserta pemantauan status penanganannya.

Portal Pemilik Kos (Owner Dashboard)

Statistik & Analitik Keuangan: Ringkasan total pemasukan bulanan, total piutang/tunggakan aktif, tingkat okupansi kamar, jumlah transaksi menunggu verifikasi, serta grafik arus kas bulanan.

Pusat Verifikasi Pembayaran: Kotak masuk transaksi yang menampilkan rincian lengkap pembayaran dari penyewa beserta penampil gambar bukti transfer (receipt modal) untuk menyetujui atau menolak pembayaran.

Pelacakan Tunggakan & Jatuh Tempo: Daftar penghuni yang mendekati atau melewati tanggal jatuh tempo, lengkap dengan rincian nominal tunggakan, lama keterlambatan, dan fitur salin pesan pengingat tagihan.

Manajemen Kamar & Metode Pembayaran: Pengelolaan data kamar, data kontrak penghuni, serta pengaturan rekening bank dan kode QRIS DANA yang aktif.

Prinsip Desain & Antarmuka

Clean Financial UI: Mengadopsi tata letak grid yang terstruktur dengan palet warna netral dan kontras yang terukur untuk menjaga keterbacaan data finansial.

Tabular Numerals: Seluruh angka nominal mata uang, tanggal jatuh tempo, dan nomor rekening menggunakan format tabular numbers agar sejajar secara vertikal.

Ikonografi Konsisten: Menggunakan ikon vektor SVG standar dari pustaka ikon resmi (Lucide Icons) tanpa menggunakan emoji di seluruh antarmuka.

Struktur Proyek

kostledger/
├── index.html          # Struktur utama antarmuka dan komponen halaman
├── css/                # Stylesheet dan sistem desain antarmuka
├── js/                 # Logika interaksi, kalkulasi tagihan, dan manajemen state
├── assets/             # Aset gambar contoh QRIS dan dokumen pendukung
└── README.md           # Dokumentasi repositori proyek


Cara Menjalankan Secara Lokal

Clone repositori ini:

git clone https://github.com/username-anda/kostledger.git


Masuk ke direktori proyek:

cd kostledger


Jalankan aplikasi:

Jika menggunakan proyek statis (HTML/CSS/JS), buka file index.html menggunakan ekstensi Live Server di Visual Studio Code atau buka langsung melalui browser.

Jika menggunakan lingkungan berbasis Node.js/React, jalankan perintah instalasi dan server pengembangan:

npm install
npm run dev


Lisensi

Proyek ini dikembangkan untuk kebutuhan pengelolaan properti hunian dan portofolio pengembangan perangkat lunak. Silakan gunakan dan sesuaikan dengan kebutuhan operasional Anda.
