## Ringkasan Perbandingan (Test Set, 720 gambar)

| Arsitektur | F1 Sebelum FT | F1 Sesudah FT | Peningkatan F1 | Accuracy Sebelum FT | Accuracy Sesudah FT |
|---|---|---|---|---|---|
| **VGG-16** | 0.8821 | 0.9537 | +0.0716 | 0.8792 | 0.9528 |
| **ResNet-101** | 0.8816 | 0.9765 | +0.0949 | 0.8819 | 0.9764 |
| **GoogLeNet** | 0.8850 | **0.9893** | **+0.1043** | 0.8847 | **0.9889** |

> **GoogLeNet** mencatatkan performa akhir tertinggi (F1 = 0.9893, Accuracy = 98.89%) **dan** peningkatan terbesar akibat fine-tuning (+0.1043) dibanding dua arsitektur lainnya.

## Detail per Arsitektur

### VGG-16
| Tahap | Accuracy | Precision | Recall | F1-Score | Epoch (early stop) |
|---|---|---|---|---|---|
| Sebelum FT | 0.8792 | 0.8834 | 0.8826 | 0.8821 | 22 |
| Sesudah FT | 0.9528 | 0.9539 | 0.9537 | 0.9537 | 8 |

Trainable parameters: 16,388 (sebelum Fine-Tuning) → 126,641,668 (sesudah Fine-Tuning, unfreeze blok konvolusi terakhir + classifier)

**Classification report (sesudah Fine-Tuning):**
| Kelas | Precision | Recall | F1-Score |
|---|---|---|---|
| Glioma | 0.93 | 0.95 | 0.94 |
| Meningioma | 0.92 | 0.91 | 0.91 |
| No Tumor | 0.98 | 0.99 | 0.98 |
| Pituitary | 0.99 | 0.96 | 0.98 |

### ResNet-101
| Tahap | Accuracy | Precision | Recall | F1-Score | Epoch (early stop) |
|---|---|---|---|---|---|
| Sebelum FT | 0.8819 | 0.8814 | 0.8849 | 0.8816 | 23 |
| Sesudah FT | 0.9764 | 0.9770 | 0.9763 | 0.9765 | 17 |

Trainable parameters: (classifier only) → 14,972,932 (sesudah Fine-Tuning, unfreeze `layer4` + `fc`)

**Classification report (sesudah Fine-Tuning):**

| Kelas | Precision | Recall | F1-Score |
|---|---|---|---|
| Glioma | 0.97 | 0.98 | 0.98 |
| Meningioma | 0.98 | 0.94 | 0.96 |
| No Tumor | 0.99 | 0.98 | 0.98 |
| Pituitary | 0.97 | 1.00 | 0.98 |

### GoogLeNet
| Tahap | Accuracy | Precision | Recall | F1-Score | Epoch (early stop) |
|---|---|---|---|---|---|
| Sebelum FT | 0.8847 | 0.8845 | 0.8880 | 0.8850 | 31 |
| Sesudah FT | 0.9889 | 0.9893 | 0.9893 | 0.9893 | 17 |

Trainable parameters: (classifier only) → 2,330,084 (sesudah Fine-Tuning, unfreeze `inception5` + `fc`) parameter trainable **paling sedikit** di antara ketiganya, namun hasil akhirnya **paling tinggi**.

**Classification report (sesudah FineTuning):**

| Kelas | Precision | Recall | F1-Score |
|---|---|---|---|
| Glioma | 0.98 | 0.98 | 0.98 |
| Meningioma | 0.98 | 0.98 | 0.98 |
| No Tumor | 1.00 | 1.00 | 1.00 |
| Pituitary | 0.99 | 1.00 | 0.99 |