# AGENTS.md — aquadest.my.id

Repo ini adalah web live https://aquadest.my.id (Cloudflare Pages proyek
`aquadest-git`, branch `main`). Push ke `main` = langsung terbit otomatis
lewat Cloudflare. https://aquadest.github.io dan https://aquadest.pages.dev
hanya cadangan lama.

## Batas kerja Codex

- Codex boleh mengedit `index.html` (halaman utama) dan
  `portofolio/index.html`.
- File lain (`404.html`, `_redirects`, `sitemap.xml`, `robots.txt`,
  `og.jpg`) jangan diubah kecuali pemilik repo memerintahkan secara
  eksplisit dalam sesi itu.
- Selalu `git pull` sebelum mulai edit, supaya tidak menimpa perubahan
  terbaru (Aquadest juga mengedit repo ini).

## Struktur halaman

- Tiap halaman adalah satu file mandiri: CSS dan JS inline.
- Gambar dan musik tertanam sebagai base64 dalam konstanta di akhir file,
  dirujuk dari HTML lewat placeholder, lalu diganti oleh skrip kecil di
  akhir file. Jangan menghapus mekanisme ini; kalau menambah gambar, tanam
  sebagai konstanta baru dan rujuk dengan placeholder-nya.

## Aturan isi

- Jangan mengubah atau menghapus skrip GoatCounter (analitik kunjungan dan
  penanda klik tombol).
- Email **halo@aquadest.my.id** boleh tampil (kartu Email di bagian Media
  sosial halaman utama). Jangan menampilkan alamat email lain.
- Jangan menambah formulir kontak; kontak hanya lewat tombol media sosial,
  email di atas, QRIS, dan Saweria yang sudah ada.
- Jangan memasukkan nama asli pemilik, nomor telepon, atau data pribadi lain
  ke repo publik ini; identitas publiknya "Aquadest" (@aquadestx).
- Alamat pendek `/yt`, `/ig`, `/tt`, `/fb`, `/threads`, `/saweria` diatur
  di `_redirects`; jangan membuat halaman dengan nama-nama itu.

## Selesai kerja

- Redesign besar: buat dulu sebagai varian, tunjukkan pratinjau/screenshot
  ke pemilik, dan jangan commit/push sebelum pemilik menyetujui desainnya.
  Versi lama harus tetap bisa dikembalikan (riwayat Git adalah backup-nya).
- Pastikan `git diff --stat` hanya menunjukkan file yang memang diminta
  diubah (dan `AGENTS.md` hanya bila memang diminta diubah).
- Commit dengan pesan singkat berbahasa Indonesia, lalu push ke `main`.
  Cloudflare menerbitkannya otomatis; tidak perlu deploy manual.
- Laporkan hash commit dan ringkasan perubahan ke pemilik.
