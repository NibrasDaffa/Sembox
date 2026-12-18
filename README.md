# SEMBOX — Sistem Manajemen Inventaris & Kasir Toko
**Tugas Besar Rekayasa Perangkat Lunak (RPL)**

SEMBOX adalah aplikasi manajemen inventaris gudang dan Point of Sale (POS) kasir toko berbasis web yang dibangun menggunakan **Next.js**, **TypeScript**, **Tailwind CSS**, **Prisma ORM**, **PostgreSQL (Neon)**, dan **NextAuth.js**.

## Fitur Utama
- **Autentikasi & Hak Akses**: Login multi-role (`ADMIN` dan `KASIR`) dengan proteksi route sesi JWT.
- **Dashboard Ringkasan**: Total produk, peringatan stok menipis, omzet penjualan harian, dan produk terlaris.
- **Manajemen Produk & Kategori**: CRUD inventori lengkap dengan pencarian, filter kategori, dan indikator stok kritis.
- **Manajemen Supplier**: Pengelolaan data pemasok barang toko.
- **Stok Masuk & Stok Keluar**: Pencatatan restock dari supplier serta barang rusak/hilang/retur secara atomik.
- **Transaksi Kasir (POS)**: Katalog kasir interaktif, keranjang belanja, hitung kembalian otomatis, cetak nota, dan riwayat transaksi.
- **Laporan Toko**: Rekapitulasi penjualan, estimasi laba kotor, stok masuk/keluar, dan nilai aset inventori dengan filter periode tanggal.

## Dokumen Rekayasa Perangkat Lunak
Repository ini juga memuat artefak dokumentasi perancangan dan pengujian perangkat lunak:
- Spesifikasi Kebutuhan Perangkat Lunak (`SRS_SEMBOX.pdf`, `P1 .docx`)
- Use Case, Activity, Sequence, Class/Object, State, & Deployment Diagram (`*.pdf`)
- Desain Antarmuka (`TUGAS FIGMA SEMBOX.pdf`)
- Pengujian Perangkat Lunak (`Blackbox Testing.pdf`, `whitebox testing.pdf`)

## Menjalankan Proyek Secara Lokal

```bash
npm install
npx prisma generate
npm run dev
```

Buka `http://localhost:3000` di browser.
