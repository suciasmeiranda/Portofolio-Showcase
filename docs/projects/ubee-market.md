# UBee Market

Marketplace mahasiswa untuk komunitas UIB dengan tema oranye yang playful. Prototipe ini adalah proyek independen, bukan layanan resmi UIB, dan belum dideploy untuk penggunaan nyata.

![UBee Market](../screenshots/ubee-home.jpg)

## Tujuan

Menyediakan satu tempat bagi mahasiswa untuk berbelanja kebutuhan kampus atau membuka toko, dengan verifikasi identitas mahasiswa, alur pesanan, dan moderasi konten. Fokus tahap ini adalah memvalidasi alur produk dan keamanan dasar sebelum dipakai secara nyata.

## Fitur

### Tiga peran pengguna

| Peran | Kemampuan |
| --- | --- |
| Mahasiswa | Katalog, wishlist, keranjang, checkout, pesanan, chat produk, laporan |
| Seller | Kemampuan mahasiswa ditambah Seller Center, pengelolaan toko dan produk, pesanan masuk, usulan titik temu |
| Developer | Verifikasi KTM, moderasi, laporan dan banding, pengelolaan akun, audit akses verifikasi |

### Alur utama

- **Mode demo**: berjalan penuh di browser dengan data contoh, tanpa backend.
- **Mode live**: autentikasi, data, dan penyimpanan memakai Supabase.
- **Verifikasi mahasiswa**: unggah KTM ke penyimpanan privat, ditinjau developer sebelum akun disetujui.
- **Katalog dan pencarian**: kategori, produk contoh berlabel, halaman detail.
- **Keranjang dan checkout**: pilih titik temu, COD, konfirmasi penjual, pelacakan status pesanan.
- **Seller Center**: statistik toko, kelola produk, pesanan masuk, performa.
- **Moderasi**: konten produk, toko, pesan, ulasan, dan titik temu melewati gate moderasi.
- **Asisten UBee**: membantu menjawab pertanyaan berdasarkan data katalog, tanpa membuat pesanan otomatis.

## Tech stack

- Frontend: HTML, CSS, JavaScript tanpa build step.
- Backend: Supabase (Auth, PostgreSQL, Row Level Security, Edge Functions, Storage privat, Realtime).
- Pengujian: skrip smoke dan E2E berbasis Node dan Python (Playwright).

## Arsitektur

```text
Frontend
  index.html, app.js, css     satu halaman, state per peran
  config.js                   konfigurasi publik klien

Supabase
  Auth                        pendaftaran, konfirmasi email, sesi
  PostgreSQL + RLS            tabel, kebijakan akses, transaksi pesanan
  Edge Function               validasi peran, moderasi, signed URL
  Storage privat              dokumen verifikasi dan foto marketplace
```

Prinsip keamanan yang diterapkan:

- Akses tabel langsung dari klien ditolak kecuali pembacaan pesan yang sah lewat RLS.
- Operasi sensitif dijalankan Edge Function dengan pemeriksaan peran dan kepemilikan.
- Pembuatan pesanan memakai transaksi SQL dengan row lock; harga dan stok diambil dari database.
- Dokumen verifikasi dan foto disimpan di bucket privat, diakses lewat signed URL berumur pendek.
- Moderasi bersifat fail closed: jika layanan gagal, konten ditahan untuk ditinjau.
- Kredensial sensitif tidak pernah ditaruh di konfigurasi klien.

## Hasil

- Alur mahasiswa, seller, dan developer berjalan di mode demo dan mode live.
- Pengujian E2E terhadap backend lulus untuk alur akun, verifikasi, toko, produk, moderasi, checkout, transisi status, pengurangan stok, ulasan, dan penolakan aksi lintas peran.
- Smoke test frontend dan uji alur UI lulus di Chrome.
- Belum dilakukan: uji beban konkurensi, penetration test, rate limiting, dan moderasi AI dengan penyedia nyata.

## Screenshot

| Beranda publik | Katalog mahasiswa |
| --- | --- |
| ![Beranda publik](../screenshots/ubee-home.jpg) | ![Katalog mahasiswa](../screenshots/ubee-katalog.jpg) |

| Seller Center |
| --- |
| ![Seller Center](../screenshots/ubee-seller.jpg) |

## Video demo

Durasi 39 detik, 1920 x 1080, tanpa audio.

[![Tonton video demo UBee Market](../screenshots/ubee-home.jpg)](../media/ubee-demo.mp4)

[Unduh atau buka video demo (MP4, 2,4 MB)](../media/ubee-demo.mp4)

## Catatan

- Jangan menggunakan KTM, identitas, atau transaksi asli dalam mode demo.
- Sebelum dipakai secara nyata, proyek masih memerlukan pembatasan CORS, SMTP khusus, rate limiting, audit keamanan, dan syarat penggunaan.
- Source code dan konfigurasi backend bersifat privat. Halaman ini adalah case study publiknya.
