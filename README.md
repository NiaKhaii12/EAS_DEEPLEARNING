# Prediksi Konsentrasi PM2.5 di Serpong Menggunakan Deep Learning dan Weighted Ensemble

<p align="center">
  <strong>Time Series Forecasting | Air Quality | Deep Learning</strong>
</p>

## 1. Latar Belakang

Pencemaran udara merupakan salah satu permasalahan lingkungan yang dapat berdampak terhadap kesehatan manusia. Salah satu parameter yang digunakan untuk menggambarkan kualitas udara adalah Particulate Matter 2.5 (PM2.5), yaitu partikel halus dengan diameter aerodinamis sebesar 2,5 mikrometer atau lebih kecil. Ukurannya yang sangat kecil memungkinkan partikel tersebut masuk hingga ke bagian dalam sistem pernapasan.

Konsentrasi PM2.5 di atmosfer dapat mengalami perubahan dari waktu ke waktu. Perubahan tersebut berkaitan dengan berbagai faktor, termasuk aktivitas pembakaran, kondisi meteorologi, serta pola temporal. Di wilayah Serpong, pemantauan konsentrasi PM2.5 menjadi penting untuk memahami karakteristik kualitas udara dan mengantisipasi perubahan konsentrasi dalam jangka pendek.

Prediksi PM2.5 merupakan salah satu pendekatan yang dapat digunakan untuk memperkirakan kondisi kualitas udara pada periode mendatang. Namun, karakteristik data kualitas udara yang bersifat temporal dan berpotensi memiliki hubungan nonlinier membutuhkan metode pemodelan yang mampu mempelajari pola historis secara berurutan.

Penelitian ini menerapkan pendekatan Deep Learning untuk memprediksi konsentrasi PM2.5 di Serpong tiga jam ke depan. Beberapa arsitektur dibandingkan, meliputi Gated Recurrent Unit (GRU), Long Short-Term Memory (LSTM), CNN-GRU, serta beberapa arsitektur hibrida lainnya. Selanjutnya, dikembangkan pendekatan weighted deep ensemble dengan menggabungkan prediksi model terpilih menggunakan bobot yang ditentukan berdasarkan data validasi.

Selain pemodelan utama, penelitian ini juga mencakup eksperimen tambahan berupa analisis lag untuk mengevaluasi pengaruh panjang jendela historis dan penambahan fitur lag terhadap performa prediksi.

## 2. Rumusan Masalah

Penelitian ini dirancang untuk menjawab beberapa pertanyaan berikut:

1. Bagaimana karakteristik dan pola temporal konsentrasi PM2.5 di wilayah Serpong berdasarkan data historis?
2. Bagaimana hubungan konsentrasi PM2.5 dengan variabel polutan dan meteorologi?
3. Bagaimana performa model GRU, LSTM, CNN-GRU, dan arsitektur Deep Learning lainnya dalam memprediksi konsentrasi PM2.5 tiga jam ke depan?
4. Apakah pendekatan weighted deep ensemble mampu meningkatkan performa prediksi dibandingkan model individual dan metode baseline?
5. Apakah penambahan informasi lag dan perubahan panjang lookback dapat meningkatkan akurasi prediksi PM2.5?

## 3. Tujuan Penelitian

Tujuan dari penelitian ini adalah:

1. Mengidentifikasi karakteristik distribusi dan pola temporal konsentrasi PM2.5 di Serpong.
2. Menganalisis hubungan antara PM2.5 dengan variabel polutan dan meteorologi.
3. Mengembangkan dan membandingkan beberapa arsitektur Deep Learning untuk prediksi PM2.5 tiga jam ke depan.
4. Mengembangkan weighted deep ensemble dengan menggabungkan prediksi model terpilih menggunakan optimasi bobot berbasis Non-Negative Least Squares (NNLS).
5. Mengevaluasi performa model menggunakan metrik MAE, RMSE, R², serta uji statistik Diebold-Mariano.
6. Mengeksplorasi pengaruh panjang lookback dan penambahan fitur lag terhadap performa prediksi.

## 4. Data Penelitian

Penelitian menggunakan data pengukuran kualitas udara dan data meteorologi dari dua sumber utama.

### 4.1 Data Kualitas Udara NIES–BRIN

Data kualitas udara diperoleh dari pengukuran NIES–BRIN di wilayah Serpong dengan interval pengamatan setiap tiga jam.

