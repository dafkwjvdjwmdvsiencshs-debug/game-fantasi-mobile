# Legenda Lembah Arunika

Prototipe game fantasi 2D top-down berbasis HTML5 Canvas, dibuat ringan dan tanpa pustaka eksternal. Tidak ada unduhan aset atau koneksi internet saat bermain.

## Cara main
1. Ekstrak ZIP ke folder.
2. Buka `index.html` di browser modern. Di HP, buka file itu dari pengelola berkas menggunakan browser yang mendukung JavaScript.
3. Untuk mode offline/PWA yang lebih konsisten, jalankan server lokal dari folder ini (`python3 -m http.server 8000` di komputer), lalu buka `http://localhost:8000`. Di ponsel, hosting folder statis di LAN atau unggah ke hosting statis agar service worker dapat menyimpan cache offline.
4. Tekan **MULAI PETUALANGAN**. Gerakkan karakter dengan joystick sentuh. Di komputer gunakan WASD/panah; klik dua kali untuk bergerak. Dekati NPC lalu tekan **BICARA** (atau E).
5. Gunakan tombol sentuh **Z/C/X/V/F** atau tombol keyboard yang sama. Z/C/V menyerang slime di dekatnya, X dash, F memulihkan HP.
6. Peta untuk teleportasi antarwilayah; pilih **Simpan lokasi sekarang** agar titik kembali tersimpan. Progres disimpan dalam localStorage browser.

## Isi prototipe
- Desa Embun, Kota Awan, Hutan Bisik, dan Padang Rune; warga dengan dialog, idle animation, pohon, rumah, slime yang bisa dilawan.
- Misi perkenalan Mira, XP, level, koin, toko kosmetik/ramuan, event lokal, teleport, save/recall lokasi.
- Pilihan tampilan rambut, baju, celana, aksesori dan gender; grafis rendah/standar.
- Loading screen, joystick dan skill touch controls, cache PWA sederhana melalui `sw.js` bila dijalankan dari HTTP/HTTPS.

## Batasan
Ini game demo/prototipe 2D, bukan RPG online penuh: belum ada server multiplayer, akun/cloud save, audio, animasi sprite kompleks, peta mini, atau konten misi panjang. Kualitas rendah saat ini hanya disimpan sebagai preferensi; pengurangan efek visualnya minimal karena efek sudah ringan. Support perangkat 32-bit bergantung pada browser/OS yang masih mendukung JavaScript modern; tidak disertifikasi untuk semua model/RAM 4 GB. Kinerja dan crash tidak dapat dijamin, karena berbeda antarperangkat dan browser. Jangan tutup browser sebelum progres tersimpan; progres lokal dapat hilang jika data situs dihapus.