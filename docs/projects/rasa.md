# Rasa

Aplikasi web pemesanan makanan dengan alur pelanggan dan panel admin.

![Rasa](../screenshots/rasa.jpg)

## Tujuan

Menghadirkan pengalaman memesan makanan yang lengkap di browser, mulai dari melihat menu sampai melacak pesanan, sekaligus memberi admin alat untuk mengelola menu dan pesanan. Seluruh data disimpan di browser sehingga aplikasi bisa berjalan tanpa backend.

## Fitur

### Pelanggan

- Katalog menu dengan pencarian, filter kategori, dan pengurutan (populer, harga, rating).
- Detail menu dalam modal: jumlah, catatan, tambah ke keranjang.
- Keranjang dengan ubah jumlah, hapus item, dan kode promo.
- Checkout antar atau ambil sendiri dengan validasi form.
- Halaman sukses dengan ringkasan dan status pesanan.
- Riwayat pesanan: detail, lacak status, pesan ulang, batalkan.
- Tampilan responsif dengan navigasi bawah di layar kecil.

### Admin

- Ringkasan statistik: jumlah pesanan, pendapatan, grafik 7 hari, menu terlaris.
- Kelola menu: tambah, ubah, hapus, atur ketersediaan.
- Kelola pesanan: cari, filter, lihat detail, ubah status.
- Reset data demo.

Kode promo demo: `HEMAT10` (diskon 10%, maksimal Rp25.000) dan `GRATISONGKIR`.

## Tech stack

React 18, TypeScript, Vite 6, `lucide-react`, `localStorage`.

## Arsitektur

```text
src/
  components/   header, keranjang, checkout, toast, footer
  data/         menu dan pesanan demo
  lib/          format, perhitungan total, status
  pages/        menu, pesanan, sukses, admin
  store/        state global + localStorage
  styles/       CSS per area
```

- Routing berbasis hash, termasuk `#/admin`.
- State global menyimpan menu, keranjang, dan pesanan ke `localStorage`.
- Logika biaya dan promo dipisah dari komponen.

## Hasil

- Alur pemesanan end-to-end berjalan tanpa backend.
- Panel admin demo mencakup CRUD menu dan manajemen status pesanan.

## Catatan

- Panel admin belum memakai autentikasi dan ditujukan untuk demo.
- Source code bersifat privat. Halaman ini adalah case study publiknya.