Variabel yang digunakan meliputi:

| Variabel | Keterangan |
|---|---|
| PM2.5 | Konsentrasi partikulat halus sebagai variabel target |
| PM10 | Konsentrasi partikulat dengan diameter hingga 10 mikrometer, digunakan dalam pemeriksaan konsistensi data |
| OBC | Organic Black Carbon, sebagai indikator yang berkaitan dengan proses pembakaran |

### 4.2 Data Meteorologi NASA POWER

Data meteorologi diperoleh melalui NASA POWER dengan resolusi awal per jam dan disesuaikan menjadi interval tiga jam.

Variabel meteorologi yang digunakan:

| Variabel | Keterangan |
|---|---|
| T2M | Temperatur udara pada ketinggian 2 meter |
| RH2M | Kelembapan relatif pada ketinggian 2 meter |
| WS10M | Kecepatan angin pada ketinggian 10 meter |
| WD10M | Arah angin pada ketinggian 10 meter |
| PRECTOTCORR | Curah hujan terkoreksi |

Koordinat pengambilan data NASA POWER:
- Latitude: -6.35909
- Longitude: 106.67382

Data dari kedua sumber diselaraskan berdasarkan waktu UTC untuk memastikan kesesuaian timestamp. Waktu kemudian dikonversi ke WIB untuk analisis pola temporal.

## 5. Metodologi Penelitian

Secara umum, tahapan penelitian terdiri atas beberapa proses berikut.

### 5.1 Data Preparation

Tahap awal dilakukan dengan membaca data kualitas udara dalam format NASA Ames, menyeragamkan nama kolom, memperbaiki tipe data, dan mengubah kode khusus missing value menjadi NaN.

Selanjutnya, dilakukan penyesuaian timestamp UTC dan pemeriksaan keteraturan interval pengamatan tiga jam.

### 5.2 Data Cleaning dan Audit

Pemeriksaan kualitas data meliputi:

- Identifikasi timestamp duplikat.
- Pemeriksaan missing value pada setiap variabel.
- Pemeriksaan konsistensi fisik PM2.5 terhadap PM10.
- Pemeriksaan nilai PM2.5 yang tidak valid.
- Identifikasi outlier menggunakan metode Interquartile Range (IQR).

Nilai ekstrem tidak secara otomatis dihapus karena dapat merepresentasikan kejadian peningkatan polusi yang sebenarnya.

### 5.3 Exploratory Data Analysis (EDA)

EDA dilakukan untuk memahami karakteristik data sebelum proses pemodelan.

Analisis mencakup:

- Statistik deskriptif dan distribusi PM2.5.
- Pola harian, mingguan, dan bulanan.
- Korelasi antarvariabel polutan.
- Hubungan PM2.5 dengan variabel meteorologi.
- Analisis autokorelasi untuk mengetahui ketergantungan nilai PM2.5 terhadap periode sebelumnya.

### 5.4 Data Integration dan Preprocessing

Data kualitas udara dan meteorologi digabungkan berdasarkan timestamp yang telah diselaraskan.

Tahap preprocessing meliputi:

- Penyesuaian resolusi data meteorologi menjadi tiga jam.
- Interpolasi linear hanya pada celah data pendek, maksimal dua langkah atau enam jam.
- Pembentukan fitur kalender berdasarkan waktu lokal.
- Transformasi fitur waktu menggunakan representasi sinus dan cosinus.
- Representasi arah angin menjadi komponen u dan v.
- Standardisasi fitur menggunakan StandardScaler yang dipelajari dari data training.

PM10 tidak digunakan sebagai input utama karena kelengkapan datanya tidak memadai pada beberapa periode pengamatan.

### 5.5 Sequence Formation

Data dibentuk menjadi sequence agar model dapat mempelajari hubungan temporal dari pengamatan sebelumnya.

Pada konfigurasi utama yang ditampilkan dalam presentasi, digunakan delapan langkah historis dengan interval tiga jam, sehingga mencakup riwayat sekitar 24 jam untuk memprediksi konsentrasi PM2.5 pada tiga jam berikutnya.

### 5.6 Temporal Data Splitting

Pembagian data dilakukan berdasarkan urutan waktu untuk menghindari kebocoran informasi dari masa depan.

