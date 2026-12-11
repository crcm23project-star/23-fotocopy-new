# Panduan sambung Firebase (sekali saja, ±10 menit, gratis)

1. Buka https://console.firebase.google.com → **Add project** → beri nama (mis. `kelola-usaha`). Google Analytics boleh dimatikan.
2. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable → Save.**
3. **Build → Firestore Database → Create database.** Pilih lokasi terdekat (mis. `asia-southeast2` Jakarta), mulai dengan *production mode*.
4. Tab **Rules** di Firestore: hapus isinya, tempel isi file `firestore.rules`, klik **Publish**.
5. **Project settings (ikon roda gigi) → Your apps → ikon Web `</>`** → daftarkan app → salin objek `firebaseConfig`.
6. Buka file `firebase-config.js`, ganti semua nilai `ISI_...` dengan nilai dari langkah 5. Simpan.
7. `git add . && git commit -m "firebase" && git push` → Vercel otomatis deploy ulang.
8. (Disarankan) Authentication → Settings → **Authorized domains** → tambahkan domain `xxxx.vercel.app` Anda.

## Pemakaian
- Buka aplikasi → di bagian atas muncul kotak login. Tekan **Daftar akun baru** (sekali), lalu di HP/komputer lain tekan **Masuk** dengan email & password yang sama.
- Pertama kali, jika status menunjukkan "Database online masih kosong", tekan **Unggah data perangkat ini**.
- Setelah itu semua perangkat tersinkron otomatis (status: ☁️ Online · tersinkron).
- Jika internet mati, data tetap dicatat di perangkat dan terunggah saat online lagi.

## Catatan
- Satu akun bisa dipakai bersama pegawai di beberapa HP. Untuk membatasi, jangan bagikan password.
- Kuota gratis Firebase (Spark) sangat cukup untuk usaha kecil.
- Jika muncul "Akses database ditolak", Rules di langkah 4 belum terpasang.
