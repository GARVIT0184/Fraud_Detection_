# Fraud Detection System for Financial Transactions

This project builds an end-to-end machine learning system to proactively detect fraudulent financial transactions using classification models and business-driven feature engineering. The solution is designed to work on large-scale transactional data and focuses on minimizing missed fraud while reducing unnecessary customer friction.

## Author
**Garvit Sahu**  
Bachelor of Science in Data Science, IIT Madras

---

## Business Objective
The goal of this project is to develop a fraud detection model that can:
- Identify high-risk transactions in real time
- Minimize false negatives (missed fraud cases)
- Maintain a low false positive rate to avoid impacting genuine customers
- Provide actionable insights for fraud prevention and system design improvements

---

## Dataset
The dataset contains over **1.6 million financial transactions** with numerical and categorical features related to transaction behavior, account balances, and fraud labels.

### Note on Dataset Availability
Due to GitHub’s file size limitations, the dataset is not included in this repository.


---

## Features & Data Processing
- Removed non-predictive ID fields (`nameOrig`, `nameDest`)
- Engineered financial consistency features:
  - `balance_diff_orig = oldbalanceOrg - newbalanceOrig`
  - `balance_diff_dest = newbalanceDest - oldbalanceDest`
- Performed multicollinearity analysis using correlation on numerical features
- Applied stratified train-test split to preserve fraud class distribution
- One-hot encoded transaction type
- Scaled numerical features using standardization

---

## Models Used
### 1. Logistic Regression (Baseline Model)
- Provides interpretability
- Used to establish a performance benchmark

### 2. Random Forest (Performance Model)
- Captures non-linear transaction patterns
- Improved recall and ROC-AUC for fraud detection
- Used for feature importance analysis

---

## Evaluation Metrics
Due to strong class imbalance, accuracy was not used as a primary metric. Instead, the following were emphasized:
- **Precision**
- **Recall**
- **F1-score**
- **ROC-AUC**
- **Confusion Matrix**

This ensures the model prioritizes detecting fraudulent transactions while controlling customer disruption.

---

## Key Fraud Drivers
Top predictors identified by the model include:
- Transaction type (especially `TRANSFER` and `CASH_OUT`)
- Transaction amount
- Sudden decrease in sender account balance
- Sudden increase in destination account balance

These patterns align with real-world fraud behavior, where attackers attempt to drain accounts using high-value transfers to low-activity destination accounts.

---

## Prevention Strategy
Based on model insights, the following prevention measures are recommended:
- Real-time transaction risk scoring
- Step-up authentication for high-risk transactions
- Dynamic transaction limits based on customer risk profile
- Monitoring of destination accounts receiving repeated high-risk transfers

---

## Measuring Effectiveness
Post-deployment performance can be evaluated using:
- Reduction in total fraud loss
- False positive rate trends
- Customer complaint volume
- Model performance drift (monthly ROC-AUC and recall tracking)
- Periodic model retraining using recent data

---

## Repository Structure

---

## How to Run
1. Download the dataset from the link above
2. Open `Fraud_Detection.ipynb` in Google Colab or Jupyter Notebook
3. Update the dataset path if needed
4. Run all cells from top to bottom

---

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Google Colab / Jupyter Notebook
- Git & GitHub

---

## License
This project is for educational and evaluation purposes only.