| Dataset | Periode | Jumlah Sampel |
|---|---|---:|
| Training | 2020–2022 | 7.289 |
| Validation | 2023 | 2.291 |
| Testing | 2024 | 2.037 |

Data training digunakan untuk pembelajaran model, data validation digunakan untuk seleksi konfigurasi dan optimasi, sedangkan data testing digunakan untuk evaluasi akhir.

### 5.7 Model Development

Penelitian membandingkan beberapa model Deep Learning.

| Model | Deskripsi |
|---|---|
| Persistence | Baseline dengan prediksi sama seperti nilai PM2.5 terakhir |
| GRU | Recurrent Neural Network dengan mekanisme update gate dan reset gate |
| LSTM | Recurrent Neural Network dengan cell state dan mekanisme gate |
| CNN-GRU | Kombinasi Conv1D untuk ekstraksi pola lokal dan GRU untuk pembelajaran temporal |
| GRU-Attention | GRU dengan mekanisme attention untuk memberikan bobot pada informasi temporal |
| Stacked GRU | Dua lapisan GRU yang disusun secara berurutan |
| GRU-LSTM | Kombinasi lapisan GRU dan LSTM |
| Weighted Deep Ensemble | Kombinasi prediksi model terpilih dengan bobot hasil optimasi NNLS |

Proses pelatihan menggunakan optimizer Adam dan Huber Loss. Regularisasi dropout, L2, serta early stopping diterapkan untuk membantu mengurangi risiko overfitting.

### 5.8 Weighted Deep Ensemble

Model terpilih digabungkan melalui pendekatan weighted ensemble.

Bobot kombinasi dihitung menggunakan Non-Negative Least Squares (NNLS) berdasarkan prediksi pada data validation. Pendekatan ini digunakan untuk memperoleh kombinasi bobot non-negatif yang meminimalkan kesalahan prediksi.

Pada hasil utama yang dilaporkan, kombinasi model terdiri atas CNN-GRU dan GRU dengan bobot:

- CNN-GRU: 0,405
- GRU: 0,595

Dengan demikian, prediksi ensemble dibentuk melalui kombinasi berbobot kedua model tersebut.

### 5.9 Eksperimen Tambahan: Analisis Lag

Eksperimen tambahan dilakukan untuk mengevaluasi pengaruh informasi historis terhadap performa model.

Tahap eksperimen meliputi:

1. Analisis Partial Autocorrelation Function (PACF) untuk mengidentifikasi lag yang berpotensi memberikan informasi tambahan.
2. Pengujian panjang lookback sebanyak 4, 6, 8, 12, 16, dan 24 langkah.
3. Penambahan fitur lag PM2.5 pada 24 jam dan tujuh hari sebelumnya.
4. Penambahan statistik historis berupa rata-rata, maksimum, dan standar deviasi PM2.5 selama 24 jam terakhir.
5. Pengujian ulang konfigurasi terpilih menggunakan weighted deep ensemble.

Seluruh skenario dibandingkan menggunakan timestamp validation yang sama. Data testing digunakan untuk evaluasi akhir setelah konfigurasi ditentukan.

## 6. Evaluasi Model

Performa model dievaluasi menggunakan tiga metrik utama.

| Metrik | Fungsi | Kriteria |
|---|---|---|
| MAE | Mengukur rata-rata kesalahan absolut prediksi | Semakin kecil semakin baik |
| RMSE | Mengukur kesalahan prediksi dengan penalti lebih besar pada error ekstrem | Semakin kecil semakin baik |
| R² | Mengukur proporsi variasi target yang dapat dijelaskan model | Semakin mendekati 1 semakin baik |

Selain metrik tersebut, dilakukan uji Diebold-Mariano untuk mengetahui apakah perbedaan akurasi prediksi antar-model signifikan secara statistik.

## 7. Hasil dan Pembahasan

Berdasarkan evaluasi pada data testing tahun 2024, diperoleh hasil perbandingan model berikut.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Persistence | 11,12 | 16,81 | 0,522 |
| LSTM | 9,33 | 13,53 | 0,690 |
| GRU | 9,19 | 13,39 | 0,697 |
| CNN-GRU (Tuned) | 9,15 | 13,34 | 0,699 |
| Deep Ensemble | **9,11** | **13,30** | **0,701** |

Hasil menunjukkan bahwa Deep Ensemble memberikan performa terbaik dibandingkan model pembanding.

