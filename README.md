# Proyek Akhir Visi Komputer — Kelompok 6

## Segmentasi Vegetasi pada Lahan Pertanian Menggunakan Pengolahan Citra dan CNN (U-Net) pada Dataset CWFID

**Mata kuliah:** KEB1412 Visi Komputer (Kelas P1)  
**Program studi:** Sarjana Kecerdasan Buatan, Sekolah Sains Data, Matematika dan Informatika, IPB University  
**Dosen pengampu:** Prof. Dr. Yeni Herdiyeni  
**Proyek:** Proyek 2 — Segmentasi vegetasi pada lahan pertanian menggunakan pengolahan citra dan CNN

---

## Anggota Kelompok

| No | Nama | NIM | Peran |
|---|---|---|---|
| 1 | Danish Hafid Wibisono | M0405241055 | Notebook |
| 2 | Muhammad Ridho Dwi Kuncoro | M0405241030 | Notebook |
| 3 | Hafidz Syadi Ismallah Hidayat | M0405241061 | Notebook |
| 4 | Saskia Ananda Putri | M0405241052 | Laporan |
| 5 | Thogianna Anggitouli Metanoia Sinaga | M0405241077 | Laporan |
| 6 | Aqilah Callysta Abygail Febyan | M0405241073 | Laporan |

---

## Ringkasan Proyek

Proyek ini membandingkan segmentasi vegetasi klasik dengan U-Net ringan pada 60 citra lahan wortel organik dari Crop/Weed Field Image Dataset (CWFID). Target segmentasi dibatasi pada kelas biner vegetasi versus non-vegetasi.

- **Data:** 60 citra PNG RGB 8-bit berukuran 1296 × 966 piksel, 60 mask biner, dan 120 berkas anotasi (60 PNG + 60 YAML).
- **Split tetap (seed 42):** 32 train, 8 validasi, 20 test. Data test mengikuti split resmi CWFID.
- **Skenario:**
  - **E1:** segmentasi klasik berbasis warna (Excess Green + Otsu dan pembanding HSV) dengan threshold serta operasi morfologi yang dipilih pada data validasi.
  - **E2:** segmentasi biner dengan U-Net ringan (467.169 parameter), dilatih dari nol di CPU; tuning hyperparameter (random search 4 trial) hanya memakai data validasi.
  - **E3:** post-processing morfologi opening/closing pada mask prediksi E2 tanpa pelatihan ulang; kernel dipilih pada data validasi.
- **Metrik:** IoU dan Dice kelas vegetasi, waktu pemrosesan, serta analisis lubang, noise, batas mask, dan contoh kegagalan.

### Hasil utama pada data test

| Skenario | IoU | Dice | Waktu |
|---|---|---|---|
| E1 — ExG + Otsu (open=0, close=7) | 0,8896 | 0,9414 | 39,86 ms |
| E2 — U-Net ringan (baseline v2, ambang 0,55) | **0,9022** | **0,9485** | 211,38 ms |
| E3 — Morfologi pasca-E2 (k = 0) | 0,9022 | 0,9485 | 211,38 ms |

U-Net unggul tipis atas metode klasik, tetapi E1 sangat kompetitif. Kernel morfologi global k > 0 menekan komponen kecil dan lubang, namun menurunkan IoU/Dice sehingga tidak dipilih (E3 resmi identik dengan E2). Kegagalan E2 didominasi error batas: 97,8% galat berada di pita ≤ 3 piksel. Tiga citra terburuk E2: 010, 022, dan 039.

---

## Dataset

- **Nama:** Crop/Weed Field Image Dataset (CWFID)
- **Sumber resmi:** https://github.com/cwfid/dataset
- **Referensi:** Haug, S., & Ostermann, J. (2015). A crop/weed field image dataset for the evaluation of computer vision based precision agriculture tasks. Dalam *Computer Vision – ECCV 2014 Workshops* (LNCS Vol. 8928, hlm. 105–116). Springer. https://doi.org/10.1007/978-3-319-16220-1_8
- **Lisensi:** Non-komersial; wajib menyitasi Haug & Ostermann (2015) sesuai README dataset.
- **Berkas lokal:** `dataset-1.0/` berisi `images/` (60 citra), `masks/` (60 mask), `annotations/` (60 PNG + 60 YAML), `README.md`, dan `train_test_split.yaml`.

---

## Struktur Repositori

```text
.
├── Proyek2_Segmentasi_Vegetasi_CWFID_Final_revisi.ipynb   # Notebook final (63 sel)
├── dataset-1.0/                                           # Dataset CWFID lengkap
├── dokumen/
│   ├── Laporan_Teknis_Proyek2_CWFID_Kelompok6.docx / .pdf
│   ├── Presentasi_Proyek2_CWFID_Kelompok6.pptx / .pdf
│   ├── Daftar_Sumber_Data_dan_Kontribusi_Kelompok6.docx / .pdf
│   └── figures/                                           # Gambar untuk laporan
├── outputs_project2_final/
│   ├── tables/                                            # Tabel hasil eksperimen (*.csv)
│   ├── metrics/                                           # Ringkasan metrik dan konfigurasi (*.json)
│   ├── figures/                                           # Gambar hasil eksperimen (*.png)
│   ├── models/                                            # Model final E2 (unet_cwfid_final.pt)
│   ├── predictions/                                       # Prediksi test final (preds_test_final.npz)
│   ├── tuning/                                            # Hasil random search dan model tuning
│   └── baseline_v2/                                       # Baseline U-Net v2 (model + hasil)
├── requirements.txt                                       # Daftar dependensi Python
└── README.md
```

---

## Cara Menjalankan Notebook

1. Buka `Proyek2_Segmentasi_Vegetasi_CWFID_Final_revisi.ipynb` di Jupyter Notebook atau Google Colab.
2. Pasang dependensi dengan `pip install -r requirements.txt` (pustaka utama: `numpy`, `pandas`, `matplotlib`, `opencv-python`, `torch`, `pyyaml`, `pillow`, `scipy`).
3. Pastikan folder `dataset-1.0/` berada di direktori yang sama dengan notebook. Notebook membaca citra/mask dari folder tersebut dan menulis hasil ke `outputs_project2_final/`.
4. Seluruh eksperimen menggunakan `SEED = 42`; pelatihan dan evaluasi dapat dijalankan di CPU. Model final dan seluruh keluaran yang sudah dijalankan tersedia di `outputs_project2_final/`.

---

## Dokumen dan Tautan

- **Laporan teknis:** `dokumen/Laporan_Teknis_Proyek2_CWFID_Kelompok6.pdf`
- **Slide presentasi:** `dokumen/Presentasi_Proyek2_CWFID_Kelompok6.pdf`
- **Daftar sumber data dan kontribusi anggota:** `dokumen/Daftar_Sumber_Data_dan_Kontribusi_Kelompok6.pdf`
- **Video presentasi (10 menit):** https://drive.google.com/drive/folders/1LpYx8bc8F_MqhBIiOe2Lnj3NX21LZYE3?usp=sharing
- **Repositori GitHub:** https://github.com/DanishXD/PROJECT-AKHIR-VISKOM-KELOMPOK-6
