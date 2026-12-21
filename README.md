# Praktikum ML untuk Data Gambar: Klasifikasi Angka Tulisan Tangan dengan k-NN

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sandysr-ug/praktikum-ml-gambar/blob/main/Praktikum_ML_Klasifikasi_Gambar_Angka_M12.ipynb)

Notebook praktikum **Implementasi AI, Pertemuan 12**. Model *k-Nearest Neighbors* (k-NN) mengenali angka 0–9 dari gambar tulisan tangan berukuran 8 × 8 piksel. Percobaan awal sengaja menghasilkan akurasi yang kurang bagus, lalu Anda memperbaikinya melalui tiga eksperimen.

## Isi Repo

| File | Keterangan |
|---|---|
| `Praktikum_ML_Klasifikasi_Gambar_Angka_M12.ipynb` | Notebook praktikum: dataset, pra-pemrosesan, k-NN, evaluasi, prediksi, dan tiga eksperimen |
| `README.md` | Petunjuk ini |

## Langkah Pengerjaan

1. Siapkan akun GitHub dan buat repo baru milik Anda, misalnya `praktikum-m12`, dengan akses **Public**.
2. Klik tombol **Open in Colab** di atas. Notebook terbuka di Google Colab.
3. Jalankan seluruh sel: **Runtime → Run all**. Runtime CPU sudah cukup, tidak perlu GPU.
4. Simpan salinan ke repo **milik Anda sendiri**: klik tautan **Save in GitHub to keep changes** di samping judul notebook (jika tidak muncul, pilih **File → Save a copy in GitHub**). Pilih repo Anda, tulis pesan commit, misalnya `percobaan awal`, lalu klik **OK**.
5. Kerjakan tiga eksperimen di bagian 10 notebook. Setiap selesai satu eksperimen, simpan lagi ke GitHub dengan pesan commit yang jelas, misalnya `eksperimen 1: latih 30, K=1`.

> **Ingat:** Ctrl+S hanya menyimpan ke Google Drive, bukan ke GitHub. Jangan mengubah repo ini; kerjakan di salinan Anda.

## Dataset

*Optical Recognition of Handwritten Digits* (UCI Machine Learning Repository), dimuat lewat `sklearn.datasets.load_digits`: 1.797 gambar 8 × 8 piksel, nilai piksel 0–16, 10 kelas. Tidak perlu mengunduh atau mengunggah file.

## Kebutuhan

Google Colab dengan pustaka bawaan: `numpy`, `pandas`, `matplotlib`, dan `scikit-learn`. Seluruh notebook selesai dalam beberapa detik.
