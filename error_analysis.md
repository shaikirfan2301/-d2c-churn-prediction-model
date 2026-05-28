# Error Analysis Report

## Overview

This report analyzes model prediction errors for the churn prediction system.  
The model uses Logistic Regression with a decision threshold of 0.45.

---

# Confusion Matrix

| Actual / Predicted | Not Churn | Churn |
|---|---|---|
| Not Churn | 158 | 31 |
| Churn | 31 | 116 |

---

# False Positives

False positives are customers predicted as churn but who actually stayed.

Business Risk:
- Unnecessary retention discounts
- Increased campaign cost
- Reduced marketing efficiency

Examples:
- Customers with high browsing activity but no churn behavior
- Customers with temporary inactivity
- Customers with high abandoned carts but later returned

---

# False Negatives

False negatives are customers predicted as non-churn but who actually churned.

Business Risk:
- Loss of valuable customers
- Revenue loss
- Missed retention opportunities

Examples:
- Customers with recent activity but declining purchase frequency
- Customers with poor support experience
- Customers with high return rates and low engagement

---

# Key Error Insights

1. Recency days strongly influence churn predictions.
2. Customers with high return rates are more likely to churn.
3. Low engagement and low session activity increase churn probability.
4. Some customers show mixed signals, making prediction difficult.
5. Threshold tuning improved recall and balanced precision.

---

# Example Customer Cases

| Customer ID | Key Metrics | Why Prediction Was Difficult |
|---|---|---|
| CUST00001 | High recency but some email opens | Mixed engagement signals |
| CUST00002 | Low frequency but recent activity | Temporary inactivity possible |
| CUST00003 | High discount usage with low sessions | Unclear loyalty behavior |
| CUST00004 | High monetary value but long inactivity | Valuable but disengaged |
| CUST00005 | High sessions but high discounts | Active yet price-sensitive |
| CUST00006 | Moderate engagement with ticket history | Support experience unclear |
| CUST00007 | High product views but low purchases | Browsing without conversion |
| CUST00008 | Recent visits but low order frequency | Weak purchase consistency |
| CUST00009 | High abandoned carts | Possible hesitation before churn |
| CUST00010 | Low engagement but recent login | Uncertain customer intent |

---

# Conclusion

The Logistic Regression model performs well with balanced precision and recall.  
Threshold tuning improved churn detection while maintaining acceptable false positive rates.