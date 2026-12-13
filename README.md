# Tournament Hub

## Jalankan untuk uji lokal

Gunakan Node.js 18 atau lebih baru. Di PowerShell, dari folder proyek:

```powershell
npm start
```

Buka `http://localhost:3000/`. Penonton dapat membuka menu utama, bagan, dan rekap juara. Admin memilih **Masuk Admin** untuk mengisi tim, mengatur bagan, dan hasil.

Data otomatis disimpan secara lokal ke `data/tournament.json` di folder proyek ini dan dimuat kembali saat server dijalankan ulang. Untuk mengedit dari HP, sambungkan HP dan komputer ke Wi-Fi yang sama, jalankan `npm start`, lalu buka alamat **For devices on the same Wi-Fi** yang tercetak di terminal VS Code (contoh: `http://192.168.1.10:3000/`). Jika Windows menampilkan izin firewall untuk Node.js, izinkan akses pada jaringan Private.

Gunakan **Keluar Admin** untuk kembali ke mode penonton.

Jangan gunakan alamat Vercel atau `localhost` HP jika ingin menyimpan ke file database VS Code. Vercel tidak dapat menulis ke komputer ini.
