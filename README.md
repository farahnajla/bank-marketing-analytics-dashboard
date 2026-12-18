# Bank Marketing Analytics Dashboard

### Prediksi Ketertarikan Nasabah terhadap Produk Deposito Berjangka Menggunakan Logistic Regression

## 1. Deskripsi Proyek

Bank Marketing Analytics Dashboard merupakan proyek analisis data dan *machine learning* yang dikembangkan untuk memprediksi kemungkinan seorang nasabah berlangganan produk deposito berjangka (*term deposit*) pada sebuah bank.

Proyek ini menggunakan algoritma **Logistic Regression** sebagai metode klasifikasi untuk mengelompokkan nasabah ke dalam dua kategori, yaitu **YES** (berpotensi berlangganan deposito) dan **NO** (tidak diprediksi berlangganan deposito).

Hasil pengolahan data dan prediksi ditampilkan melalui dashboard interaktif yang dikembangkan menggunakan **Gradio** dan dijalankan melalui **Google Colab**.

Dashboard ini dirancang agar pengguna dapat memahami karakteristik nasabah, melihat hasil evaluasi model, serta mencoba melakukan prediksi menggunakan dataset nasabah dalam format CSV.

## 2. Latar Belakang

Kegiatan pemasaran merupakan salah satu aspek penting dalam industri perbankan. Bank perlu memahami karakteristik dan potensi ketertarikan nasabah agar strategi pemasaran dapat dilakukan secara lebih efektif.

Salah satu tantangan dalam kegiatan pemasaran adalah mengidentifikasi nasabah yang memiliki kemungkinan untuk berlangganan produk deposito berjangka. Proses identifikasi tersebut dapat dibantu melalui pemanfaatan data historis dan metode *machine learning*.

Oleh karena itu, proyek ini dibuat untuk menerapkan analisis data dan algoritma klasifikasi dalam memprediksi keputusan nasabah terhadap penawaran produk deposito berjangka.

## 3. Tujuan Proyek

Proyek ini memiliki beberapa tujuan, yaitu:

1. Mengolah dan menganalisis dataset Bank Marketing untuk memahami karakteristik nasabah.
2. Mengidentifikasi pola dan distribusi data berdasarkan variabel yang tersedia.
3. Membangun model klasifikasi menggunakan algoritma Logistic Regression.
4. Mengevaluasi kemampuan model dalam memprediksi keputusan nasabah.
5. Mengembangkan dashboard interaktif untuk menyajikan hasil analisis dan prediksi.
6. Menyediakan fitur prediksi yang memungkinkan pengguna mengunggah dataset nasabah dalam format CSV.

## 4. Dataset

Dataset yang digunakan dalam proyek ini adalah **Bank Marketing Dataset** yang diperoleh dari UCI Machine Learning Repository.

Sumber dataset:

https://archive.ics.uci.edu/dataset/222/bank+marketing

File dataset yang digunakan adalah `bank-full.csv`.

Dataset tersebut berisi informasi mengenai karakteristik nasabah, kondisi keuangan, serta riwayat interaksi pemasaran yang dilakukan oleh pihak bank.

**Informasi dataset:**

| Keterangan | Detail |
|---|---|
| Nama dataset | Bank Marketing Dataset |
| Sumber | UCI Machine Learning Repository |
| File | bank-full.csv |
| Jumlah data | 45.211 baris |
| Jumlah kolom | 17 kolom |
| Target prediksi | y |
| Kategori target | YES dan NO |

### Variabel Dataset

Beberapa variabel yang digunakan dalam proses analisis dan prediksi antara lain:

| Variabel | Keterangan |
|---|---|
| age | Usia nasabah |
| job | Jenis pekerjaan |
| marital | Status pernikahan |
| education | Tingkat pendidikan |
| default | Status kredit bermasalah |
| balance | Saldo rekening rata-rata |
| housing | Kepemilikan pinjaman rumah |
| loan | Kepemilikan pinjaman pribadi |
| contact | Jenis komunikasi |
| day | Hari terakhir nasabah dihubungi |
| month | Bulan terakhir nasabah dihubungi |
| campaign | Jumlah kontak selama kampanye |
| pdays | Jarak hari sejak kontak kampanye sebelumnya |
| previous | Jumlah kontak kampanye sebelumnya |
| poutcome | Hasil kampanye sebelumnya |
| y | Keputusan nasabah mengambil deposito |

