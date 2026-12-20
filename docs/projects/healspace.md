# HealSpace

Aplikasi Android untuk manajemen layanan kesehatan mental dan konsultasi psikologi.

![HealSpace](../screenshots/healspace.jpg)

## Tujuan

Mendukung operasional layanan konsultasi psikologi: pendataan pasien dan psikolog, penjadwalan sesi, pencatatan hasil konsultasi, hingga penerbitan invoice dan status pembayaran.

## Fitur

- **Multi-peran**: admin mengelola pasien, psikolog, booking, dan invoice; psikolog melihat rekap pasien serta menulis catatan konsultasi.
- **Manajemen pasien dan psikolog**: profil lengkap, Patient ID otomatis, pencarian langsung.
- **Penjadwalan dan booking**: pembuatan jadwal sesi, estimasi biaya otomatis, pemantauan status reservasi.
- **Rekap catatan medis**: keluhan, diagnosis, dan rekomendasi terapi.
- **Invoice**: pembuatan otomatis dari booking terkonfirmasi, status Lunas atau Belum Bayar, rincian tagihan.

## Tech stack

- Android native, Java (JDK 11).
- Kompatibel Android 7.0 (API 24) hingga Android 14.
- Material Design 3, ConstraintLayout, kartu dinamis.
- Retrofit2, Gson untuk networking dan data.

## Arsitektur

```text
com.example.healspace/
  activities/   login, dashboard admin, dashboard psikolog, pasien,
                booking, catatan konsultasi, invoice
  adapters/     RecyclerView untuk daftar pasien, booking, catatan, invoice
  api/          klien REST dan konversi JSON
```

Aplikasi memakai pola activity dengan adapter terpisah per jenis data.

## Hasil

- Dua dashboard peran dengan alur kerja masing-masing.
- Modul pasien, booking, catatan konsultasi, dan invoice saling terhubung.

## Screenshot

| Dashboard admin | Alur pasien dan psikolog |
| --- | --- |
| ![Dashboard admin](../screenshots/healspace-dashboard.jpg) | ![Alur HealSpace](../screenshots/healspace.jpg) |

## Catatan

- Data pasien pada tangkapan layar adalah data contoh.
- Source code bersifat privat. Halaman ini adalah case study publiknya.
