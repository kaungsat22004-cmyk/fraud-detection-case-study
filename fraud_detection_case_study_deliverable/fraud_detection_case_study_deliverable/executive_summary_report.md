# Executive Summary Report — Credit Card Fraud Detection

- **Dataset:** `credit_card_fraud_10k.csv` (10,000 rows x 10 columns, 0 missing values, 1.51% fraud)
- **Model:** RandomForestClassifier + RandomizedSearchCV (n_iter=30, 5-fold StratifiedKFold, class_weight='balanced', scoring='f1')
- **Top 5 Features:** `device_trust_score` (0.274), `transaction_hour` (0.241), `foreign_transaction` (0.147), `velocity_last_24h` (0.128), `location_mismatch` (0.118)
- **Next Steps:** Threshold tuning, SMOTE inside CV folds, XGBoost/LightGBM comparison, cost-sensitive evaluation.
