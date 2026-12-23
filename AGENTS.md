# AGENTS.md — aquadest.github.io

Repo ini adalah web live https://aquadest.github.io (GitHub Pages, branch `main`).
Push ke `main` = langsung terbit.

## Batas kerja Codex

- Codex hanya boleh mengedit `portofolio/index.html`.
- Dilarang mengubah `index.html` di root atau file lain apa pun, kecuali
  pemilik repo memerintahkan secara eksplisit dalam sesi itu.
- Selalu `git pull` sebelum mulai edit, supaya tidak menimpa perubahan terbaru.

## Struktur portofolio

- `portofolio/index.html` adalah satu file mandiri: CSS dan JS inline.
- Gambar dan musik tertanam sebagai base64 dalam konstanta `A0`–`A11` di
  akhir file, dirujuk dari HTML lewat placeholder `__A0__`, `__A1__`, dst.,
  lalu diganti oleh skrip kecil di akhir file. Jangan menghapus mekanisme ini;
  kalau menambah gambar, tanam sebagai konstanta baru dan rujuk dengan
  placeholder-nya.
- `A11` adalah foto profil (juga dipakai sebagai favicon dan avatar kontak).

## Aturan isi

- Jangan mengubah atau menghapus skrip GoatCounter (analitik kunjungan dan
  penanda klik tombol).
- Jangan menambah formulir kontak atau menampilkan alamat email; kontak
  hanya lewat tombol media sosial, QRIS, dan Saweria yang sudah ada.
- Jangan memasukkan nama asli pemilik, nomor telepon, atau data pribadi lain
  ke repo publik ini; identitas publiknya "Aquadest" (@aquadestx).

## Selesai kerja

- Redesign besar: buat dulu sebagai varian, tunjukkan pratinjau/screenshot
  ke pemilik, dan jangan commit/push sebelum pemilik menyetujui desainnya.
  Versi lama harus tetap bisa dikembalikan (riwayat Git adalah backup-nya).
- Pastikan `git diff --stat` hanya menunjukkan `portofolio/index.html`
  (dan `AGENTS.md` hanya bila memang diminta diubah).
- Commit dengan pesan singkat berbahasa Indonesia, lalu push ke `main`.
- Laporkan hash commit dan ringkasan perubahan ke pemilik.