**Catatan:** Variabel `duration` tidak digunakan dalam model karena menunjukkan durasi komunikasi selama proses kampanye. Informasi tersebut berpotensi menimbulkan kebocoran informasi (*data leakage*) apabila digunakan untuk memprediksi keputusan nasabah sebelum komunikasi berlangsung.

## 5. Metode dan Teknologi

Proyek ini menggunakan beberapa teknologi dan metode berikut:

- **Python:** Bahasa pemrograman untuk pengolahan data, analisis, dan pembangunan model.
- **Google Colab:** Lingkungan pengembangan berbasis cloud untuk menjalankan kode Python.
- **Pandas dan NumPy:** Digunakan untuk membaca, mengolah, dan memanipulasi dataset.
- **Scikit-learn:** Digunakan untuk preprocessing data, pembangunan model, dan evaluasi performa.
- **Matplotlib dan Seaborn:** Digunakan untuk membuat visualisasi data.
- **Gradio:** Digunakan untuk membangun dashboard interaktif.

### Algoritma Logistic Regression

Algoritma yang digunakan dalam proyek ini adalah Logistic Regression.

Logistic Regression merupakan algoritma *supervised learning* yang digunakan untuk menyelesaikan permasalahan klasifikasi. Algoritma ini memperkirakan probabilitas suatu data termasuk ke dalam kategori tertentu.

Dalam proyek ini, Logistic Regression digunakan untuk memprediksi apakah seorang nasabah berpotensi mengambil deposito berjangka atau tidak.

Hasil prediksi dibagi menjadi dua kategori:

- **YES:** Nasabah diprediksi berpotensi mengambil deposito berjangka.
- **NO:** Nasabah diprediksi tidak mengambil deposito berjangka.

## 6. Tahapan Pengembangan

Proses pengembangan dashboard dilakukan melalui beberapa tahapan berikut:

1. **Pengumpulan Data:** Mengunduh Bank Marketing Dataset dari UCI Machine Learning Repository.
2. **Data Understanding:** Memahami struktur dataset, jumlah data, tipe variabel, dan distribusi target.
3. **Data Preprocessing:** Membersihkan data, menangani nilai yang tidak tersedia, mengubah format kategori, serta memisahkan variabel fitur dan target.
4. **Data Splitting:** Membagi dataset menjadi data pelatihan dan data pengujian dengan perbandingan 80:20.
5. **Model Training:** Melatih model Logistic Regression menggunakan data pelatihan.
6. **Model Evaluation:** Mengukur performa model menggunakan Accuracy, Precision, Recall, F1-Score, dan Confusion Matrix.
7. **Dashboard Development:** Mengembangkan tampilan dashboard interaktif menggunakan Gradio.
8. **Prediction Testing:** Menguji fitur prediksi dengan mengunggah file CSV yang berisi data nasabah.

## 7. Fitur Dashboard

Dashboard Bank Marketing Analytics terdiri dari empat halaman utama:

### A. Overview

Halaman Overview menampilkan gambaran umum dataset dan hasil analisis awal, meliputi jumlah keseluruhan nasabah, distribusi kategori YES dan NO, serta ringkasan performa model.

### B. Customer Insights

Halaman Customer Insights digunakan untuk memahami karakteristik nasabah melalui visualisasi distribusi data, seperti karakteristik usia dan informasi lainnya.

Halaman ini membantu pengguna memperoleh gambaran mengenai kondisi dan karakteristik nasabah berdasarkan data yang tersedia.

### C. Model Performance

Halaman Model Performance menampilkan hasil evaluasi model Logistic Regression melalui beberapa indikator, yaitu:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

Halaman ini digunakan untuk memahami tingkat ketepatan model serta kemampuan model dalam mengenali nasabah yang benar-benar mengambil deposito.

### D. Customer Prediction

Halaman Customer Prediction menyediakan fitur prediksi menggunakan file CSV.

