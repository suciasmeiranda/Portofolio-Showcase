# CowScan

Aplikasi web yang mengklasifikasikan foto kulit sapi menjadi **Sakit** atau **Sehat** menggunakan Convolutional Neural Network, dengan fokus pada gejala Dermatophilosis.

![CowScan](../screenshots/cowscan.jpg)

## Tujuan

Membantu peternak atau petugas melakukan skrining awal gangguan kulit sapi dari satu foto, sebagai alat bantu pembelajaran computer vision. Hasil model bersifat eksperimental dan bukan pengganti diagnosis dokter hewan.

## Fitur

- Unggah gambar `.jpg`, `.jpeg`, atau `.png` dengan drag and drop.
- Pratinjau gambar dan penyesuaian otomatis ke 150 x 150 piksel.
- Prediksi kelas beserta tingkat keyakinan.
- Bar probabilitas untuk kedua kelas.
- Tampilan responsif di desktop dan ponsel.

## Tech stack

Python, TensorFlow/Keras, Streamlit, NumPy dan Pillow.

## Arsitektur

```text
app.py               antarmuka unggah, pratinjau, hasil prediksi
train_model.ipynb    pelatihan dan evaluasi model
model_sapi_cnn.h5    bobot model terlatih
requirements.txt     dependensi
```

Alur prediksi:

1. Gambar yang diunggah diubah ke RGB 150 x 150.
2. Piksel dinormalisasi dengan `1/255`.
3. Model CNN menghasilkan probabilitas kelas Sakit dan Sehat.
4. Streamlit menampilkan kelas terpilih, keyakinan, dan bar probabilitas.

Arsitektur model:

```text
Conv2D -> MaxPooling2D (3 blok) -> Flatten -> Dense(124) -> Dropout(0.5) -> Dense(2, softmax)
```

## Metodologi dan hasil

| Aspek | Detail |
| --- | --- |
| Jenis masalah | Klasifikasi gambar biner |
| Kelas | Sakit, Sehat |
| Dataset | 1.127 gambar (902 latih / 225 validasi, split 0.2, seed 123) |
| Input | RGB 150 x 150, normalisasi 1/255 |
| Training | Adam, sparse categorical crossentropy, 25 epoch, batch 32 |
| Akurasi validasi terbaik | **85,3%** pada epoch ke-11 |

Dataset tidak dipublikasikan. Bobot model tersimpan di repository privat.

## Screenshot

| Unggah foto | Hasil prediksi |
| --- | --- |
| ![Unggah foto](../screenshots/cowscan-upload.jpg) | ![Hasil prediksi](../screenshots/cowscan-result.jpg) |

## Atribusi

Foto contoh sapi pada screenshot berasal dari [Dermatophilosis-steer.jpg](https://commons.wikimedia.org/wiki/File:Dermatophilosis-steer.jpg) oleh Alan R Walker, lisensi [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Foto tersebut hanya dipakai sebagai contoh masukan, bukan bagian dari dataset pelatihan yang dipublikasikan.

## Catatan

- Source code dan model bersifat privat. Halaman ini adalah case study publiknya.
- Prediksi bersifat eksperimental dan bukan pengganti diagnosis dokter hewan.
