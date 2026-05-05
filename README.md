# Proyek Klasifikasi Gambar: Intel Image Classification

## 👤 Informasi

* Nama: Jason Sanjaya
* Email: [cacc319d6y0490@student.devacademy.id](mailto:cacc319d6y0490@student.devacademy.id)
* ID Dicoding: CACC319D6Y0490

---

## 📌 Deskripsi Proyek

Proyek ini bertujuan untuk membangun model klasifikasi gambar menggunakan Convolutional Neural Network (CNN) dengan pendekatan **transfer learning**.

Model memanfaatkan arsitektur **MobileNetV2** sebagai feature extractor dan dikombinasikan dengan layer tambahan untuk meningkatkan performa klasifikasi.

Dataset yang digunakan adalah **Intel Image Classification** (https://www.kaggle.com/datasets/puneet6060/intel-image-classification), yang terdiri dari berbagai kategori pemandangan alam.

---

## 📂 Dataset

Dataset memiliki total lebih dari **10.000 gambar** dan terbagi ke dalam 6 kelas:

* buildings
* forest
* glacier
* mountain
* sea
* street

Dataset dibagi menjadi:

* Training set
* Validation set
* Testing set

---

## ⚙️ Arsitektur Model

Model dibangun menggunakan **Sequential API** dengan struktur:

* Rescaling Layer
* MobileNetV2 (pretrained ImageNet, frozen)
* Global Average Pooling
* Dense Layer (ReLU)
* Dropout
* Output Layer (Softmax, 6 kelas)

---

## 🔄 Data Preprocessing

Tahapan preprocessing yang dilakukan:

* Normalisasi pixel (rescaling)
* Data augmentation (hanya pada training):

  * Random Flip
  * Random Rotation
  * Random Zoom

---

## 📊 Hasil Evaluasi Model

Hasil pelatihan model:

* Training Accuracy: **0.8890**
* Validation Accuracy: **0.8870**
* Test Accuracy: **0.893**

---

## 📈 Visualisasi

Model dievaluasi menggunakan:

* Grafik Accuracy (Training vs Validation)
* Grafik Loss (Training vs Validation)

---

## 💾 Format Model

Model berhasil disimpan dalam tiga format:

1. **SavedModel**

   * Digunakan untuk deployment di server/cloud

2. **TensorFlow Lite (TFLite)**

   * Digunakan untuk perangkat mobile / embedded

3. **TensorFlow.js (TFJS)**

   * Digunakan untuk aplikasi berbasis web

---

## 🔍 Inference

Model telah diuji menggunakan data baru dan mampu memprediksi kelas gambar dengan baik.

Contoh output: Street: 0.99

Inference dilakukan menggunakan model: TFLite


## 📁 Struktur Folder

```
submission/
├── tfjs_model/
│   ├── model.json
│   └── group1-shard1of1.bin
├── tflite/
│   ├── model.tflite
│   └── label.txt
├── saved_model/
│   ├── saved_model.pb
│   └── variables/
├── notebook.ipynb
├── README.md
└── requirements.txt
```

---

## 🧠 Kesimpulan

Model CNN berbasis transfer learning dengan MobileNetV2 berhasil:

* mengklasifikasikan gambar dengan akurasi tinggi
* memenuhi seluruh kriteria proyek
* dapat di-deploy ke berbagai platform (web, mobile, server)

---
