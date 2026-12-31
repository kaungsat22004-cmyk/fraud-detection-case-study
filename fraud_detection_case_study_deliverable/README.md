# Credit Card Fraud Detection — Portfolio Case Study (SAMPLE)

Portfolio / Sample demonstration from `credit_card_fraud_10k.csv` (10,000 rows, 1.51% fraud) using `RandomizedSearchCV` + `RandomForestClassifier`.

## Key Results (Stratified 80/20 Test Split, n = 2,000)
- Best CV F1-Score: 0.9081
- Test ROC-AUC: 1.0000
- Test F1-Score (Fraud): 0.9831
- Test Precision (Fraud): 1.0000
- Test Recall (Fraud): 0.9667 (29 / 30 fraud caught)
- Confusion Matrix: TN = 1970, FP = 0, FN = 1, TP = 29
