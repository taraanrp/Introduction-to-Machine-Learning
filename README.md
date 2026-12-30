# Introduction to Machine Learning with Python

Reproduksi kode, ringkasan, dan penjelasan teori untuk seluruh bab buku *Introduction to Machine Learning with Python* karya Andreas C. Müller dan Sarah Guido (O'Reilly).

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Tentang repositori

Repositori ini dibuat untuk tugas pengayaan kelas Deep Learning (*Code Reproduction + Theoretical Deep-Dive*). Setiap bab memiliki satu notebook yang berisi:

- **Ringkasan bab** di bagian awal
- **Teori** untuk setiap topik, lengkap dengan rumus dan arti simbolnya
- **Kode** yang mereproduksi percobaan di buku dan sudah dieksekusi beserta outputnya
- **Interpretasi** yang ditulis berdasarkan angka hasil eksekusi
- **Poin penting** sebagai penutup

Kode ditulis ulang agar berjalan di scikit-learn, pandas, dan NumPy versi terkini. Beberapa algoritme juga dibuat dari nol (k-NN, OLS, PCA lewat SVD, k-Means, tf-idf, nested cross-validation, pipeline) untuk membuktikan teorinya.

## Daftar isi

| Bab | Judul | Topik utama | Notebook |
|---|---|---|---|
| 1 | Introduction | NumPy, SciPy sparse, pandas, klasifikasi iris dengan k-NN | [Chapter_01.ipynb](Chapter_01.ipynb) |
| 2 | Supervised Learning | k-NN, model linear, Naive Bayes, pohon, ensemble, SVM, MLP | [Chapter_02.ipynb](Chapter_02.ipynb) |
| 3 | Unsupervised Learning and Preprocessing | Penskalaan, PCA, NMF, t-SNE, k-Means, agglomerative, DBSCAN | [Chapter_03.ipynb](Chapter_03.ipynb) |
| 4 | Representing Data and Engineering Features | One-hot, ColumnTransformer, binning, interaksi, seleksi fitur | [Chapter_04.ipynb](Chapter_04.ipynb) |
| 5 | Model Evaluation and Improvement | Cross-validation, grid search, confusion matrix, ROC, AUC | [Chapter_05.ipynb](Chapter_05.ipynb) |
| 6 | Algorithm Chains and Pipelines | Pipeline, data leakage, pencarian parameter dan model | [Chapter_06.ipynb](Chapter_06.ipynb) |
| 7 | Working with Text Data | Bag-of-words, tf-idf, n-gram, lemmatization, LDA | [Chapter_07.ipynb](Chapter_07.ipynb) |
| 8 | Wrapping Up | Produksi, A/B testing, data drift, estimator sendiri | [Chapter_08.ipynb](Chapter_08.ipynb) |

## Ringkasan setiap bab

**Bab 1: Introduction.** Machine learning dipakai ketika aturan sulit ditulis manual tetapi contoh data tersedia. Bab ini memperkenalkan pustaka dasar Python dan alur kerja lengkap pertama: memuat data iris, membaginya menjadi data latih dan uji, melihat datanya, melatih k-NN, lalu mengevaluasinya. Model 1-NN menebak benar 37 dari 38 bunga uji (akurasi 0,974).

**Bab 2: Supervised Learning.** Bab terpanjang ini membahas algoritme utama beserta parameter pengatur kompleksitasnya. Benang merahnya adalah keseimbangan antara *underfitting* dan *overfitting*. Pada data regresi 65 fitur, OLS hanya mencapai R² uji 0,21 dan Ridge menaikkannya ke 0,44. Pada data kanker, SVM tanpa penskalaan hanya mencapai akurasi 0,63 dan naik ke 0,97 setelah data diskalakan dan parameternya disetel.

**Bab 3: Unsupervised Learning and Preprocessing.** Tanpa label, tujuan berubah menjadi menemukan representasi atau kelompok. PCA memutar data ke arah varians terbesar, NMF menguraikannya menjadi bagian aditif, dan t-SNE memvisualisasikan ketetanggaan. k-Means cepat tetapi menganggap klaster bulat, agglomerative memberi hierarki, dan DBSCAN mengenali bentuk rumit serta noise. Pada data bulan sabit, DBSCAN memperoleh ARI 1,00 sedangkan k-Means 0,50.

**Bab 4: Representing Data and Engineering Features.** Representasi data sering lebih menentukan daripada pilihan model. Variabel kategori di-*encode*, fitur kontinu dapat di-*binning* atau ditambah interaksi, dan fitur hitungan diubah dengan log. Pada prediksi penyewaan sepeda Citi Bike, model yang sama naik dari R² −0,04 menjadi 0,84 hanya dengan mengganti fitur waktu mentah menjadi hari dan jam.

**Bab 5: Model Evaluation and Improvement.** Satu kali pembagian data bisa menyesatkan, jadi dipakai cross-validation dengan strategi yang sesuai struktur datanya. Grid search memilih parameter tanpa menyentuh data uji. Untuk kelas tidak seimbang, akurasi diganti precision, recall, F1, atau AUC: model yang selalu menjawab "bukan 9" sudah mendapat akurasi 0,90 dengan F1 nol.

**Bab 6: Algorithm Chains and Pipelines.** Pipeline menyatukan preprocessing dan model sehingga tidak ada informasi yang bocor saat cross-validation. Pada data yang murni acak, seleksi fitur di luar cross-validation memberi R² palsu 0,91, sedangkan pipeline memberi angka jujur −0,25. Pipeline juga memungkinkan pencarian parameter preprocessing, parameter model, dan jenis modelnya sekaligus.

**Bab 7: Working with Text Data.** Teks diubah menjadi vektor lewat bag-of-words, lalu diperbaiki dengan pembatasan kosakata, tf-idf, dan n-gram. Pada 2.000 ulasan film, akurasi cross-validation naik dari 0,825 (hitungan mentah) menjadi 0,849 (tf-idf dengan n-gram). Bab ini ditutup dengan stemming, lemmatization, dan topic modeling memakai LDA.

**Bab 8: Wrapping Up.** Bab penutup membahas hal di luar algoritme: merumuskan masalah, melibatkan manusia untuk kasus meragukan, menguji sistem dengan A/B testing, memantau pergeseran data, membuat estimator yang kompatibel dengan scikit-learn, dan arah belajar berikutnya.

## Perbedaan dari buku

| Di buku | Di repositori ini | Alasan |
|---|---|---|
| Boston Housing | Diabetes (bawaan scikit-learn) | Boston Housing dihapus dari scikit-learn sejak versi 1.2 karena masalah etika |
| Foto wajah LFW (Bab 3) | Angka tulisan tangan `load_digits`, dengan sel opsional untuk LFW | Tidak perlu unduhan besar |
| 50.000 ulasan IMDb (Bab 7) | 2.000 ulasan `movie_reviews` dari NLTK | Lebih ringan; akurasinya lebih rendah daripada di buku |

Hasil angka dapat sedikit berbeda dari buku karena versi pustaka dan dataset yang berbeda.

## Cara menjalankan

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter lab
```

Visualisasi jaringan saraf di Bab 2 juga membutuhkan program [Graphviz](https://graphviz.org/download/). Korpus NLTK untuk Bab 7 diunduh otomatis saat notebook dijalankan. Setiap notebook berdiri sendiri dan selesai dalam hitungan detik, kecuali Bab 7 yang memerlukan sekitar tiga menit.

## Referensi

- Müller, A. C., & Guido, S. *Introduction to Machine Learning with Python: A Guide for Data Scientists*. O'Reilly Media.
- [Repositori kode resmi buku](https://github.com/amueller/introduction_to_ml_with_python), sumber pustaka pembantu `mglearn` dan beberapa dataset
- [Dokumentasi scikit-learn](https://scikit-learn.org/stable/)
