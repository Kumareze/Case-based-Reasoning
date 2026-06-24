# Case-Based Reasoning (CBR) untuk Putusan Narkotika

## Deskripsi Proyek

Proyek ini mengimplementasikan metode Case-Based Reasoning (CBR) pada domain hukum, khususnya putusan tindak pidana narkotika yang diperoleh dari Direktori Putusan Mahkamah Agung Republik Indonesia.

Sistem dibangun mengikuti siklus CBR:

1. Case Base Creation (ekstraksi dan pembersihan teks PDF)
2. Case Representation (ekstraksi metadata dan fitur terstruktur)
3. Case Retrieval (TF-IDF + Cosine Similarity, SVM, Naive Bayes)
4. Case Reuse (top-5 dengan majority vote dan weighted similarity)
5. Evaluation (perbandingan model, error analysis)

---

## Struktur Folder

```text
Tugas_CBR_Hukum/
│
├── data/
│   ├── raw/              # Hasil ekstraksi teks bersih (*.txt)
│   ├── pdf/              # Dokumen putusan asli (*.pdf)
│   ├── processed/        # Data terstruktur (cases.csv)
│   ├── eval/             # Query uji, metrik evaluasi
│   │   ├── queries.json
│   │   ├── retrieval_metrics.csv
│   │   └── prediction_metrics.csv
│   └── results/          # Hasil prediksi
│       ├── predictions.csv
│       └── sample_retrieval.csv
│
├── notebooks/
│   ├── 01_case_base.ipynb
│   ├── 02_case_representation.ipynb
│   └── 03_case_retrieval_reuse_evaluation.ipynb
│
└── README.md
```

---

## Dataset

- 35 putusan perkara pidana khusus narkotika dan psikotropika
- Sumber: Direktori Putusan Mahkamah Agung Republik Indonesia
- Setelah deduplikasi: 32 kasus unik

Data yang diekstraksi per kasus:

- Nomor perkara, tanggal putusan, jenis perkara
- Nama terdakwa, pasal yang diterapkan
- Ringkasan fakta, amar putusan, lama hukuman
- Jumlah kata dan jumlah karakter (feature engineering)

---

## Teknologi yang Digunakan

- Python 3.10+
- PyMuPDF (fitz) — ekstraksi teks PDF
- Pandas, NumPy — manipulasi data
- Scikit-Learn — TF-IDF, SVM, Naive Bayes, metrik evaluasi
- Matplotlib — visualisasi
- Jupyter Notebook — lingkungan pengembangan

---

## Instalasi

### 1. Clone Repository

```bash
git clone <url-repository>
cd Tugas_CBR_Hukum
```

### 2. Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib jupyter PyMuPDF
```

---

## Cara Menjalankan

### Tahap 1 — Case Base Creation

Buka `notebooks/01_case_base.ipynb` dan jalankan seluruh cell.

Output: `data/raw/*.txt` (teks bersih dari PDF putusan)

### Tahap 2 — Case Representation

Buka `notebooks/02_case_representation.ipynb` dan jalankan seluruh cell.

Output: `data/processed/cases.csv`

### Tahap 3 — Retrieval, Reuse, Evaluation

Buka `notebooks/03_case_retrieval_reuse_evaluation.ipynb` dan jalankan seluruh cell.

Output:
- `data/eval/queries.json`
- `data/eval/retrieval_metrics.csv`
- `data/eval/prediction_metrics.csv`
- `data/results/predictions.csv`
- `data/results/sample_retrieval.csv`

---

## Metode Retrieval

Tiga pendekatan dibandingkan:

1. TF-IDF + Cosine Similarity (baseline)
2. TF-IDF + SVM (Linear Kernel)
3. TF-IDF + Naive Bayes (Multinomial)

## Metode Reuse

Dari 5 kasus termirip, solusi dipilih menggunakan weighted similarity (bobot berdasarkan skor kesamaan kosinus). Amar putusan dari kasus terpilih digunakan sebagai prediksi solusi.

## Evaluasi

Evaluasi menggunakan Accuracy, Precision, Recall, dan F1 Score (weighted average).

Dilengkapi dengan:
- Tabel perbandingan metrik antar model
- Visualisasi bar chart
- Error analysis dan rekomendasi perbaikan
- Confusion matrix (SVM)

---
