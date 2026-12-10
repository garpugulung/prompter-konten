# Prompter Rekam

Perekam video di browser dengan teleprompter. Ada dua mode:

- **Poin + timer**: susun rundown berupa segmen (misalnya Pembukaan, Isi, Penutup). Tiap segmen berisi poin-poin dengan durasinya masing-masing. Saat merekam, poin yang sedang aktif tampil besar di dekat kamera bersama sisa waktunya.
- **Naskah penuh**: teks naskah bergulir otomatis dengan kecepatan yang bisa diatur.

Semuanya berjalan di browser. Tidak perlu server, tidak ada yang diunggah ke mana pun, dan videonya langsung diunduh ke komputermu.

## Fitur

- Segmen dan poin bisa diurutkan ulang, durasi diisi `0:30` atau `1:30`, total waktu dihitung otomatis
- Timer kuning saat sisa waktu tinggal 10 detik atau kurang, merah dengan tanda `+` saat waktunya lewat
- Pindah ke poin berikutnya bisa manual atau otomatis
- Mode **Latihan** (tanpa merekam) dan **Rekam** dengan hitung mundur 3-2-1
- Format video horizontal 16:9 atau vertikal 9:16 (potong tengah), kualitas 720p atau 1080p
- Hasil rekaman berformat MP4 (atau WebM, tergantung browser), plus daftar penanda waktu tiap poin dalam format chapter YouTube
- Pengaturan ukuran huruf, posisi prompter (atas, tengah, bawah), dan teks terbalik untuk kaca teleprompter
- Ekspor dan impor rundown sebagai file JSON. Rundown juga tersimpan otomatis di browser
- Teks prompter tidak ikut terekam di video

## Pintasan keyboard (di Studio)

| Tombol | Fungsi |
|---|---|
| Spasi | Jeda / lanjut |
| → atau Page Down | Poin berikutnya |
| ← atau Page Up | Poin sebelumnya |
| ↑ / ↓ | Kecepatan gulir naskah |
| R | Mulai rekam |
| Esc | Selesai |

Tombol Page Up/Down membuat presentation clicker juga bisa dipakai untuk pindah poin.

## Cara pakai

**Lewat GitHub Pages (disarankan):** buka *Settings → Pages* di repo ini, pilih *Deploy from a branch*, branch `main`, folder `/ (root)`, lalu simpan. Setelah beberapa menit aplikasinya bisa dibuka di `https://<username>.github.io/<nama-repo>/`. Halaman GitHub Pages berjalan lewat HTTPS, jadi browser bisa meminta izin kamera dan mikrofon.

**Lokal:** unduh `index.html`, lalu buka dengan Chrome atau Edge.

Browser yang disarankan: Chrome atau Edge versi terbaru. Safari dan Firefox mungkin bisa, tapi format videonya bisa berbeda.

## Catatan

- Rundown disimpan di `localStorage` browser, jadi hanya ada di browser dan perangkat yang kamu pakai. Pakai Ekspor/Impor untuk memindahkannya.
- Saat merekam format vertikal, tab browser harus tetap aktif (jangan diminimalkan), karena gambar dipotong frame demi frame.
- Font dimuat dari Google Fonts. Kalau sedang offline, tampilan memakai font bawaan sistem.