Pengguna dapat mengunggah dataset nasabah tanpa menyertakan kolom target `y` dan kolom `duration`. Setelah tombol **Run Prediction** ditekan, dashboard akan menampilkan hasil prediksi YES atau NO beserta estimasi probabilitas YES.

Hasil prediksi juga dapat diunduh dalam bentuk file CSV.

## 8. Hasil Evaluasi Model

Berdasarkan pengujian menggunakan data testing, diperoleh hasil evaluasi sebagai berikut:

| Indikator | Hasil |
|---|---:|
| Accuracy | 89,33% |
| Precision (YES) | 66,32% |
| Recall (YES) | 17,86% |
| F1-Score (YES) | 28,15% |

### Confusion Matrix

Hasil klasifikasi model menunjukkan:

| Keterangan | Jumlah |
|---|---:|
| True Negative | 7.889 |
| False Positive | 96 |
| False Negative | 869 |
| True Positive | 189 |

### Interpretasi Hasil

Model memperoleh Accuracy sebesar 89,33%, yang menunjukkan bahwa sebagian besar prediksi pada data pengujian sesuai dengan kategori aktual.

Namun, nilai Recall untuk kategori YES masih sebesar 17,86%. Artinya, model baru berhasil mengidentifikasi sebagian kecil dari seluruh nasabah yang sebenarnya mengambil deposito.

Sementara itu, Precision YES sebesar 66,32% menunjukkan bahwa sekitar 66,32% dari nasabah yang diprediksi YES memang termasuk kategori YES pada data aktual.

Hasil tersebut menunjukkan bahwa model masih perlu dikembangkan, khususnya dalam meningkatkan kemampuan mendeteksi nasabah yang berpotensi mengambil deposito.

## 9. Cara Menjalankan Proyek

Proyek ini dikembangkan menggunakan Google Colab. Berikut langkah-langkah untuk menjalankannya:

1. Buka file notebook proyek yang tersedia pada repository GitHub.
2. Unduh atau buka notebook menggunakan Google Colab.
3. Siapkan dataset `bank-full.csv`.
4. Jalankan setiap bagian kode secara berurutan mulai dari instalasi library, import library, upload dataset, preprocessing, training model, hingga evaluasi.
5. Jalankan bagian kode untuk membangun dashboard Gradio.
6. Setelah proses selesai, buka tautan Gradio yang muncul pada output Google Colab.
7. Gunakan dashboard untuk melihat hasil analisis dan mencoba fitur prediksi.

**Catatan:** Dashboard menggunakan tautan Gradio yang dihasilkan saat proses dijalankan. Tautan tersebut dapat bersifat sementara dan tidak selalu aktif setelah sesi Google Colab berakhir.

## 10. Struktur Repository

Repository ini berisi file utama yang digunakan dalam pengembangan proyek:

- `Bank_Marketing_Dashboard_...ipynb` — Notebook Google Colab yang berisi seluruh proses pengolahan data, analisis, pelatihan model, evaluasi, dan pembuatan dashboard.
- `README.md` — Dokumentasi proyek yang menjelaskan tujuan, dataset, metode, fitur, hasil evaluasi, dan cara menjalankan proyek.

## 11. Kesimpulan

Bank Marketing Analytics Dashboard merupakan penerapan analisis data dan *machine learning* dalam bidang pemasaran perbankan. Dengan menggunakan algoritma Logistic Regression, proyek ini dapat mengklasifikasikan nasabah berdasarkan kemungkinan mereka mengambil produk deposito berjangka.

Dashboard yang dibangun menggunakan Gradio menyediakan tampilan interaktif untuk memahami dataset, melihat karakteristik nasabah, mengevaluasi performa model, dan melakukan prediksi menggunakan data baru.

Meskipun model telah memperoleh Accuracy sebesar 89,33%, nilai Recall pada kategori YES masih perlu ditingkatkan. Oleh karena itu, pengembangan selanjutnya dapat difokuskan pada peningkatan kemampuan model dalam mendeteksi nasabah potensial serta pengujian menggunakan pendekatan klasifikasi lainnya.

---

**Proyek ini dibuat untuk memenuhi tugas akademik pada bidang analisis data dan penerapan Machine Learning.**

**Teknologi:** Python | Google Colab | Pandas | Scikit-learn | Logistic Regression | Gradio
