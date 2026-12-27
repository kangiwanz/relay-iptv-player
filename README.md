# Relay — Personal IPTV Player

Relay adalah aplikasi web satu file untuk memutar playlist IPTV M3U/M3U8 milik pengguna sendiri atau dari penyedia yang memberikan izin akses.

> **AI-assisted project.** Prototype ini dibuat dan dikembangkan dengan bantuan AI, lalu ditinjau sebagai proyek portfolio. Tidak ada playlist, daftar channel, akun, token, atau kredensial yang disertakan.

## Fitur

- Import playlist `.m3u` / `.m3u8` dari file lokal, maksimal 5 MB.
- Tempel isi playlist secara manual.
- Membaca nama channel, `group-title`, dan `tvg-logo`.
- Pencarian channel.
- Filter berdasarkan grup.
- Pemutaran HLS melalui [hls.js](https://github.com/video-dev/hls.js) dari CDN, dengan fallback HLS native browser bila tersedia.
- Kontrol putar/jeda, mute/unmute, dan fullscreen.
- Playlist tersimpan di `localStorage` browser pengguna dan dapat dihapus dari antarmuka.
- Pesan kesalahan untuk masalah jaringan, CORS, izin akses, dan codec yang tidak didukung.

## Cara menjalankan

Tidak perlu proses build.

1. Unduh atau clone repository ini.
2. Buka `index.html` di browser modern.
3. Import playlist M3U/M3U8 milikmu sendiri.
4. Cari atau filter channel, lalu klik channel untuk memutar.

Untuk penggunaan yang lebih stabil, file juga dapat disajikan melalui static hosting seperti GitHub Pages.

## Format playlist

Relay membaca struktur M3U standar:

```m3u
#EXTM3U
#EXTINF:-1 group-title="Contoh" tvg-logo="https://example.com/logo.png",Nama Channel
https://example.com/stream.m3u8
```

Contoh di atas hanya menunjukkan format dan bukan sumber siaran.

## Catatan legal dan privasi

- Relay hanya pemutar; aplikasi ini tidak menyediakan konten atau daftar channel.
- Gunakan hanya playlist dan stream yang memang berhak kamu akses.
- Jangan menggunakan Relay untuk membajak layanan berbayar atau mengakses siaran tanpa izin.
- Playlist yang diimpor diproses dan disimpan secara lokal di browser. Relay tidak mengirim playlist ke server Relay.
- Browser tetap menghubungi server stream dan logo yang tercantum di playlist pengguna.
- Beberapa stream dapat gagal diputar karena pembatasan CORS, geo-blocking, codec, DRM, atau izin akses dari penyedia.

## Teknologi

- HTML
- CSS
- JavaScript
- hls.js melalui CDN

## Status

Prototype portfolio. Playback bergantung pada kompatibilitas browser serta kebijakan server stream yang digunakan pengguna.
