# Proyek Analisis Sentimen

- **[Dicoding](dicoding.com)**
- Path: **Machine Learning**
- Course: **Belajar Fundamental Deep Learning**
- Submission Pertama (1/2): **Proyek Analisis Sentimen**.
- Nilai Submission: ⭐⭐⭐⭐⭐

## Kriteria Utama
1. Data merupakan hasil scraping secara mandiri (minimal 3.000 sampel) 
2. Melakukan tahapan ekstraksi fitur dan pelabelan data
3. Menggunakan algoritma pelatihan machine learning
4. Akurasi testing set yang didapatkan minimal harus mencapai 85%

## Kriteria Opsional atau Saran
1. Menggunakan algoritma deep learning.
2. Akurasi pada training set dan testing set di atas 92%.
3. Dataset yang digunakan untuk melatih model minimal memiliki tiga kelas.
4. Memiliki jumlah data minimal 10.000 sampel data.
5. Melakukan 3 percobaan skema pelatihan yang berbeda. Skema ini dapat dibedakan dari variasi algoritma pelatihan, metode ekstraksi fitur, pelabelan, dan pembagian data dengan memilih minimal 2 kombinasi.
    - Jika Anda tidak menerapkan saran kedua, pastikan ketiga percobaan skema pelatihan yang dilakukan memiliki akurasi testing set minimal 85%. Lalu jika Anda mencoba lebih dari tiga skema pelatihan, pastikan setidaknya ketiga percobaan di antaranya memiliki akurasi testing set minimal 85%.
    - Jika Anda juga ingin menerapkan saran kedua, pastikan percobaan pelatihan yang dilakukan memiliki akurasi pada training set dan testing set di atas 92%. Lalu jika Anda mencoba lebih dari tiga skema pelatihan, pastikan setidaknya salah satu percobaan di antaranya memiliki akurasi pada training set dan testing set di atas 92% dan sisanya 85%.
    - Berikut contoh dari 3 percobaan skema pelatihan dengan adanya 2 kombinasi yang berbeda.
        - Pelatihan: SVM,    Ekstraksi Fitur: TF-IDF,    Pembagian Data: 80/20
        - Pelatihan: RF,    Ekstraksi Fitur: Word2Vec,    Pembagian Data: 80/20
        - Pelatihan: RF,    Ekstraksi Fitur: TF-IDF,    Pembagian Data: 70/30  
6. Melakukan inference atau testing dalam file .ipynb atau .py yang menghasilkan output berupa kelas kategorikal (contoh: negatif, netral, dan positif).
    - Pastikan menyertakan bukti inferensi baik itu dalam bentuk screenshot atau output pada notebook

## Penilaian
- &starf;:
Semua kriteria utama terpenuhi, tetapi penulisan kode masih perlu banyak diperbaiki atau terindikasi melakukan plagiat.
- &starf;&starf;:
Semua kriteria utama terpenuhi, tetapi penulisan kode masih perlu diperbaiki.
- &starf;&starf;&starf;:
Semua kriteria utama terpenuhi, tetapi tidak terdapat saran yang terpenuhi.
- &starf;&starf;&starf;&starf;:
Semua kriteria utama terpenuhi dan menerapkan minimal 3 dari seluruh saran yang ada di atas.
- &starf;&starf;&starf;&starf;&starf;:
Semua kriteria utama terpenuhi dan menerapkan semua saran yang ada di atas.

## Ketentuan Submission
- Menggunakan bahasa pemrograman Python.
- File yang dikumpulkan adalah berikut:
    - Kriteria Utama
        - Notebook pelatihan model dengan format .ipynb.
        - File kode scraping dengan format .py atau .ipynb.
        - File requirements.txt.
        - Dataset hasil scraping dengan format .csv atau .json.

    - Kriteria Opsional
        - Notebook pelatihan model berisi cell inference jika menerapkan saran ke-6.
- Mengirimkan pekerjaan Anda dalam 1 folder yang telah di-zip.
- File .ipynb yang dikirim telah dijalankan terlebih dahulu sehingga output ada tanpa reviewer perlu menjalankan ulang notebook.

