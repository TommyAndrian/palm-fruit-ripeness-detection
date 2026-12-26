# Deteksi Tingkat Kematangan Buah Kelapa Sawit Menggunakan YOLOv8

Proyek *Object Detection* untuk mengidentifikasi tingkat kematangan buah kelapa sawit berdasarkan citra digital.

## Gambaran Umum Proyek

Proyek ini bertujuan untuk mendeteksi dan mengidentifikasi tingkat kematangan buah kelapa sawit menggunakan model YOLOv8.

Ruang lingkup proyek meliputi:

- Mendeteksi tiga kategori kematangan buah sawit: belum masak, masak, dan terlalu masak.
- Memeriksa distribusi kelas dan kualitas anotasi dataset.
- Melakukan augmentasi citra pada data pelatihan (*training*).
- Melatih model YOLOv8s dan mengevaluasi performanya menggunakan metrik Precision, Recall, mAP@50, dan mAP@50-95.

## Teknologi yang Digunakan

- Python
- Ultralytics YOLOv8
- PyTorch
- OpenCV
- Albumentations
- Roboflow
- Google Colab

## Struktur Repository

```text
palm-fruit-ripeness-detection/
├── notebooks/
│   └── palm-fruit-ripeness-detection.ipynb
├── results/
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset

Dataset diunduh dari Roboflow secara langsung saat notebook dijalankan. Notebook meminta API Key Roboflow melalui input interaktif. Jangan mengunggah API Key atau kredensial lainnya ke repository GitHub.

Informasi dataset:

- Workspace: `capstone-djnls`
- Project: `kematangan-buah-sawit-p4q5x`
- Versi: `4`
- Format ekspor: YOLOv8

**Catatan:** Akses dataset mungkin memerlukan izin dari pemilik dataset.

## Konfigurasi Pelatihan Model

| Parameter | Nilai |
|---|---:|
| Model | `yolov8s.pt` |
| Epoch | 75 |
| Batch Size | 16 |
| Ukuran Citra (Image Size) | 640 |
| Random Seed | 42 |
| Pembagian Data | 80% / 20% dari data pelatihan asli |

## Metodologi

Notebook menerapkan pemisahan data pelatihan asli menjadi data training dan validation sebelum proses augmentasi dilakukan.

Augmentasi citra hanya diterapkan pada data training. Pendekatan ini bertujuan untuk mengurangi risiko *data leakage*, yaitu kondisi ketika informasi dari data validasi secara tidak langsung memengaruhi proses pelatihan model.

Notebook ini merupakan alur kerja yang telah dirapikan berdasarkan notebook sumber agar proses eksperimen lebih terstruktur dan dapat direproduksi.

Untuk memperoleh hasil evaluasi yang baru, jalankan seluruh notebook dari awal hingga akhir. Metrik yang ditampilkan pada notebook sumber sebelumnya tidak dapat dianggap sebagai hasil dari pipeline yang telah direvisi sebelum eksperimen dijalankan ulang.

## Cara Menjalankan Proyek

1. Buka file `notebooks/palm-fruit-ripeness-detection.ipynb` menggunakan Google Colab.
2. Pilih runtime yang tersedia. Penggunaan GPU direkomendasikan untuk mempercepat proses pelatihan.
3. Jalankan sel instalasi dan konfigurasi lingkungan.
4. Masukkan API Key Roboflow milik sendiri ketika diminta.
5. Jalankan seluruh sel notebook secara berurutan.
6. Unggah citra uji pada bagian inferensi untuk mencoba model deteksi.

## Hasil dan Evaluasi

Setelah eksperimen dijalankan ulang, simpan gambar hasil prediksi, grafik pelatihan, dan ringkasan evaluasi model ke dalam direktori `results/`.

Hasil evaluasi dapat mencakup:

- Precision
- Recall
- mAP@50
- mAP@50-95
- Confusion Matrix
- Contoh hasil deteksi

Hindari mengunggah seluruh dataset atau file bobot model berukuran besar tanpa mempertimbangkan kebutuhan penyimpanan, ukuran file, dan ketentuan lisensinya.

## Penulis

**Tommy Andrian**
