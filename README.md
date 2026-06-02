# Dokumentasi Capstone Project - AI Models 🤖

Repositori ini berisi dokumentasi lengkap mencakup *dataset*, *data preprocessing*, dan pelatihan model Artificial Intelligence (AI) untuk *backend* Capstone Project. 

Fokus utama dari AI ini adalah pengembangan dua fitur edukasi pintar:
1. **Knowledge Tracing:** Memprediksi tingkat penguasaan (mastery) materi pengguna berdasarkan riwayat pengerjaan kuis menggunakan model *Deep Learning* (LSTM).
2. **Course Recommendation:** Memberikan rekomendasi kursus yang dipersonalisasi menggunakan arsitektur *Bi-Encoder / Semantic Search* (SBERT).

## 📁 Struktur Repositori

- **`AI_Models/`**
  - `[Capstone]Knowledge_Tracing.ipynb` : Notebook pelatihan model arsitektur LSTM untuk memprediksi performa belajar.
  - `[Capstone]Course_Recommendation_Embeddings.ipynb` : Notebook untuk mengekstraksi data teks kursus menjadi representasi vektor (Embeddings) menggunakan HuggingFace `sentence-transformers`.
  
- **`Data_Preprocessing/`**
  - `[Capstone]Data_Coursera.ipynb` : Pembersihan dan penyiapan dataset kursus (Coursera) untuk sistem rekomendasi.
  - `[Capstone]Data_Junyi.ipynb` : Pemrosesan riwayat interaksi log siswa (Junyi Academy) untuk model Knowledge Tracing.

- **`Dataset/`**
  - Folder ini berisi sekumpulan data mentah (*raw data*) dan data yang telah dibersihkan yang digunakan dalam proyek ini (termasuk data `coursera_courses.csv` dan log Junyi).

## 🛠️ Teknologi yang Digunakan
- **Bahasa:** Python 3.x
- **Machine Learning / Deep Learning Frameworks:** TensorFlow / Keras, PyTorch
- **NLP & Semantic Search:** HuggingFace `sentence-transformers`
- **Data Manipulation:** Pandas, NumPy, Scikit-learn
- **Environment:** Jupyter Notebook / Google Colab

## 🚀 Cara Penggunaan
1. Disarankan untuk menjalankan notebook ini melalui **Google Colab** atau *environment* Jupyter Notebook lokal.
2. Untuk mereproduksi data, jalankan *notebook* di folder `Data_Preprocessing/` terlebih dahulu.
3. Setelah data siap, buka dan jalankan *notebook* di folder `AI_Models/` untuk melakukan *training* model dan *generate file* hasil (`.keras` dan `.npy`).
