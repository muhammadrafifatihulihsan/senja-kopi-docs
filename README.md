> **Note:** Source code is kept private. This README is adapted from the project repository to share the problem, features, and tech stack. For a live demo or technical walkthrough, reach out via [LinkedIn](https://www.linkedin.com/in/muhammad-rafi-fatihul-ihsan-mrfi/) or email `rafifatihulihsanm@gmail.com`.

# Senja Kopi ☕

Aplikasi kasir & manajemen menu untuk brand kopi **Senja Kopi** - prototipe single-user untuk owner yang mengelola menu dan melayani transaksi langsung dari HP.

## Fitur

- **Kasir (POS)**: pilih menu, keranjang, harga periode Sore/Malam (auto/manual), pembayaran Cash / QRIS / Bayar Nanti.
- **Manajemen Menu**: tambah, edit, hapus, dan aktif/nonaktif menu.
- **Riwayat**: daftar transaksi & pembeli, filter tanggal & status, detail + pelunasan utang.
- **Laporan**: ringkasan keuangan, grafik 7 hari, menu terlaris, pembeli terbanyak, breakdown metode bayar, export Excel.
- **Pengeluaran**: catat & kelola pengeluaran harian.
- **Sinkronisasi Google Sheets**: backup data ke Google Spreadsheet via Apps Script.

## Tech Stack

Expo SDK 54 · React Native 0.81 · TypeScript · Expo Router v6 · Zustand (persist AsyncStorage) · Neumorphism UI · Font Poppins.

## Google Apps Script Setup

Untuk mengaktifkan sinkronisasi ke Google Spreadsheet:

1. Buka file `apps-script.gs` di project ini.
2. Copy seluruh isinya.
3. Buka Google Sheets → Extensions → Apps Script.
4. Hapus isi Code.gs, paste kode dari `apps-script.gs`.
5. Deploy → New deployment → Web app → Execute as: Me → Who has access: Anyone.
6. Copy URL deployment → paste ke `.env` (field `EXPO_PUBLIC_APPS_SCRIPT_URL`).

## Catatan

- Semua data tersimpan lokal (AsyncStorage), tanpa backend database.
- Sinkronisasi ke Google Sheets bersifat satu arah (app → sheets) dan idempoten (tekan sinkron berkali-kali tidak duplikat).
- Aset QRIS memakai `assets/barcode.png` (sampel). Ganti file ini dengan barcode/QRIS asli Anda.
