# Credit Default Prediction

Benchmark predicting whether credit card clients default on their next monthly payment using the [UCI Default of Credit Card Clients](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset) dataset (`30,000` observations, `25` variables, target `default.payment.next.month`).

## Method
- Stratified 80/20 train-test split (`random_state=42`) with `ID` excluded from predictors.
- Evaluated with **5-fold Stratified Cross-Validation**, using positive-class **F1-score** as the primary metric alongside Accuracy, Precision, and Recall.
- Progressed from raw Logistic Regression baseline → preprocessed linear/tree models → GridSearchCV-tuned Random Forest → `HistGradientBoosting`.

## Repository Structure

```text
credit-default-prediction/
├── notebook/Credit-Default-Prediction.ipynb
├── data/UCI_Credit_Card.csv
├── report/UTS-Credit-Default-Prediction-Report.pdf
└── README.md
```

## Results

| Exp | Model | CV F1 | Test Accuracy | Test Precision | Test Recall | Test F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Logistic Regression (raw) | 0.3525 ± 0.0299 | 0.8037 | 0.6630 | 0.2283 | 0.3397 |
| 2 | Logistic Regression + preprocessing | 0.4688 ± 0.0045 | 0.8168 | 0.6615 | 0.3519 | 0.4594 |
| 3 | Decision Tree | 0.4031 ± 0.0125 | 0.7213 | 0.3776 | 0.4009 | 0.3889 |
| 3 | Random Forest | 0.4724 ± 0.0063 | 0.8143 | 0.6445 | 0.3580 | 0.4603 |
| 4 | Tuned Random Forest | 0.4748 | 0.8160 | 0.6481 | 0.3677 | 0.4692 |
| 5 | **HistGradientBoosting** | **0.4799 ± 0.0021** | **0.8192** | **0.6653** | **0.3670** | **0.4730** |

`HistGradientBoosting` achieved the highest CV F1 and Test F1 and was selected as the final model. See the full writeup in [`report/UTS-Credit-Default-Prediction-Report.pdf`](report/UTS-Credit-Default-Prediction-Report.pdf).
