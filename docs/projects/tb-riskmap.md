# TB-RiskMap

Aplikasi Android untuk memetakan, menganalisis, dan memprediksi risiko penyebaran Tuberkulosis (TB) di 38 provinsi Indonesia dengan model machine learning.

![TB-RiskMap](../screenshots/tb-riskmap.jpg)

## Tujuan

Menjadi sistem pendukung keputusan bagi pemangku kepentingan kesehatan untuk memetakan risiko TB, mengalokasikan sumber daya secara lebih tepat sasaran, dan memperoleh rekomendasi intervensi per provinsi.

## Fitur

- **Dashboard beranda**: ringkasan risiko nasional dan per provinsi, enam indikator kesehatan, klasifikasi risiko otomatis (Low Priority, Medium Priority, Critical Alert).
- **Peta interaktif**: Leaflet.js dan OpenStreetMap di dalam WebView, marker berwarna sesuai tingkat risiko, integrasi dua arah JavaScript dan Java untuk membuka detail provinsi.
- **Statistik dan peringkat**: grafik lima provinsi berisiko tertinggi, daftar 38 provinsi, pencarian langsung, filter chip (All, High Risk, Medium Risk, Low Risk).
- **Detail provinsi**: rincian enam indikator, bottom sheet penjelasan indikator, rekomendasi tindakan otomatis.

## Tech stack

- Java (JDK 17), Android native, min SDK 24 (Android 7.0), target SDK 35.
- Material Design 3: `MaterialCardView`, `MaterialButton`, `ChipGroup`, `BottomSheetDialog`.
- `BottomNavigationView`, arsitektur berbasis fragment, `RecyclerView`, `SearchView`.
- Leaflet.js dan OpenStreetMap lewat WebView.
- Model machine learning tertanam dalam Java murni.

## Arsitektur

```text
MainActivity            navigasi bawah dan host fragment
HomeFragment            ringkasan nasional dan provinsi
MapFragment             peta interaktif
StatsFragment           grafik, daftar, pencarian, filter
ProvinceDetailFragment  detail indikator dan rekomendasi
ProvinceAdapter         adapter daftar provinsi
ProvinceData            model data provinsi
ProvinceRepository      data 38 provinsi
TBRiskModel             inferensi model ML
```

Model memakai ensemble pohon keputusan dengan pendekatan gradient boosting. Enam indikator per provinsi menjadi input:

1. Jumlah rumah sakit per 100.000 penduduk.
2. Jumlah puskesmas per 100.000 penduduk.
3. Rasio dokter per 100.000 penduduk.
4. Rasio perawat per 100.000 penduduk.
5. Persentase akses sanitasi layak.
6. Kepadatan penduduk (jiwa per km persegi).

## Hasil

- Pemetaan risiko untuk 38 provinsi.
- Rekomendasi intervensi otomatis berdasarkan ketimpangan indikator tiap provinsi.

## Screenshot

| Peta risiko | Beranda, statistik, dan detail |
| --- | --- |
| ![Peta risiko](../screenshots/tb-riskmap-map.jpg) | ![Tampilan TB-RiskMap](../screenshots/tb-riskmap.jpg) |

## Catatan

- Data yang ditampilkan berasal dari dataset indikator kesehatan tahun 2024.
- Source code bersifat privat. Halaman ini adalah case study publiknya.
