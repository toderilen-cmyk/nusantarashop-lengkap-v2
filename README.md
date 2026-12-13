# Aplikasi Penjualan & Manajemen Diler Motor Berbasis Cloud (Struktur Modular)

Struktur file di dalam repositori ini dipisahkan secara modular agar mudah dikelola dan dikembangkan di GitHub:

- `index.html` — Struktur halaman utama, dashboard, tabel master motor, transaksi, dan template cetak laporan PDF.
- `style.css` — Pengaturan tampilan kustom dan mode cetak laporan (`@media print`).
- `data.js` — Konfigurasi aplikasi, daftar cabang/kategori, serta dataset awal unit motor dan transaksi.
- `app.js` — Logika autentikasi login, operasi CRUD, perhitungan stok otomatis, grafik Chart.js, dan sinkronisasi Cloud (`localStorage`).
- `README.md` — Dokumentasi proyek dan panduan deployment ke GitHub Pages.

## Cara Menjalankan di GitHub & Cloud (GitHub Pages)
1. Unggah seluruh file (`index.html`, `style.css`, `data.js`, `app.js`, dan `README.md`) ke dalam satu folder root repositori GitHub Anda.
2. Buka menu **Settings > Pages** pada repositori GitHub.
3. Pada bagian **Source**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
4. Aplikasi siap diakses secara online melalui alamat `https://<username-anda>.github.io/<nama-repositori>/`.
