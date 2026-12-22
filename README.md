# PowerLand Website

Website demo statis untuk PowerLand (Dynamic Island untuk Windows) by MAN STUDIO. Tanpa build, tanpa dependensi.

## Isi folder
- `index.html` : seluruh halaman (demo kapsul interaktif, daftar fitur + preview, kalkulator live, pemilih warna, FAQ, info owner)
- `assets/` : logo, foto owner, favicon

## Link unduhan (sudah terpasang)
Saat ini mengarah ke https://www.mediafire.com/file/bdup9s0sk41o43k/PowerLand.exe/file

## Mengganti link MediaFire
1. Upload `PowerLand.exe` ke MediaFire, lalu salin link berbagi (share link).
2. Buka `index.html`, cari baris `const DOWNLOAD_URL=''` di bagian paling bawah, tempel link di antara tanda kutip.
3. Semua tombol Unduh otomatis memakai link itu dan terbuka di tab baru.

Catatan: link berbagi MediaFire membuka halaman MediaFire dulu, pengunjung masih perlu menekan tombol Download di sana.
Browser tidak mengizinkan unduhan otomatis dari domain lain.

SHA-256 dan ukuran file di halaman (180 MB) dihitung dari PowerLand.exe versi saat website dibuat.
Kalau kamu mengunggah versi .exe yang berbeda, ubah ukuran dan SHA-256 di `index.html` (cari teks `180 MB` dan `SHA-256`).

## Deploy
Folder ini kecil, jadi bisa langsung ke Vercel (`vercel --prod`), Netlify (drag & drop), atau GitHub Pages.
