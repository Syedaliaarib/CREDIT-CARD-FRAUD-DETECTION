💳 CREDIT CARD FRAUD DETECTION

 📌 Project Overview
This project focuses on building a **Machine Learning model** to detect fraudulent credit card transactions using transaction-based features.

Fraud detection is a critical financial security task where identifying fraudulent transactions accurately and efficiently is essential.

🎯 Objective
To develop a classification model that can accurately detect **fraudulent transactions** while handling severe class imbalance in the dataset.

📂 Dataset
**Credit Card Fraud Detection Dataset** (Kaggle)

The dataset contains anonymized transaction data.
🔎 Features

- `Time` – Time elapsed between transactions  
- `Amount` – Transaction amount  
- `V1 – V28` – Anonymized PCA-transformed features  
- `Class` – Target variable  
  - `0` → Normal Transaction  
  - `1` → Fraudulent Transaction  

🧹 Data Preprocessing

The following preprocessing steps were performed:

✔ Checked for missing values  
✔ Separated features and target variable  
✔ Handled severe class imbalance using **SMOTE (Synthetic Minority Over-sampling Technique)**  
✔ Performed Train-Test Split  

🤖 Model Used

🌲 Random Forest Classifier

Random Forest was chosen because:

- It handles imbalanced data effectively  
- It reduces overfitting  
- It performs well on complex feature interactions  

📊 Model Evaluation Metrics

The model was evaluated using:

- 🔢 Confusion Matrix  
- 🎯 Precision  
- 🔁 Recall  
- ⚖ F1 Score  
- 📈 ROC-AUC Score  

🚨 Why Recall Matters More Than Accuracy

In fraud detection:

- Missing a fraudulent transaction (False Negative) is **very costly**
- Accuracy can be misleading due to dataset imbalance

Therefore, **Recall is prioritized** to ensure maximum fraud detection.

📈 Results

The model achieved strong performance in detecting fraudulent transactions with high recall and ROC-AUC score.

🛠 Technologies Used

- Python
- Pandas
- Scikit-learn
- Imbalanced-learn (SMOTE)



 📌 Conclusion

The developed model effectively identifies fraudulent transactions.

By addressing class imbalance and focusing on Recall, the system becomes more practical for real-world fraud detection scenarios.


 🚀 Future Improvements

- Try Logistic Regression & XGBoost
- Hyperparameter tuning
- Feature importance visualization
- Deploy model using Flask or FastAPI


👨‍💻 Developed as part of Machine Learning & Cybersecurity Practice.
