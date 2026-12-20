# Arsitektur

## Pemisahan source code dan showcase

Proyek dipisahkan menjadi dua bagian.

| Bagian | Isi | Akses |
| --- | --- | --- |
| Repository privat | Source code asli, konfigurasi, aset, riwayat Git | Hanya pemilik |
| Repository showcase (dokumen ini) | README, arsitektur, deskripsi proyek, screenshot | Publik |

Prinsipnya:

1. Showcase dibuat sebagai repository baru dengan riwayat Git sendiri, bukan salinan atau subtree dari repository privat.
2. Tidak ada file HTML, CSS, JavaScript, Java, Python, model, atau konfigurasi proyek di repository ini.
3. Tidak ada URL repository privat yang ditautkan dari showcase maupun dari website portofolio.
4. Tautan proyek dari website portofolio hanya mengarah ke halaman case study di repository ini.

## Website portofolio

Website berupa satu halaman statis tanpa build step.

```text
index.html        struktur halaman dan konten
tokens.css        token warna, tipografi, dan jarak
base.css          aturan dasar
site.css          gaya per bagian halaman
app.js            perilaku kecil di sisi klien
assets/           foto profil, screenshot, favicon
```

Alur tampilan:

- Hero menampilkan ringkasan dan statistik singkat.
- Projects memuat satu artikel utama dan tiga kartu proyek.
- Credentials berupa tabel dengan toggle untuk menampilkan lebih banyak baris.
- About, Record, dan Contact melengkapi profil, publikasi, penghargaan, dan kontak.
- JavaScript hanya menangani salin email, menu mobile, urutan animasi tabel, dan reset posisi saat reload. Tidak ada framework dan tidak ada permintaan jaringan ke backend.

Website dapat dihosting di layanan static hosting mana pun.

## Rasa

Aplikasi single-page React dengan state global dan penyimpanan browser.

```text
src/
  components/   header, keranjang, checkout, toast, footer
  data/         menu dan pesanan demo
  lib/          format rupiah/tanggal, perhitungan total, status
  pages/        menu, pesanan, sukses, admin
  store/        state global + localStorage
  styles/       CSS per area
```

- Routing berbasis hash, termasuk `#/admin`.
- Data menu dan pesanan disimpan di `localStorage`, sehingga tidak membutuhkan backend.
- Perhitungan biaya, promo, dan status pesanan dipisahkan di modul `lib`.

## HealSpace

Aplikasi Android native dengan pendekatan berbasis activity.

```text
com.example.healspace/
  activity layar    login, dashboard admin, dashboard psikolog, pasien,
                    booking, catatan konsultasi, invoice
  adapter           RecyclerView untuk pasien, booking, catatan, invoice
  model & API       Retrofit2 + Gson
  UI                Material 3, ConstraintLayout, kartu dinamis
```

Dua peran utama:

- **Admin**: mengelola pasien, psikolog, booking, dan invoice.
- **Psikolog**: melihat rekap pasien serta mengisi catatan konsultasi.

## CowScan

Aplikasi Streamlit yang memuat model Keras terlatih.

```text
app.py               antarmuka unggah, pratinjau, dan hasil prediksi
train_model.ipynb    eksperimen pelatihan
model_sapi_cnn.h5    bobot model
requirements.txt     dependensi Python
```

Alur prediksi:

1. Pengguna mengunggah foto kulit sapi.
2. Gambar diubah ke RGB 150 x 150 dan dinormalisasi.
3. Model CNN menghasilkan probabilitas kelas Sakit dan Sehat.
4. Streamlit menampilkan kelas, tingkat keyakinan, dan bar probabilitas.

Arsitektur model: tiga blok `Conv2D` + `MaxPooling2D`, lalu `Flatten`, `Dense(124)`, `Dropout(0.5)`, dan `Dense(2, softmax)`.

## TB-RiskMap

Aplikasi Android dengan arsitektur fragment dan peta web tertanam.

```text
MainActivity            navigasi bawah dan host fragment
HomeFragment            ringkasan nasional dan provinsi
MapFragment             WebView dengan Leaflet.js + OpenStreetMap
StatsFragment           grafik, daftar, pencarian, filter risiko
ProvinceDetailFragment  detail indikator dan rekomendasi
TBRiskModel             inferensi model ML dalam Java
ProvinceRepository      data 38 provinsi
```

- Peta dikendalikan lewat `JavascriptInterface` dua arah antara JavaScript dan Java.
- Model adalah ensemble pohon keputusan (gradient boosting) yang dievaluasi langsung di perangkat.
- Enam indikator per provinsi menjadi input: rumah sakit, puskesmas, dokter, perawat, sanitasi layak, dan kepadatan penduduk.

## UBee Market

Prototipe marketplace mahasiswa dengan dua mode.

```text
Frontend             HTML, CSS, JavaScript tanpa build step
  index.html         satu halaman aplikasi
  app.js             state, tampilan per peran, alur pesanan
  base.css, app.css  gaya
  config.js          konfigurasi publik klien
Backend              Supabase
  Auth               pendaftaran dan sesi pengguna
  PostgreSQL + RLS   tabel, kebijakan akses, transaksi pesanan
  Edge Function      validasi peran, moderasi konten, signed URL
  Storage privat     dokumen verifikasi dan foto marketplace
```

Peran pengguna:

| Peran | Akses |
| --- | --- |
| Mahasiswa | Katalog, wishlist, keranjang, checkout, pesanan, chat, laporan |
| Seller | Semua akses mahasiswa ditambah Seller Center, produk, pesanan masuk |
| Developer | Verifikasi, moderasi, pengelolaan akun, audit |

- Mode demo berjalan sepenuhnya di browser tanpa backend.
- Mode live memakai Supabase dan Edge Function untuk operasi sensitif.
- Harga, stok, dan status pesanan diproses di database; keputusan akses ditegakkan dengan RLS dan pemeriksaan peran di Edge Function.
