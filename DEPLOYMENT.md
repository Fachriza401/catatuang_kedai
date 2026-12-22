# Deploy ke Vercel

Aplikasi ini berupa halaman HTML statis. Tidak diperlukan proses build atau instalasi dependency.

## Melalui Vercel

1. Pastikan `index.html`, `vercel.json`, dan `DEPLOYMENT.md` sudah di-commit dan di-push ke branch yang dipakai Vercel. Untuk branch `main` pada repository ini, jalankan:

   ```powershell
   git add index.html vercel.json DEPLOYMENT.md
   git commit -m "Prepare static app for Vercel"
   git push origin main
   ```

2. Di Vercel, import repository tersebut atau buka project yang sudah ada, lalu pastikan **Root Directory** menunjuk ke folder yang berisi `index.html`.
3. Biarkan konfigurasi dari `vercel.json` digunakan, lalu deploy ulang branch `main`.

Vercel akan menyajikan `index.html` dari root proyek.

## Catatan penyimpanan

Data aplikasi disimpan di `localStorage` browser, bukan di database server. Data hanya tersedia di browser dan perangkat tempat data dimasukkan, dan tidak otomatis tersinkron ke perangkat lain.
