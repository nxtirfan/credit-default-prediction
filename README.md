````markdown
# Credit Default Prediction

UTS Prediksi Modern & Machine Learning — Experiment Challenge untuk memprediksi apakah nasabah kartu kredit akan mengalami default pembayaran pada bulan berikutnya.

## Dataset

Dataset yang digunakan adalah [Default of Credit Card Clients](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset) dengan 30.000 observasi dan 25 variabel.

- **Target:** `default.payment.next.month`
  - `0` = tidak default
  - `1` = default
- Kolom `ID` tidak digunakan sebagai prediktor.
- File dataset disimpan sebagai `data/UCI_Credit_Card.csv`.

## Metode

Eksperimen dilakukan secara bertahap mulai dari baseline hingga model lanjutan:

1. Logistic Regression sebagai baseline.
2. Logistic Regression dengan preprocessing.
3. Perbandingan Logistic Regression, Decision Tree, dan Random Forest.
4. Hyperparameter tuning pada Random Forest menggunakan GridSearchCV.
5. HistGradientBoosting sebagai model lanjutan.

Data dibagi menggunakan stratified train-test split 80:20 dengan `random_state=42`. Evaluasi model menggunakan 5-fold Stratified Cross-Validation. F1-score untuk kelas positif digunakan sebagai metrik utama, dengan Accuracy, Precision, dan Recall sebagai metrik pendukung.

## Struktur Repository

```text
credit-default-prediction/
├── notebook/
│   └── Credit-Default-Prediction.ipynb
├── data/
│   └── UCI_Credit_Card.csv
├── report/
│   └── Credit-Default-Prediction-Report.pdf
└── README.md
````

## Hasil

| Experiment | Model                               |               CV F1 | Test Accuracy | Test Precision | Test Recall |    Test F1 |
| ---------- | ----------------------------------- | ------------------: | ------------: | -------------: | ----------: | ---------: |
| 1          | Logistic Regression (raw)           |     0.3525 ± 0.0299 |        0.8037 |         0.6630 |      0.2283 |     0.3397 |
| 2          | Logistic Regression + preprocessing |     0.4688 ± 0.0045 |        0.8168 |         0.6615 |      0.3519 |     0.4594 |
| 3          | Logistic Regression + preprocessing |     0.4688 ± 0.0045 |        0.8168 |         0.6615 |      0.3519 |     0.4594 |
| 3          | Decision Tree                       |     0.4031 ± 0.0125 |        0.7213 |         0.3776 |      0.4009 |     0.3889 |
| 3          | Random Forest                       |     0.4724 ± 0.0063 |        0.8143 |         0.6445 |      0.3580 |     0.4603 |
| 4          | Tuned Random Forest                 |              0.4748 |        0.8160 |         0.6481 |      0.3677 |     0.4692 |
| 5          | HistGradientBoosting                | **0.4799 ± 0.0021** |    **0.8192** |     **0.6653** |      0.3670 | **0.4730** |

HistGradientBoosting memperoleh CV F1 tertinggi dan dipilih sebagai model final. Hasil lengkap dan pembahasan setiap eksperimen tersedia pada [Final Analysis](report/Credit-Default-Prediction-Report.pdf).

```
