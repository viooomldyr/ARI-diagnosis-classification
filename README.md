Klasifikasi Diagnosis Infeksi Saluran Pernapasan Akut (ISPA)
Proyek notebook individu yang dikerjakan sebagai bagian dari Open Recruitment Google Developer Groups on Campus (GDGoC) UGM 2026/2027 — Hacker Track, Technical Assignment ML/AI.
Gambaran Proyek
Assignment ini meminta peserta membangun alur kerja machine learning menggunakan beberapa tabel rekam medis yang saling berhubungan untuk mengklasifikasikan empat kategori diagnosis infeksi saluran pernapasan akut (ISPA). Studi kasusnya dikaitkan dengan risiko kesehatan pernapasan selama krisis kabut asap akibat kebakaran hutan dan lahan (karhutla) di Kalimantan Timur.

Empat kelas target yang tercantum dalam assignment:
- viral_sinusitis
- viral_pharyngitis
- acute_bronchitis
- strep_pharyngitis
Ruang lingkup repository portofolio ini: repository berisi implementasi dalam bentuk Jupyter Notebook. Repository ini tidak menyatakan bahwa dokumen official write-up PDF atau pengiriman submission ke leaderboard Kaggle telah diselesaikan.
Alur Pengerjaan Notebook
Notebook mencakup tahapan berikut:
1. Pemuatan data — membaca data latih, data uji, serta tabel pendukung pasien, triase, gejala, keluhan, dan riwayat medis.
2. Integrasi data relasional — menggabungkan informasi tingkat pasien dan tingkat kunjungan.
3. Rekayasa fitur
   - Atribut pasien: pembersihan usia, pemrosesan pendapatan, dan pengkodean data kategorikal.
   - Tanda vital: konversi numerik, penyesuaian satuan tertentu, penyaringan nilai yang tidak masuk akal, dan perubahan format tabel.
   - Gejala: penggabungan gejala dan tingkat keparahan, agregasi per kunjungan, serta pembuatan indikator gejala biner.
   - Keluhan utama: indikator biner berbasis kata kunci.
   - Riwayat medis: perhitungan jumlah catatan dari tabel riwayat berdasarkan pasien.
4. Pemisahan fitur dan target — mengeluarkan kolom identitas dan kolom yang berkaitan dengan target dari matriks fitur.
5. Baseline — menghitung nilai pembanding Macro F1 dengan prediksi kelas mayoritas.
6. Pemodelan dan validasi — melatih model LightGBM dan mengevaluasi prediksi out-of-fold menggunakan Stratified 5-Fold Cross-Validation.
7. Prediksi data uji — melatih model dengan seluruh data latih dan membuat berkas submission.csv sesuai urutan pada contoh submission.
Model dan Evaluasi
- Algoritma: LightGBM LGBMClassifier
- Penanganan ketidakseimbangan kelas: class_weight="balanced"
- Validasi: Stratified 5-Fold Cross-Validation
- Metrik utama: Macro F1-score
- Laporan tambahan: precision, recall, dan F1-score untuk setiap kelas

Kebutuhan Library
Notebook menggunakan Python dan library berikut:
- pandas
- numpy
- scikit-learn
- lightgbm
- jupyter
