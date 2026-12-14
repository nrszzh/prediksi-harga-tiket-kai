# Prediksi Harga Tiket Kereta Api Keberangkatan Stasiun Pasarsenen Menggunakan Model Regresi

**Nama:** Nur Azizah Islamiyah 

**NIM:** 2509106018

## Deskripsi Proyek
Proyek ini bertujuan memprediksi harga tiket kereta api (`Harga_Rp`, berkisar Rp45.000–Rp675.000 dengan rata-rata Rp361.167) keberangkatan Stasiun Pasarsenen (`PSE`) menuju 22 stasiun tujuan di Pulau Jawa berdasarkan jadwal, rute, durasi perjalanan (9–665 menit), jumlah pemberhentian (0–15 stasiun), kelas, serta sarana kereta. Dataset yang digunakan adalah `Data KAI PSE-YKLPN.csv` (1.854 baris dan 15 kolom, data tanggal 24 Mei 2026 untuk 1 penumpang dewasa) yang dibaca secara langsung melalui tautan *raw* repository ini.

## Isi Repository
* `Prediksi_Harga_Tiket_KAI_Pasarsenen.ipynb` — Notebook Google Colab yang memuat proses pemuatan data, pemeriksaan awal, rekayasa fitur, *train-test split*, *preprocessing* pipeline, pelatihan model, evaluasi, serta visualisasi hasil.
* `Data KAI PSE-YKLPN.csv` — Dataset jadwal dan tarif kereta api keberangkatan Stasiun Pasarsenen.
* `README.md` — Dokumentasi singkat proyek.

## Proses 
1. **Pemuatan & Pemeriksaan Awal Data:** Membaca `Data KAI PSE-YKLPN.csv` (1.854 baris, 15 kolom) dari URL *raw* GitHub, lalu memeriksa tipe data, *missing value*, duplikasi, dan kardinalitas tiap kolom.
2. **Rekayasa Fitur & Pemilihan Variabel:** Mengonversi `Harga (Rp)` menjadi target `Harga_Rp` (dikali 1.000 ke nilai Rupiah penuh) serta mengubah `Jam Berangkat` menjadi fitur numerik kontinu (`Jam_Berangkat_Num`), lalu memilih 8 fitur (3 fitur numerik dan 5 fitur kategorik) serta membuang kolom identitas, konstan, dan redundan.
3. **Pembagian Data & *Preprocessing*:** Membagi data 80:20 (`train_test_split` dengan `random_state=42`, menghasilkan 1.483 data latih dan 371 data uji) sebelum menerapkan `StandardScaler` pada fitur numerik dan `OneHotEncoder(handle_unknown="ignore")` pada fitur kategorik di dalam `ColumnTransformer` dan `Pipeline`.
4. **Pelatihan & Evaluasi Model:** Melatih **Linear Regression**, **Decision Tree Regressor** (`random_state=42`), dan **KNN Regressor** (`n_neighbors=5`), lalu membandingkannya pada 371 data uji menggunakan metrik **MAE**, **MSE**, **RMSE**, dan **R^2**.

## Ringkasan Hasil
Pada evaluasi 371 data uji, **Decision Tree** memperoleh performa terbaik dengan nilai $R^2$ tertinggi dan *error* terendah:

| Model | MAE | RMSE | R^2 |
| :--- | :---: | :---: | :---: |
| **Decision Tree** | Rp539 | Rp3.404 | 0,9992 |
| **KNN (k=5)** | Rp14.536 | Rp22.054 | 0,9671 |
| **Linear Regression** | Rp24.151 | Rp30.584 | 0,9368 |

Decision Tree menghasilkan selisih tepat Rp0 pada 360 dari 371 data uji (dengan *error* terbesar −Rp30.000), melampaui KNN (k=5) dan Linear Regression yang memiliki sebaran kesalahan lebih lebar.
