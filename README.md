# Praktikum ML untuk Data Gambar: Klasifikasi Angka Tulisan Tangan dengan k-NN

Notebook praktikum **Implementasi AI, Pertemuan 12**. Model *k-Nearest Neighbors* (k-NN) mengenali angka 0–9 dari gambar tulisan tangan berukuran 8 × 8 piksel. Percobaan awal sengaja menghasilkan akurasi yang kurang bagus, lalu Anda memperbaikinya melalui tiga eksperimen.

## Isi Repo

| File | Keterangan |
|---|---|
| `Praktikum_ML_Klasifikasi_Gambar_Angka_M12.ipynb` | Notebook praktikum: dataset, pra-pemrosesan, k-NN, evaluasi, prediksi, dan tiga eksperimen |
| `README.md` | Petunjuk ini |

## Langkah Pengerjaan

1. **Fork repo ini.** Klik tombol **Fork** di kanan atas, lalu **Create fork**. Repo salinan akan muncul di akun GitHub Anda, misalnya `github.com/<username-anda>/praktikum-ml-gambar`.
2. **Buka notebook dari fork Anda.** Di repo fork, klik file `Praktikum_ML_Klasifikasi_Gambar_Angka_M12.ipynb`, lalu salin alamatnya dari address bar.
3. **Buka di Google Colab.** Pilih **File → Open notebook → GitHub**, tempel alamat tadi, lalu tekan **Enter**. Pastikan alamat yang terbuka memuat username Anda, bukan `sandysr-ug`.
4. **Jalankan seluruh sel:** **Runtime → Run all**. Runtime CPU sudah cukup, tidak perlu GPU.
5. **Simpan ke fork Anda.** Klik tautan **Save in GitHub to keep changes** di samping judul notebook, tulis pesan commit, misalnya `percobaan awal`, lalu klik **OK**.
6. **Kerjakan tiga eksperimen** di bagian 10 notebook. Setiap selesai satu eksperimen, simpan lagi dengan pesan commit yang jelas, misalnya `eksperimen 1: latih 30, K=1`.

> **Ingat:**
> - Jangan memakai tombol *Open in Colab* di dalam notebook. Tombol itu membuka notebook milik dosen, sehingga hasil kerja Anda tidak bisa disimpan ke fork.
> - Ctrl+S hanya menyimpan ke Google Drive, bukan ke GitHub.
> - Biarkan fork Anda **Public** agar dosen dapat membukanya.

## Dataset

*Optical Recognition of Handwritten Digits* (UCI Machine Learning Repository), dimuat lewat `sklearn.datasets.load_digits`: 1.797 gambar 8 × 8 piksel, nilai piksel 0–16, 10 kelas. Tidak perlu mengunduh atau mengunggah file.

## Kebutuhan

Google Colab dengan pustaka bawaan: `numpy`, `pandas`, `matplotlib`, dan `scikit-learn`. Seluruh notebook selesai dalam beberapa detik.
