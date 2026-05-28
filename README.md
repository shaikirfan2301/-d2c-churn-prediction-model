# D2C Churn Prediction Model

## Project Overview

This project builds a churn prediction system that identifies customers likely to churn within the next 60 days.

The project includes:
- Data preprocessing
- Leakage prevention
- Baseline and stronger models
- Threshold tuning
- Error analysis
- Model card documentation

---

# Dataset

Main dataset used:
- rfm_modeling_snapshot.csv

Target variable:
- churn_next_60d

---

# Models Used

## Baseline Model
- Logistic Regression

## Stronger Model
- Random Forest Classifier

Final selected model:
- Logistic Regression

---

# Final Metrics

| Metric | Value |
|---|---|
| Accuracy | 0.8155 |
| Precision | 0.7891 |
| Recall | 0.7891 |
| F1 Score | 0.7891 |
| ROC AUC | 0.8827 |

Threshold:
- 0.45

---

# Important Features

Top predictive features:
- recency_days
- monetary_180d
- return_rate_180d
- negative_ticket_rate_90d
- avg_discount_pct_180d

---

## How to Run

pip install -r requirements.txt

Run:
churn_model.ipynb

# Repository Structure

```bash
datasets/
churn_model.ipynb
model.pkl
metrics.json
error_analysis.md
model_card.md
README.md
requirements.txt