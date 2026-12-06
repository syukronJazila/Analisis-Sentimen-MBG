# 🔍 Prediksi Sentimen dan Analisis Komentar YouTube Terkait Program Makan Bergizi Gratis (MBG)

## 📌 Deskripsi Proyek
Proyek ini bertujuan melakukan **analisis sentimen masyarakat Indonesia** terhadap program **Makan Bergizi Gratis (MBG)** berdasarkan komentar pengguna di YouTube.

Data dikumpulkan dari berbagai jenis video yang membahas MBG, seperti:

- Kanal berita nasional  
- Konten kreator / podcast sosial-politik-ekonomi  
- Video umum / shorts / review menu MBG / reaksi masyarakat  

Topik video diambil menggunakan kata kunci seperti:

- makan bergizi gratis  
- program makan bergizi gratis  
- MBG Indonesia  
- dapur MBG  
- SPPG  
- uji coba makan bergizi gratis  
- gaji MBG  
- anggaran MBG  

Total dataset yang berhasil dikumpulkan berjumlah sekitar **29.000 komentar YouTube**.

---


## 🌐 Demo Website

Link Website: 

[https://syukronjazila.github.io/Analisis-Sentimen-MBG/](https://syukronjazila.github.io/Analisis-Sentimen-MBG/)

Proyek ini juga telah dikembangkan menjadi **website prediksi sentimen interaktif** yang memungkinkan pengguna melakukan analisis sentimen secara langsung melalui browser.

Pengguna cukup memasukkan komentar atau opini terkait MBG, lalu sistem AI akan memprediksi hasil sentimen menjadi:

- Negative  
- Neutral  
- Positive  

Website menggunakan model **BiLSTM yang telah dikonversi ke ONNX**, sehingga inference dapat berjalan langsung di browser menggunakan JavaScript tanpa backend server.

### Tampilan Website

![Website Preview](images/website-preview.png)

### Fitur Website

- Prediksi sentimen real-time  
- Berjalan langsung di browser  
- Tidak memerlukan server Python  
- Cepat dan ringan menggunakan ONNX Runtime Web  
- Menampilkan confidence score tiap kelas sentimen

---

## 📊 Distribusi Dataset

Visualisasi berikut menunjukkan persebaran jumlah data pada masing-masing kelas sentimen (**Negative, Neutral, Positive**) setelah proses pelabelan dataset.

Distribusi kelas penting untuk melihat keseimbangan data yang digunakan saat pelatihan model, karena komposisi data dapat memengaruhi performa klasifikasi.

![Distribusi Kelas](images/distribusi%20kelas.png)

---

## 🎯 Tujuan Proyek

- Mengetahui opini masyarakat terhadap program MBG  
- Mengklasifikasikan komentar menjadi **positif, netral, negatif**  
- Membandingkan performa **Machine Learning** dan **Deep Learning**  
- Membangun sistem prediksi sentimen otomatis

---

## 🏷️ Kelas Sentimen

| Label | Keterangan |
|------|------------|
| Negative | Kritik, penolakan, keluhan |
| Neutral | Informatif, tanya jawab |
| Positive | Dukungan, apresiasi, optimis |

---

## ⚙️ Proses Pengolahan Data

### 1️⃣ Scraping Data
Mengambil komentar YouTube dari puluhan video bertema MBG menggunakan Python.

### 2️⃣ Preprocessing Teks

- Case Folding  
- Cleaning Text  
- Tokenizing  
- Stopword Removal  
- Stemming Bahasa Indonesia  
- Normalisasi Slangword

### 3️⃣ Feature Engineering

**Machine Learning**
- TF-IDF Vectorizer

**Deep Learning**
- Tokenizer  
- Sequence Padding  
- Embedding Layer

---

## 🤖 Model yang Digunakan

### Machine Learning
- Stacking Ensemble  
- Linear SVC  
- Logistic Regression  

### Deep Learning
- Bidirectional LSTM (BiLSTM)

---

## 📈 Hasil Model

🏆 Model terbaik adalah **BiLSTM**

- Akurasi: **±89%**
- Multi-class Sentiment Classification (3 kelas)

> Hasil dapat berbeda tergantung split data dan tuning parameter.

---

## 📁 Struktur Folder

```bash
Data/
├── Raw/               # Dataset mentah + notebook scraping
└── Preprocessed/      # Dataset hasil preprocessing

Model/
├── Machine-Learning/  # Training & saved model ML
├── Deep-Learning/     # Training & saved model DL
└── inference.ipynb    # Prediksi data baru

```


# 🚀 Cara Menjalankan Proyek

## 1. Clone Repository

```
git clone https://github.com/syukronJazila/Analisis-Sentimen-MBG.git
cd nama-repo
```

## 2. Install Dependency
```bash
pip install -r requirements.txt
```

## 3. Jalankan Notebook Training / Inference
```bash
jupyter notebook
```

Lalu buka:

- Model/inference.ipynb → Prediksi sentimen baru  
- Notebook training lainnya sesuai kebutuhan  

---

# 🛠️ Teknologi

- Python  
- Pandas  
- Scikit-learn  
- TensorFlow / Keras  
- NLTK  
- ONNX
- JavaScript
- ONNX Runtime Web
- Sastrawi / MPStemmer  
- Matplotlib / Seaborn  

---

# 📌 Kesimpulan

Sentimen masyarakat terhadap program MBG cukup beragam, dengan dominasi komentar positif dan negatif, serta sentimen netral terkait implementasi, anggaran, dan efektivitas program.

Model berbasis TF-IDF + Machine Learning masih kompetitif, sedangkan BiLSTM memberikan performa terbaik.

---

# 👨‍💻 Author

Muhammad Syukron Jazila

---

# 📄 License

Licensed under [MIT License](https://github.com/syukronJazila/parkour-ruokrap/blob/main/LICENSE)

Silakan digunakan, dipelajari, dimodifikasi, dan dikembangkan kembali dengan tetap mencantumkan atribusi kepada pembuat proyek.
