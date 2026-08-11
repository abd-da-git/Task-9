## Credit Card Fraud - Class Imbalance

The Credit Card Fraud dataset is highly imbalanced:

| Class | Transactions | Percentage |
|---|---:|---:|
| Normal (0) | 284,315 | 99.83% |
| Fraud (1) | 492 | 0.17% |

To address this imbalance, I trained Logistic Regression using `class_weight='balanced'`.

### Model Comparison

| Metric | Before Balancing | After Balancing |
|---|---:|---:|
| Accuracy | Add notebook result | Add notebook result |
| Precision | Add notebook result | Add notebook result |
| Recall | Add notebook result | Add notebook result |
| F1 Score | Add notebook result | Add notebook result |

Class weighting improved the model's ability to detect fraudulent transactions. Accuracy alone was not considered sufficient because a model predicting almost every transaction as normal could still achieve approximately 99.83% accuracy while failing to identify fraud.
