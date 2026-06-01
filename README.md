# 🎈 Kado Ulang Tahun Web (1 Tahun)

Sebuah aplikasi web presentasi interaktif dan manis yang dibuat khusus untuk merayakan ulang tahun pertama bayi. Aplikasi ini memutar lagu latar belakang secara otomatis dan menampilkan slide foto perjalanan dari usia 1 bulan hingga 12 bulan (1 tahun) beserta lirik yang tersinkronisasi.

## ✨ Fitur Utama

- **Animasi Dinamis:** Balon terbang, awan bergerak, kendaraan berlalu lalang, bayi merangkak (👶), dan kembang api meriah menghiasi latar belakang.
- **Efek Karaoke (Lirik Tersinkronisasi):** Lirik lagu muncul layaknya mesin tik secara otomatis mengikuti ritme lagu.
- **Bingkai Foto Realistis:** Foto-foto bulan-ke-bulan (1-12) ditampilkan dalam bingkai gaya polaroid yang melayang halus.
- **Kolase Kejutan:** Di akhir slide, terdapat kolase animasi dan ucapan doa khusus dari Ayah & Ibu.
- **Alat Sinkronisasi Waktu (`sync.html`):** Alat bawaan yang sangat memudahkan untuk mengatur waktu lirik. Cukup dengarkan lagu, tekan *spasi*, dan timing akan tersimpan otomatis di *browser* Anda!

## 📂 Struktur Proyek

- `index.html` - Halaman utama presentasi yang menampilkan slide, musik, dan animasi.
- `sync.html` - Alat khusus untuk mengatur sinkronisasi/timing lirik secara langsung.
- `song.mp3` - File audio lagu ulang tahun yang diputar di latar belakang.
- `1-bulan.jpeg` s/d `12-bulan.jpeg` - File foto-foto bayi diletakkan langsung di dalam direktori proyek utama.

## 🚀 Cara Menggunakan

1. **Jalankan Aplikasi:**
   Buka file `index.html` menggunakan browser modern apa pun (Chrome, Safari, Edge, dll). Tidak perlu server, aplikasi ini berjalan sempurna secara lokal!

2. **Atur Timing Lirik:**
   Jika lirik dan lagu tidak pas, klik ikon **Gear (⚙️)** di pojok kiri atas pada layar awal, atau buka langsung `sync.html`. Putar lagunya, tekan tombol atau spasi setiap kali lirik baru diucapkan. Setelah selesai, timing akan disimpan langsung secara *magic* ke browser Anda dan siap digunakan di `index.html`.

3. **Ganti Foto & Musik:**
   - Siapkan foto bayi potret (tegak) dan beri nama `1-bulan.jpeg`, `2-bulan.jpeg`, dst., lalu letakkan di dalam folder yang sama dengan file `index.html`.
   - Ganti file `song.mp3` dengan lagu pilihan Anda.

## 📱 Responsivitas
Antarmuka web telah dirancang untuk berjalan mulus di perangkat *mobile* (smartphone) maupun *desktop*, memastikan momen berharga tetap terlihat manis di layar mana saja.
