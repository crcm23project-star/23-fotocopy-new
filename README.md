# Kelola Usaha Fotokopi & ATK

Aplikasi web statis (satu file `index.html`, tanpa build) untuk kasir, stok, opname, laporan, dan cetak struk usaha fotokopi/ATK/kuota. Bisa dipasang di layar utama HP (PWA).

## Isi folder
- `index.html` – aplikasi
- `manifest.webmanifest`, `sw.js`, `icon*.png/svg` – agar bisa di-install & jalan offline
- `vercel.json` – konfigurasi Vercel

## Deploy: GitHub + Vercel
1. Buat repository baru di GitHub (mis. `kelola-usaha`), lalu upload semua file di folder ini ke root repo.
   Atau lewat terminal:
   ```bash
   git init && git add . && git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/kelola-usaha.git
   git push -u origin main
   ```
2. Buka https://vercel.com/new → **Import** repo tadi.
3. Framework Preset: **Other**. Build Command & Output Directory dikosongkan. Klik **Deploy**.
4. Selesai. Alamat `https://nama-proyek.vercel.app` bisa dibuka dari HP, tablet, atau komputer. Setiap `git push` ke `main` otomatis deploy ulang.

## Catatan penting
- **Sinkronisasi antar perangkat** memakai Firebase (login email + Firestore). Ikuti `PANDUAN-FIREBASE.md` dan isi `firebase-config.js`. Sebelum diisi, aplikasi berjalan dalam mode lokal (localStorage).
- Tombol **Unduh backup / Pulihkan** di tab Strategi tetap tersedia sebagai cadangan.
- Cetak Bluetooth (Web Bluetooth) hanya jalan di Chrome Android, dan butuh HTTPS (sudah otomatis di Vercel). Di iPhone/Safari fitur ini tidak tersedia; struk hanya bisa dilihat lewat Pratinjau.
- Untuk memasang di HP: buka di Chrome → menu ⋮ → **Tambahkan ke layar utama** (di iPhone: Safari → Bagikan → Add to Home Screen).
