Latar belakang

PM2.5 adalah partikel udara berdiameter ≤ 2,5 µm yang dapat masuk jauh ke saluran pernapasan. Di stasiun Serpong, rata-rata PM2.5 periode 2020–2024 mencapai 34,0 µg/m³:

Pembanding	Batas	Kondisi Serpong
Baku mutu tahunan PP No. 22/2021	15 µg/m³	Rata-rata 34,0 µg/m³ (> 2×)
Baku mutu 24 jam PP No. 22/2021	55 µg/m³	13,1% hari melampaui
Pedoman 24 jam WHO 2021	15 µg/m³	85,9% hari melampaui

Data stasiun hanya menunjukkan kondisi saat ini. Untuk bertindak sebelum konsentrasi memuncak, dibutuhkan prediksi beberapa jam ke depan.

Tujuan
Memahami pola dan faktor pendorong PM2.5: pola harian, mingguan, dan musiman, serta hubungannya dengan karbon hitam (OBC), hujan, dan angin.
Membangun model prediksi PM2.5 tiga jam ke depan dengan beberapa arsitektur deep learning.
Membuktikan manfaat model secara statistik: dibandingkan dengan baseline persistence, menguji kontribusi variabel meteorologi, dan menguji manfaat ensemble.
Dampak jika analisis tidak dilakukan
Peringatan bersifat reaktif. Warga, termasuk kelompok rentan, baru tahu setelah terpapar.
Tebakan naif lebih buruk. Mengandalkan nilai tiga jam sebelumnya (persistence) menghasilkan error 21% lebih besar daripada model terbaik.
Pengendalian emisi tanpa dasar data. Jam dan bulan puncak serta faktor pendorongnya tidak terpetakan.
Data
Sumber	Variabel	Resolusi	Periode
NIES–BRIN, stasiun Serpong (−6,35909; 106,67382)	PM2.5, PM10, karbon hitam (OBC)	3 jam, UTC	2020–2024
NASA POWER Hourly API	Suhu (T2M), kelembapan (RH2M), kecepatan dan arah angin (WS10M, WD10M), curah hujan (PRECTOTCORR)	1 jam → diagregasi 3 jam	2020–2024

Kualitas data (hasil audit):

14.616 baris pengukuran, tanpa duplikat, grid 3 jam lengkap
PM2.5 kosong 19,0%; celah terpanjang 91,5 hari (Agustus–November 2022)
PM10 kosong 43,6% (71,8% pada 2020 dan 84,2% pada 2022), sehingga tidak dipakai sebagai input
Tidak ada nilai PM2.5 > PM10 maupun PM2.5 ≤ 0
