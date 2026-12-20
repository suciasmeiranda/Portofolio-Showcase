# Portofolio Showcase

Dokumentasi dan showcase publik untuk portofolio dan proyek-proyek Suci Asmeiranda.
Repository ini berisi penjelasan, arsitektur, dan tangkapan layar saja. Source code asli tidak dipublikasikan di sini.

![Tampilan beranda portofolio](docs/screenshots/portfolio-home.jpg)

## Overview

Suci Asmeiranda adalah mahasiswa IT di Universitas Internasional Batam yang berfokus pada applied AI. Portofolio ini merangkum empat proyek unggulan dan sejumlah proyek lain, mulai dari aplikasi web, aplikasi Android, hingga model machine learning.

Repository ini adalah **project showcase publik**. Fungsinya:

- Memberi gambaran jelas tentang setiap proyek tanpa membuka source code.
- Menjadi satu-satunya tujuan tautan proyek dari website portofolio.
- Mendokumentasikan teknologi, arsitektur, dan hasil yang sudah dicapai.

Source code, konfigurasi, dan riwayat pengembangan disimpan di repository privat terpisah.

## Tujuan

1. Menyajikan portofolio yang mudah dinilai oleh perekrut, dosen, dan calon kolaborator.
2. Menjaga source code dan aset tetap tertutup, sementara hasil kerja tetap bisa dilihat publik.
3. Menyediakan dokumentasi yang konsisten untuk setiap proyek: masalah, solusi, fitur, teknologi, arsitektur, dan hasil.

## Fitur

### Website portofolio

- Satu halaman statis dengan bagian Projects, Credentials, About, Record, Contact.
- Kartu proyek dengan screenshot dan fakta singkat (stack, model, deploy).
- Tabel 13 kredensial dengan tombol "Show more".
- Tombol salin email dengan umpan balik status.
- Menu mobile yang bisa ditutup dengan Escape atau klik di luar.
- Mode reload yang selalu membuka halaman dari atas tanpa merusak deep link.

### Proyek yang didokumentasikan

| Proyek | Ringkasan | Teknologi | Detail |
| --- | --- | --- | --- |
| Portofolio | Website portofolio statis | HTML, CSS, JavaScript | [Baca](docs/projects/portofolio-website.md) |
| Rasa | Aplikasi pemesanan makanan dengan panel admin | React 18, TypeScript, Vite 6 | [Baca](docs/projects/rasa.md) |
| HealSpace | Aplikasi Android manajemen layanan kesehatan mental | Java, Android, Retrofit2, Material 3 | [Baca](docs/projects/healspace.md) |
| CowScan | Klasifikasi penyakit kulit sapi dari foto | Python, TensorFlow/Keras, Streamlit | [Baca](docs/projects/cowscan.md) |
| TB-RiskMap | Peta risiko tuberkulosis 38 provinsi | Java, Android, Leaflet.js, ML | [Baca](docs/projects/tb-riskmap.md) |
| UBee Market | Marketplace mahasiswa UIB | HTML, CSS, JavaScript, Supabase | [Baca](docs/projects/ubee-market.md) |

## Tech stack

| Area | Teknologi |
| --- | --- |
| Website portofolio | HTML5, CSS3 dengan design token, JavaScript vanilla, Google Fonts |
| Web app | React 18, TypeScript, Vite 6, `lucide-react` |
| Android | Java, Gradle, Retrofit2, Gson, Material Design 3 |
| Machine learning | TensorFlow/Keras, CNN, Gradient Boosted Decision Tree |
| Data & backend | Supabase (Auth, PostgreSQL, Row Level Security, Edge Functions), localStorage |
| Tools | Git, GitHub, Streamlit, Leaflet.js, OpenStreetMap |

## Arsitektur

Repository ini hanya berisi dokumentasi. Source code berada di repository privat. Alur publikasinya:

```text
Repository privat (source code, konfigurasi, riwayat)
        |
        |  ringkasan, arsitektur, screenshot
        v
Repository showcase publik (dokumen ini)
        ^
        |  tautan "Case study"
Website portofolio
```

Selengkapnya, termasuk pembagian isi repository dan alur data tiap proyek, ada di [docs/architecture.md](docs/architecture.md).

## Hasil proyek

| Proyek | Hasil |
| --- | --- |
| Portofolio | 4 proyek unggulan, 13 kredensial, 2 publikasi, 3 penghargaan |
| Rasa | Alur pesan-antar lengkap: katalog, keranjang, promo, checkout, riwayat, panel admin |
| HealSpace | Multi-role admin dan psikolog; manajemen pasien, booking, catatan, invoice |
| CowScan | Akurasi validasi terbaik 85,3% pada 1.127 gambar (902 latih, 225 validasi) |
| TB-RiskMap | Pemetaan risiko 38 provinsi dari 6 indikator kesehatan, rekomendasi otomatis |
| UBee Market | Alur mahasiswa, seller, dan developer; autentikasi, moderasi, checkout COD, dan pengujian E2E lulus |

Rincian hasil dan tangkapan layar tiap proyek ada di folder [`docs/projects`](docs/projects).

## Screenshots

### Website portofolio

| Desktop | Mobile |
| --- | --- |
| ![Beranda portofolio](docs/screenshots/portfolio-home.jpg) | ![Tampilan mobile portofolio](docs/screenshots/portfolio-mobile.jpg) |

Halaman penuh: [portfolio-full.jpg](docs/screenshots/portfolio-full.jpg).

### Proyek

| Rasa | HealSpace |
| --- | --- |
| ![Rasa](docs/screenshots/rasa.jpg) | ![HealSpace](docs/screenshots/healspace.jpg) |

| CowScan | TB-RiskMap |
| --- | --- |
| ![CowScan](docs/screenshots/cowscan.jpg) | ![TB-RiskMap](docs/screenshots/tb-riskmap.jpg) |

| UBee Market: beranda | UBee Market: Seller Center |
| --- | --- |
| ![UBee Market beranda](docs/screenshots/ubee-home.jpg) | ![UBee Market seller center](docs/screenshots/ubee-seller.jpg) |

## Kontribusi

Repository ini adalah showcase dokumentasi, bukan source code terbuka.

- Saran, koreksi fakta, atau laporan tautan rusak bisa diajukan lewat tab **Issues**.
- Pull request untuk mengubah dokumen boleh diajukan, tetapi keputusan akhir ada pada pemilik proyek.
- Untuk pertanyaan kerja sama, magang, atau izin penggunaan materi, hubungi pemilik melalui [LinkedIn](https://www.linkedin.com/in/suci-asmeiranda/) atau email yang tercantum di website portofolio.
- Jangan menyalin, memodifikasi, atau mendistribusikan materi di repository ini tanpa izin tertulis.

## Hak cipta

Lihat [COPYRIGHT.md](COPYRIGHT.md). Semua hak dilindungi.
Source code dan aset proyek tidak boleh digunakan, disalin, atau didistribusikan tanpa izin.
