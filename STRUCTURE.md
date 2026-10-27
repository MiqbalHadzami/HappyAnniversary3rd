# Struktur frontend

- `index.html`: struktur halaman, PIN, sambutan, section, dan lightbox.
- `css/style.css`: styling, layout HP, warna tema, font, dan animasi CSS.
- `js/config.js`: nama pasangan, PIN, tanggal, cerita, foto/video, surat, dan musik.
- `js/main.js`: render konten, tombol, lightbox, musik, AOS, Lenis, dan animasi.
- `album/` dan `jejakwaktu/`: media yang digunakan halaman.

Untuk mengganti konten client, edit `js/config.js`. Untuk mengganti tampilan,
edit `css/style.css`. Beberapa atribut `style` khusus elemen tetap berada di
HTML atau template JavaScript agar pemisahan ini mempertahankan tampilan awal.

Script dimuat berurutan: Lenis, AOS, `js/config.js`, lalu `js/main.js`.
Tidak perlu npm atau build tambahan. Jalankan melalui Live Server atau deploy
folder ini ke Vercel. Sertakan folder `css/` dan `js/` saat push.

Pemeriksaan lokal: `python verify_media.py`.
