## Sumber
**Brain Tumor MRI Dataset** — Bhuvaji et al. (2020), source on Kaggle.

## Kelas
Dataset terdiri dari 4 kelas, **balanced sempurna** (masing-masing 25% dari total data):
| Kelas | Training | Testing | Total | Persentase |
|---|---|---|---|---|
| Glioma | 1400 | 400 | 1800 | 25.0% |
| Meningioma | 1400 | 400 | 1800 | 25.0% |
| No Tumor (`notumor`) | 1400 | 400 | 1800 | 25.0% |
| Pituitary | 1400 | 400 | 1800 | 25.0% |
| **TOTAL** | **5600** | **1600** | **7200** | 100% |

## Karakteristik Citra
- Ukuran: seragam **512×512 piksel**
- Mode warna: **campuran**, ada yang grayscale (`L`) dan ada yang RGB, sehingga perlu dikonversi paksa ke 3-channel saat preprocessing

## Split Data
Split Training/Testing bawaan dataset **tidak** mengikuti rasio 80:10:10 yang ditetapkan pada metodologi penelitian (rasio aslinya sekitar 69:0:22, tanpa validation set terpisah). Oleh karena itu, seluruh data (Training + Testing = 7200 gambar) digabung menjadi satu pool, kemudian displit ulang secara acak (seed = 42, untuk reproducibility) menjadi:

| Subset | Jumlah | Persentase |
|---|---|---|
| Training | 5760 | 80.0% |
| Validasi | 720 | 10.0% |
| Testing | 720 | 10.0% |

## Preprocessing
- Resize ke 224×224 piksel (ukuran standar input VGG-16/ResNet-101/GoogLeNet)
- Konversi paksa ke 3-channel RGB (karena ada campuran grayscale/RGB di sumber data)
- Normalisasi menggunakan mean/std ImageNet: `mean=[0.485, 0.456, 0.406]`, `std=[0.229, 0.224, 0.225]`
- Augmentasi dinamis (on-the-fly) khusus data training: horizontal flip (p=0.5), rotasi ±10°, color jitter (brightness & contrast 0.1)

Augmentasi bersifat **dinamis**: telah diverifikasi bahwa jumlah data training tetap 5760 gambar sebelum dan sesudah transform augmentasi terpasang; augmentasi hanya menambah variasi tampilan yang dilihat model pada tiap epoch, bukan menambah jumlah file secara fisik.
