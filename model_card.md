# Model Card — Churn Prediction Model

# Model Overview

This model predicts whether a customer is likely to churn within the next 60 days.

The final selected model is Logistic Regression trained on customer behavioral, transactional, and engagement features.

---

# Intended Use

The model is designed to:
- Identify customers at risk of churn
- Support retention campaigns
- Improve customer engagement strategies
- Help marketing teams prioritize interventions

---

# Data Used

Dataset used:
- rfm_modeling_snapshot.csv

Features include:
- RFM metrics
- Customer engagement activity
- Support ticket history
- Campaign interactions
- Website behavior
- Loyalty information

Target variable:
- churn_next_60d

---

# Train / Validation Split

- Training Rows: 1728
- Validation Rows: 336

---

# Model Approach

Baseline Model:
- Logistic Regression

Stronger Model:
- Random Forest Classifier

Final Selected Model:
- Logistic Regression

Reason for selection:
- Better ROC AUC
- Better F1 Score
- More interpretable
- Balanced precision and recall

---

# Performance Metrics

| Metric | Value |
|---|---|
| Accuracy | 0.8155 |
| Precision | 0.7891 |
| Recall | 0.7891 |
| F1 Score | 0.7891 |
| ROC AUC | 0.8827 |

Decision Threshold:
- 0.45

---

# Important Features

Top features influencing predictions:
1. recency_days
2. monetary_180d
3. preferred_category_Fragrance
4. acquisition_channel_Organic
5. return_rate_180d
6. ticket_count_90d
7. negative_ticket_rate_90d
8. avg_discount_pct_180d
9. last_visit_days_ago
10. loyalty_tier_Platinum

---

# Limitations

- Model performance may decrease if customer behavior changes significantly.
- Some customers show mixed behavioral signals.
- Limited historical depth may affect long-term prediction quality.
- External factors affecting churn are not included.

---

# Ethical Risks

- Incorrect predictions may impact customer experience.
- False positives may cause unnecessary marketing actions.
- False negatives may lead to missed retention opportunities.
- Bias may exist in behavioral and engagement data.

---

# Monitoring Needs

The model should be monitored for:
- Data drift
- Performance degradation
- Changes in customer behavior
- Precision and recall balance

Recommended monitoring frequency:
- Monthly

---

# When The Model Should Not Be Used

The model should not be used:
- As the sole decision-making system
- For legal or financial decisions
- Without periodic retraining
- On customer populations very different from training data

---

# Conclusion

The Logistic Regression model provides strong and interpretable churn predictions suitable for business retention strategies.