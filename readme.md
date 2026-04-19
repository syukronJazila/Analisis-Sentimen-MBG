# Analisis Sentimen Komentar di YouTube terkait Program Makan Bergizi Gratis (MBG)

## Deskripsi Proyek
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

## Tujuan Proyek

- Mengetahui opini masyarakat terhadap program MBG  
- Mengelompokkan komentar menjadi sentimen positif, netral, dan negatif  
- Membandingkan performa model Machine Learning dan Deep Learning  

---

## Kelas Sentimen

Dataset diklasifikasikan ke dalam **3 kelas sentimen**:

| Label | Keterangan |
|------|------------|
| Negative | Komentar bernada kritik, penolakan, keluhan |
| Neutral | Komentar informatif, tanya jawab, netral |
| Positive | Komentar mendukung, apresiasi, optimis |

---

## Tahapan Proses

### 1. Scraping Data
Mengambil komentar YouTube menggunakan Python dari puluhan video bertema MBG.

### 2. Preprocessing Teks
Data dibersihkan menggunakan tahapan:

- Case folding  
- Cleaning text  
- Tokenizing  
- Stopword removal  
- Stemming Bahasa Indonesia  

### 3. Feature Engineering

Untuk Machine Learning:

- TF-IDF Vectorization

Untuk Deep Learning:

- Tokenizer  
- Sequence Padding  
- Embedding Layer  

---

## Model yang Digunakan

### Machine Learning

- Stacking Ensemble  
- Linear SVC  
- Logistic Regression  

### Deep Learning

- Bidirectional LSTM (BiLSTM)

---

## Hasil Model

Model terbaik yaitu BiLSTM menghasilkan akurasi sekitar:

**±89%**

(hasil dapat berbeda tergantung split data dan tuning parameter)

---

## Struktur File

### Folder `Data/`

Berisi seluruh data yang digunakan dalam proyek.

- `Data/Raw/`  
  Berisi dataset mentah hasil scraping komentar YouTube beserta notebook proses scraping data.

- `Data/Preprocessed/`  
  Berisi dataset yang telah melalui tahap preprocessing serta notebook proses pembersihan dan persiapan data.

---

### Folder `Model/`

Berisi proses pelatihan model serta file model yang telah disimpan.

- `Model/Machine-Learning/`  
  Berisi notebook pelatihan model Machine Learning serta model hasil training yang telah disimpan.

- `Model/Deep-Learning/`  
  Berisi notebook pelatihan model Deep Learning serta model hasil training yang telah disimpan.

---

### File `Model/inference.ipynb`

Berisi notebook untuk melakukan prediksi sentimen pada data baru menggunakan model yang telah dilatih.

---

## Teknologi yang Digunakan

- Python  
- Pandas  
- Scikit-learn  
- TensorFlow / Keras  
- NLTK  
- Sastrawi / MPStemmer  
- Matplotlib / Seaborn  

---

## Kesimpulan

Sentimen masyarakat terhadap program MBG cukup beragam, dengan dominasi komentar **positif dan negatif**, namun tetap terdapat sentimen netral terkait implementasi, anggaran, dan efektivitas program.

Model Machine Learning berbasis TF-IDF masih sangat kompetitif, sementara BiLSTM memberikan pendekatan Deep Learning yang lebih modern untuk klasifikasi teks.

---

## Author

Muhammad Syukron Jazila

## License

Project ini menggunakan lisensi [MIT](https://github.com/syukronJazila/parkour-ruokrap/blob/main/LICENSE).

Silakan digunakan, dipelajari, dimodifikasi, dan dikembangkan kembali dengan tetap mencantumkan atribusi kepada pembuat proyek.

---