# Scale-Invariant Feature Transform (SIFT) 📷✨

Repository ini berisi implementasi algoritma **Scale-Invariant Feature Transform (SIFT)** untuk mata kuliah **Visi Komputer**.  
Projek ini mencakup tahapan mulai dari **deteksi keypoint**, **analisis Scale-Space**, **pencocokan fitur (Feature Matching)**, hingga **pembuatan panorama sederhana (Image Stitching)**.

---

## 📂 Struktur Direktori

Pastikan struktur folder tugas dikumpulkan sesuai format berikut:
```
SIFT/
├── code/ # Berisi kode program Python
├── images/ # Dataset citra asli yang digunakan sebagai input
├── results/ # Hasil visualisasi output (Keypoints, Matching, Panorama)
├── laporan.pdf # Laporan resmi menggunakan template IEEE
└── README.md # Dokumentasi projek
```
---

## 🚀 Fitur & Implementasi

Projek ini terbagi menjadi empat bagian utama:

- **Bagian A**  
  Visualisasi Keypoint SIFT (lingkaran skala dan orientasi).

- **Bagian B**  
  Analisis *Scale Space* dan *Difference of Gaussian (DoG)*.

- **Bagian C**  
  Feature Matching menggunakan **Brute-Force Matcher** dan **Lowe's Ratio Test**.

- **Bagian D**  
  Pembuatan Panorama (*Image Stitching*) menggunakan **Homography dengan RANSAC**.

---

## 🛠️ Requirements

Program dikembangkan menggunakan **Python** dengan library berikut:

- `opencv-python`
- `matplotlib`
- `numpy`

Install seluruh dependensi menggunakan perintah berikut:

```bash
pip install -r requirements.txt
