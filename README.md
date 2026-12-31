# Lukewarm 🌡️

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white)

Project belajar machine learning untuk menebak jenis komentar berbahasa Indonesia. Tokenisasi dan Naive Bayes ditulis sendiri, lalu dibandingkan dengan scikit-learn. Untuk sarkasme dipakai TF-IDF + Logistic Regression, dengan IndoBERT sebagai pembanding.

| Label | Arti |
|---|---|
| **cold** | positif, adem |
| **hot** | negatif, panas |
| **lukewarm** | sarkas, kelihatannya memuji padahal menyindir |

Tujuannya belajar, bukan membuat model untuk dipakai produksi. Hasilnya masih sering meleset, terutama untuk sarkasme.

## Isi project

| File | Isi |
|---|---|
| `lukewarm.ipynb` | Model sentimen, model sarkasme, dan fungsi `classify` |
| `indobert.ipynb` | Fine-tuning IndoBERT untuk sarkasme (dijalankan di Colab) |

## Menjalankan

Project ini memakai [uv](https://docs.astral.sh/uv/).

```bash
uv sync
```

Kalau folder `data/` belum ada, unduh dulu data sentimennya:

```bash
mkdir -p data
B=https://raw.githubusercontent.com/IndoNLP/indonlu/master/dataset/smsa_doc-sentiment-prosa
curl -L $B/train_preprocess.tsv -o data/train.tsv
curl -L $B/valid_preprocess.tsv -o data/valid.tsv
curl -L $B/test_preprocess.tsv -o data/test.tsv
```

Lalu buka `lukewarm.ipynb` di VSCode, pilih kernel `.venv`, dan klik **Run All**. Data sarkasme diunduh otomatis dari Hugging Face.

Untuk IndoBERT, buka lewat Colab, pilih runtime **T4 GPU**, lalu **Run all**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adikhw/lukewarm/blob/main/indobert.ipynb)

## Cara kerja

```
komentar -> sarkas? -- ya ----> lukewarm
              |
             tidak -> sentimen positif? -- ya ----> cold
                                        -- tidak -> hot
```

Sarkasme dicek lebih dulu, karena komentar sarkas sering memakai kata pujian.

Model sentimen adalah Naive Bayes. Tiap label diberi skor:

```
skor = log(peluang label) + jumlah log(peluang tiap kata di label itu)
```

Label dengan skor terbesar menang. Peluang kata ditambah 1 supaya kata yang belum pernah muncul tidak membuat hasilnya nol.

## Data

| Data | Sumber | Jumlah |
|---|---|---|
| Sentimen | SmSA, dari [IndoNLU](https://github.com/IndoNLP/indonlu) | train 9.852, valid 1.129, test 412 (label neutral dibuang) |
| Sarkasme | [Reddit Indonesia Sarcastic](https://huggingface.co/datasets/w11wo/reddit_indonesia_sarcastic) | train 9.881, valid 1.411 (sekitar 25% sarkas di train) |

## Hasil

### Sentimen (akurasi)

| Model | Valid | Test |
|---|---|---|
| Naive Bayes buatan sendiri | 0.884 | 0.728 |
| scikit-learn `MultinomialNB` | 0.884 | - |

Skor di validation sama persis dengan scikit-learn, jadi implementasinya sesuai.

Skor test jauh lebih rendah. Salah satu kemungkinan sebabnya: test seimbang (208 positive, 204 negative), sedangkan train dan valid sekitar 65% positive.

### Sarkasme (F1 di validation)

| Model | F1 |
|---|---|
| TF-IDF + Logistic Regression | 0.54 |
| IndoBERT (lr 1e-5, ambang 0.35) | 0.642 |

Di data test, IndoBERT mendapat F1 0.606 dengan ambang yang sama. Ambang dipilih dari validation, jadi skor 0.642 agak optimis dan skor test lebih menggambarkan kemampuan aslinya.

`classify` masih memakai TF-IDF + Logistic Regression. IndoBERT baru dipakai sebagai pembanding.

### Contoh tebakan

| Komentar | Tebakan |
|---|---|
| Makanannya enak sekali | cold |
| Pelayanan restoran ini buruk banget | hot |
| Lu ganteng kalau lampunya mati | lukewarm |
| Kamu cantik banget | lukewarm (salah, ini pujian) |
| Pintar banget sampai salah terus | hot (salah, ini sindiran) |

## Kekurangan

- Sarkasme masih susah. Datanya dari Reddit, jadi gaya bahasanya bisa berbeda dari komentar lain.
- Naive Bayes menghitung kata satu per satu, jadi negasi seperti "tidak enak" bisa salah tebak.
- Label neutral belum dipakai.
