# Laporan Maintenance Plant

Halaman pengisian laporan maintenance alat berat. Login dan data diproses oleh Google Apps Script, bukan oleh GitHub.

## Cara memasang

1. Pasang `Kode.gs` di Google Apps Script, lalu buat Deployment sebagai Aplikasi web (Jalankan sebagai: Saya. Akses: Siapa saja).
2. Buka `config.js` di repository ini, klik ikon pensil, lalu ganti `TEMPEL_LINK_EXEC_DI_SINI` dengan link yang berakhiran `/exec`.
3. Buka Settings > Pages. Pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu beberapa menit. Link halaman muncul di bagian atas menu Pages.

## Jangan diunggah ke sini

- `Kode.gs`, karena berisi data unit perusahaan
- File Excel laporan atau database alat
- Username dan password
