# Proyek Klasifikasi Gambar - Intel Image Classification

---

## Deskripsi Proyek

Proyek ini bertujuan untuk membangun model Convolutional Neural Network (CNN) menggunakan TensorFlow untuk melakukan klasifikasi gambar natural scene menjadi 6 kelas, yaitu:

- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

Dataset yang digunakan adalah **Intel Image Classification Dataset** yang berisi lebih dari 25.000 gambar.

---

## Arsitektur Model

Model dibangun menggunakan:

- Sequential Model
- Conv2D Layer
- MaxPooling2D
- Dropout
- Dense Layer (Softmax)

Optimizer: Adam  
Loss Function: Categorical Crossentropy  

---

##  Hasil Evaluasi

- Training Accuracy: 87%
- Testing Accuracy: 86%

Model memenuhi kriteria minimal akurasi ≥ 85%.

---

## Visualisasi

Model telah divisualisasikan menggunakan:
- Plot Accuracy
- Plot Loss
- Confusion Matrix

---

##  Format Model

Model disimpan dalam 3 format:

- SavedModel
- TensorFlow Lite (TFLite)
- TensorFlow.js (TFJS)

---

