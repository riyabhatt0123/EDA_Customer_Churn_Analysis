# 📊 Customer Churn Prediction

## 🔍 Project Overview

This project predicts customer churn (whether a customer will leave or stay) using machine learning.
The goal is to help businesses take proactive action and reduce customer loss.
We applied Logistic Regression, Random Forest, and XGBoost to compare model performance.

## 📂 Dataset

- The dataset contains customer demographic information, subscription details, and usage patterns.
- Target variable: Churn (Yes = customer left, No = customer stayed).
- Example features: gender, tenure, Contract, MonthlyCharges, TotalCharges.

## ⚙️ Steps Followed

1. Data Processing
- Converted categorical features into numeric using Label Encoding.

- Mapped Churn column (Yes → 1, No → 0).

- Dropped irrelevant column customerID.

- Scaled numeric columns with StandardScaler.

2. Data Splitting

- Train/test split (80/20) with stratification to maintain churn ratio.

3. Handling Imbalance

- Applied SMOTE (Synthetic Minority Over-sampling Technique) to balance churn vs non-churn samples.

4. Models Used

- Logistic Regression

- Random Forest Classifier

- XGBoost Classifier

5. Evaluation Metrics

We evaluated models using:

- Accuracy (overall correctness)

- Precision (how many predicted churners are actually churners)

- Recall (how many actual churners we caught)

- F1-score (balance between precision & recall)

- ROC AUC (ability to separate churners from non-churners)

## 📈 Results

| Model               | Accuracy  | Precision | Recall    | F1-score | ROC AUC   |
| ------------------- | --------- | --------- | --------- | -------- | --------- |
| Logistic Regression | 0.742     | 0.510     | **0.789** | 0.619    | **0.839** |
| Random Forest       | 0.773     | 0.569     | 0.596     | 0.582    | 0.823     |
| XGBoost             | **0.778** | **0.580** | 0.594     | 0.587    | 0.815     |

Insights:

- Logistic Regression: Best recall (catches more churners).

- XGBoost: Best accuracy and balanced precision/recall.

- Random Forest: Balanced model, but slightly weaker than XGBoost

## 📌 Key Learnings

- Importance of handling imbalanced datasets (SMOTE).

- Trade-off between precision and recall in churn prediction.

- Ensemble models like XGBoost often perform best in structured data problems.

## 📬 Future Work

- Hyperparameter tuning for XGBoost & Random Forest.

- Feature engineering (e.g., tenure groups, average spend per month).

- Deployment as a Flask API or Streamlit web app.

