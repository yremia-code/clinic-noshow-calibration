# Evaluasi Cost-Sensitive Machine Learning, Ambang Batas Keputusan, dan Kalibrasi Probabilitas untuk Prediksi Ketidakhadiran Pasien (No-Show) Berbasis Kapasitas Klinik

Repositori ini berisi kode sumber eksperimen, protokol evaluasi berbasis waktu (_temporal split_), serta matriks sintesis literatur untuk penelitian prediksi ketidakhadiran janji temu medis (_medical appointment no-show_) pada kapasitas intervensi klinik terbatas.

## Anggota Kelompok

- **Yeremia Ega Wahyudi** — Program Studi Sarjana Terapan Teknik Informatika, Politeknik Elektronika Negeri Surabaya (PENS)
- **Yoga Prastyo Bayu Laksono** — Program Studi Sarjana Terapan Teknik Informatika, Politeknik Elektronika Negeri Surabaya (PENS)

## Struktur Repositori

```text
├── notebooks/
│   └── Clinic_NoShow_Calibration_Evaluation.ipynb   # Notebook utama eksperimen (Google Colab / Jupyter)
├── docs/
│   └── Matriks_Sintesis_Literatur.csv               # Tabel matriks tinjauan literatur (8 studi utama)
├── requirements.txt                                 # Daftar dependensi pustaka Python
└── README.md                                        # Dokumentasi dan panduan reprodusibilitas
```

## Sumber Dataset

Penelitian ini menggunakan dataset publik **Medical Appointment No Shows** (`KaggleV2-May-2016.csv`, lisensi CC0: Public Domain) yang tersedia di Kaggle:

- Tautan Dataset: [Kaggle - Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments)

> **Catatan Reprodusibilitas:** Pada _notebook_ eksperimen, dataset diunduh secara otomatis melalui Google Drive _mirror_ menggunakan `gdown`, atau Anda dapat meletakkan berkas `KaggleV2-May-2016.csv` secara langsung di direktori kerja yang sama dengan _notebook_.

## Ringkasan Metodologi & Skenario Pengujian

Seluruh eksperimen dijalankan secara deterministik menggunakan `SEED = 42` dengan skema pembagian data kronologis (**Temporal Split 60:20:20** berdasarkan tanggal unik pemeriksaan `AppointmentDay`):

1. **Baseline (`Threshold = 0.50`):** Evaluasi model `LogisticRegression` dan `RandomForestClassifier` dengan pembobotan `class_weight="balanced"`.
2. **Skenario A (_Threshold Tuning_):** Perbandingan penyetelan ambang batas berbasis maksimalisasi _F2-score_ (`0.41` untuk LR; `0.35` untuk RF) melawan ambang batas berbasis kuantil ke-90 (`0.714` untuk LR; `0.616` untuk RF) untuk kapasitas intervensi 10%.
3. **Skenario B (_Probability Calibration_):** Kalibrasi probabilitas menggunakan `IsotonicRegression(out_of_bounds="clip")` pada data _validation_ untuk mengoreksi distorsi _Brier score_.
4. **Skenario C (_Capacity-Constrained Outreach Top-10%_):** Simulasi pemeringkatan `k = 2.645` jadwal teratas pada data _test_ menggunakan probabilitas mentah dibandingkan probabilitas terkalibrasi (`Precision@10%`, `Recall@10%`, dan `Lift@10%`).

## Cara Menjalankan Eksperimen

1. Kloning repositori ini atau buka berkas `notebooks/Clinic_NoShow_Calibration_Evaluation.ipynb` di Google Colab.
2. Jika menjalankan secara lokal, instal dependensi terlebih dahulu:
   ```bash
   pip install -r requirements.txt
   ```
3. Jalankan seluruh sel secara berurutan (_Restart & Run All_) untuk mereproduksi seluruh metrik evaluasi (`metrics.csv`), kurva kalibrasi, serta hasil audit tumpang tindih pasien (_patient-level overlap_).
