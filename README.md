CREDIT-CARD-FRAUD-DETECTION

 Objective
Build a machine learning model to detect fraudulent transactions.

 Dataset
Credit Card Fraud Detection Dataset (Kaggle)

 Features
- Time
- Amount
- V1–V28 (anonymized PCA features)
- Class (0 = Normal, 1 = Fraud)

 Preprocessing Steps
- Checked missing values
- Handled class imbalance using SMOTE
- Train-test split

 Model Used
Random Forest Classifier

 Evaluation Metrics
- Confusion Matrix
- Precision
- Recall
- F1 Score
- ROC-AUC Score

 Conclusion
The model effectively detects fraudulent transactions.
Recall is prioritized because missing fraud cases is costly.
Accuracy alone is not reliable due to imbalanced dataset.
