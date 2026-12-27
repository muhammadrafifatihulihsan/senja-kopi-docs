> **Note:** Source code is kept private. Below is the project overview adapted from its repository (with original badges, icons, and previews). For a demo or technical walkthrough, contact me on [LinkedIn](https://www.linkedin.com/in/muhammad-rafi-fatihul-ihsan-mrfi/) or `rafifatihulihsanm@gmail.com`.

<p>
  <img src="https://img.shields.io/badge/React%20Native-Expo%2054-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/State-Zustand-443E38?style=flat-square" alt="Zustand" />
  <img src="https://img.shields.io/badge/Backup-Google%20Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white" alt="Google Sheets" />
</p>

## Preview

| Kasir / POS | Riwayat / Transaksi | Laporan |
| :---: | :---: | :---: |
| <img src="assets/senja_kopi_ui_1.jpeg" width="230" alt="Senja Kopi UI 1" /> | <img src="assets/senja_kopi_ui_2.jpeg" width="230" alt="Senja Kopi UI 2" /> | <img src="assets/senja_kopi_ui_3.jpeg" width="230" alt="Senja Kopi UI 3" /> |

# Senja Kopi ☕

Aplikasi kasir & manajemen menu untuk brand kopi **Senja Kopi**  -  prototipe single-user untuk owner yang mengelola menu dan melayani transaksi langsung dari HP.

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
