# Capstone-Project---Intelligent-Financial-Fraud-Detection
# Intelligent Financial Fraud Detection

## 1. Project Overview
This project uses Data Science and Machine Learning to identify potentially fraudulent credit card transactions and understand unusual transaction patterns.

## 2. Problem Statement
Financial organisations process thousands of transactions and face difficulties identifying fraudulent activities. This project aims to detect suspicious transactions and help reduce financial risks.

## 3. Objectives
- Analyse credit card transaction patterns.
- Identify fraudulent transactions.
- Build a Machine Learning model for fraud detection.
- Evaluate model performance.
- Support better fraud prevention decisions.

## 4. Dataset Description
- **Dataset:** Credit Card Fraud Detection
- **Source:** [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Records:** 284,807 transactions
- **Features:** 30 input features and 1 target column (`Class`).
- `Class = 0`: Genuine transaction
- `Class = 1`: Fraudulent transaction

**Note:** The dataset is not uploaded to this repository because it exceeds GitHub's individual file upload limit. Download it from Kaggle and place `creditcard.csv` inside the `dataset` folder.

## 5. Technologies Used
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## 6. Exploratory Data Analysis
Analyse transaction distributions, identify fraudulent transaction patterns, examine feature relationships and understand class imbalance.

## 7. Machine Learning Models
- Logistic Regression
- Random Forest Classifier

## 8. Model Evaluation
Evaluate the models using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC

## 9. Business Recommendations
Identify suspicious transactions, improve fraud monitoring and support financial organisations in reducing potential losses.

## 10. Limitations
The dataset is historical and highly imbalanced. Model predictions require further validation before being used in real-world financial systems.
