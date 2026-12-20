# Portofolio Website

Website portofolio pribadi yang menampilkan profil, proyek, kredensial, publikasi, penghargaan, dan kontak Suci Asmeiranda.

![Beranda portofolio](../screenshots/portfolio-home.jpg)

## Tujuan

Menyediakan satu halaman yang ringkas dan mudah dipindai untuk perekrut, dosen, dan calon kolaborator, dengan penekanan pada penerapan AI ke aplikasi nyata.

## Fitur

- Hero dengan ringkasan dan tiga angka utama: 4 proyek, 13 kredensial, akurasi model terbaik 85,3%.
- Bagian Projects berisi Rasa, HealSpace, CowScan, dan TB-RiskMap beserta screenshot dan fakta teknologi.
- Tabel Credentials berisi 13 sertifikat dan kursus (Cisco, Dicoding, AWS, Digital Talent, DQLab) dengan toggle "Show more".
- Bagian About dengan pengalaman kerja dan fakta singkat.
- Bagian Record untuk 2 publikasi dan 3 penghargaan.
- Kontak lewat email, LinkedIn, dan GitHub, dengan tombol salin email.
- Menu mobile dengan dukungan tombol Escape.
- Dukungan `prefers-reduced-motion`, tautan skip ke konten, dan atribut ARIA dasar.

## Tech stack

- HTML5 semantik.
- CSS3 dengan design token terpisah untuk warna, tipografi, dan jarak.
- JavaScript vanilla tanpa dependensi dan tanpa build step.
- Google Fonts: Familjen Grotesk, IBM Plex Sans, JetBrains Mono.

## Arsitektur

Halaman tunggal statis. JavaScript hanya untuk perilaku ringan:

- Menyalin email ke clipboard.
- Modal dan menu mobile.
- Animasi bertahap untuk baris kredensial.
- Mengembalikan posisi ke atas saat halaman di-reload, tanpa membuang hash pada kunjungan biasa.

Selengkapnya ada di [architecture.md](../architecture.md).

## Hasil

- Empat proyek unggulan terdokumentasi.
- 13 kredensial, 2 publikasi, dan 3 penghargaan tercantum.
- Tampilan responsif untuk desktop, tablet, dan ponsel.

## Screenshot

| Desktop | Mobile |
| --- | --- |
| ![Desktop](../screenshots/portfolio-home.jpg) | ![Mobile](../screenshots/portfolio-mobile.jpg) |

Halaman penuh: [portfolio-full.jpg](../screenshots/portfolio-full.jpg).

## Catatan

Source code website ini bersifat privat. Halaman ini adalah satu-satunya case study publiknya.
