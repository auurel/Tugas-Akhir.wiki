## Pendekatan: Transfer Learning + Fine-Tuning Bertahap
Ketiga arsitektur (VGG-16, ResNet-101, GoogLeNet) menggunakan bobot pre-trained dari ImageNet, kemudian disesuaikan ke domain citra MRI tumor otak melalui dua tahap pelatihan.

## Tahap 1 -> Sebelum Fine-Tuning
- Seluruh backbone (lapisan konvolusi) di-**freeze** (`requires_grad = False`)
- Classifier head diganti dengan layer baru sesuai jumlah kelas (4 kelas)
- Hanya classifier head yang dilatih
- Learning rate: `1e-3`
- Contoh (VGG-16): dari total 134.276.932 parameter, hanya **16.388** yang trainable di tahap ini

## Tahap 2 -> Fine-Tuning
Sebagian lapisan konvolusi terdalam dibuka kembali (`requires_grad = True`) untuk dilatih ulang dengan learning rate lebih kecil, agar model lebih menyesuaikan diri dengan karakteristik citra MRI:

| Arsitektur | Layer yang Dibuka | Trainable Parameters (setelah unfreeze) |
|---|---|---|
| VGG-16 | Blok konvolusi terakhir (`features[24:]`) + classifier | 126.641.668 |
| ResNet-101 | `layer4` (blok residual terdalam) + `fc` | 14.972.932 |
| GoogLeNet | `inception5` (blok inception terdalam) + `fc` | 2.330.084 |

Learning rate tahap ini: `1e-4`

## Optimisasi & Training
- **Optimizer**: Adam
- **Loss function**: Cross-Entropy Loss
- **Batch size**: 32
- **Early stopping**: patience 5 epoch berdasarkan validation loss
- **Max epoch**: 50 (dihentikan lebih awal oleh early stopping pada seluruh eksperimen)

## Evaluasi
Model dievaluasi pada test set (720 gambar) menggunakan:
- **Accuracy**
- **Precision** (macro-average)
- **Recall** (macro-average)
- **F1-Score** (macro-average & per kelas)
- Confusion matrix

Evaluasi dilakukan dua kali per arsitektur: sebelum dan sesudah fine-tuning, untuk mengukur secara langsung kontribusi fine-tuning terhadap performa masing-masing model. Hasil lengkap ada di halaman [Hasil Eksperimen](Hasil-Eksperimen).