Beberapa temuan utama:

- Deep Ensemble menghasilkan MAE sebesar 9,11 µg/m³.
- RMSE yang diperoleh sebesar 13,30 µg/m³.
- Nilai R² mencapai 0,701.
- RMSE mengalami penurunan sekitar 21% dibandingkan metode Persistence.
- Uji Diebold-Mariano menunjukkan bahwa Deep Ensemble secara signifikan lebih baik dibandingkan GRU (p = 0,007) dan Persistence (p < 0,001).

Meskipun menunjukkan performa terbaik secara keseluruhan, model masih memiliki keterbatasan dalam memprediksi lonjakan konsentrasi PM2.5 yang ekstrem.

## 8. Kesimpulan

Penelitian ini mengembangkan model prediksi konsentrasi PM2.5 di Serpong untuk tiga jam ke depan menggunakan pendekatan Deep Learning.

Berdasarkan hasil pengujian, pendekatan weighted deep ensemble yang menggabungkan CNN-GRU dan GRU memberikan performa terbaik dengan MAE 9,11 µg/m³, RMSE 13,30 µg/m³, dan R² 0,701.

Penggunaan ensemble menghasilkan penurunan RMSE sekitar 21% dibandingkan metode Persistence. Hasil uji Diebold-Mariano juga menunjukkan bahwa peningkatan performa terhadap GRU dan Persistence signifikan secara statistik.

Namun, model masih mengalami kesulitan dalam menangkap lonjakan PM2.5 yang ekstrem. Oleh karena itu, pengembangan selanjutnya dapat diarahkan pada peningkatan kemampuan model dalam memprediksi kejadian polusi dengan konsentrasi tinggi.

## 9. Tools dan Libraries

Penelitian ini menggunakan beberapa tools dan pustaka Python:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- TensorFlow / Keras
- Statsmodels

## 10. Struktur Repository

```text
PM25-Serpong-Deep-Ensemble/
│
├── README.md
│
├── notebooks/
│   └── Analisis_DeepEnsemble_PM25_Serpong_lag.ipynb
│
├── data/
│   ├── raw/
│   └── processed/
│
├── results/
│   ├── figures/
│   ├── metrics/
│   └── model_comparison/
│
└── requirements.txt
```

Struktur tersebut merupakan rekomendasi pengorganisasian repository. Folder data mentah tidak disertakan apabila terdapat ketentuan akses atau distribusi dari penyedia data.

## 11. Cara Menjalankan Notebook

1. Clone repository:

```bash
git clone https://github.com/USERNAME/PM25-Serpong-Deep-Ensemble.git
```

2. Masuk ke direktori repository:

```bash
cd PM25-Serpong-Deep-Ensemble
```

3. Buka notebook menggunakan Google Colab atau Jupyter Notebook.

4. Siapkan dan unggah file data mentah NIES–BRIN sesuai format yang dibutuhkan notebook.

5. Jalankan setiap bagian notebook secara berurutan mulai dari preprocessing hingga evaluasi model.

Data meteorologi NASA POWER diambil melalui API NASA POWER sehingga proses pengambilan data membutuhkan koneksi internet.

**Catatan:** Notebook dirancang untuk dijalankan pada Google Colab. Waktu eksekusi dapat berbeda tergantung spesifikasi perangkat dan penggunaan CPU atau GPU.

## 12. Batasan Penelitian

Beberapa batasan penelitian yang perlu diperhatikan:

- Model dikembangkan untuk memprediksi konsentrasi PM2.5 tiga jam ke depan pada wilayah pengamatan Serpong.
- Ketersediaan dan kelengkapan data memengaruhi jumlah sampel yang dapat digunakan.
- Model masih memiliki keterbatasan dalam memprediksi lonjakan konsentrasi PM2.5 yang ekstrem.
- Hasil prediksi merupakan estimasi model dan belum menjadi sistem peringatan dini yang diterapkan secara operasional.

## 13. Referensi Data

- **NIES–BRIN:** Data pengukuran kualitas udara di Serpong.
- **NASA POWER:** [https://power.larc.nasa.gov/](https://power.larc.nasa.gov/)



<p align="center">
  <sub>Air Quality Forecasting · Time Series Analysis · Deep Learning · Weighted Ensemble</sub>
</p>
