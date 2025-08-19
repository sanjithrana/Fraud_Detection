# 🕵️‍♂️ Fraud Detection using Machine Learning  

## 📌 Project Overview  
This project focuses on building a **fraud detection system** for a financial company. The dataset contains over **6.3 million transactions** with details such as transaction type, amount, sender and receiver balances.  

The goal is to:  
- Detect **fraudulent transactions (isFraud = 1)**  
- Analyze patterns behind fraudulent activities  
- Provide **actionable recommendations** to reduce financial fraud  

---

## 📊 Dataset  
- **Rows:** 6,362,620  
- **Columns:** 11  
- **Target Variable:** `isFraud` (0 = Legitimate, 1 = Fraudulent)  
- **Key Features:**  
  - `step` → Hourly time steps  
  - `type` → Transaction type (TRANSFER, CASH_OUT, PAYMENT, etc.)  
  - `amount` → Transaction amount  
  - `oldbalanceOrg`, `newbalanceOrg` → Sender balances  
  - `oldbalanceDest`, `newbalanceDest` → Receiver balances  

---

## ⚙️ Approach  

### 1. Data Preprocessing  
- Removed ID columns (`nameOrig`, `nameDest`)  
- Encoded categorical column `type` using one-hot encoding  
- Created new engineered features:  
  - `balance_diff_orig = oldbalanceOrg - newbalanceOrig - amount`  
  - `balance_diff_dest = newbalanceDest - oldbalanceDest - amount`  
- Handled class imbalance with **SMOTE oversampling**  

### 2. Exploratory Data Analysis (EDA)  
- Fraud is **<0.2%** of total transactions (highly imbalanced).  
- Fraud occurs **only in TRANSFER and CASH_OUT** types.  
- Fraudulent transactions are **larger in amount**.  
- Many frauds originate from accounts with **zero sender balance**.  

### 3. Models Used  
- Logistic Regression (baseline)  
- Random Forest  
- XGBoost (best performer)  

### 4. Evaluation Metrics  
- **Precision, Recall, F1-score**  
- **ROC-AUC** (preferred due to imbalance)  
- Confusion Matrix  

---

## 📈 Results  

- **XGBoost** outperformed other models with:  
  - High **Recall** (detects most frauds)  
  - Strong **ROC-AUC (~0.98)**  
- Key predictors:  
  - Transaction type (TRANSFER, CASH_OUT)  
  - Transaction amount  
  - Balance inconsistencies (zero balances, abnormal differences)  

---

## 🔑 Business Insights & Recommendations  
- Focus fraud monitoring on **TRANSFER and CASH_OUT** transactions.  
- Flag large transactions from **accounts with zero sender balance**.  
- Implement **real-time alerts** and **2FA (Two-Factor Authentication)** for risky transactions.  
- Continuously **retrain the model** to adapt to evolving fraud tactics.  

---

## 🛠️ Tech Stack  
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)  
- **Machine Learning:** scikit-learn, imbalanced-learn, XGBoost  
- **Notebook:** Jupyter  

---

## 📂 Project Structure  
```
├── Fraud_Detection.ipynb   # Jupyter Notebook with full workflow
├── data/                   # Dataset (CSV)
├── README.md               # Project documentation
└── requirements.txt        # Python dependencies
```

---

## 🚀 How to Run  
1. Clone this repo  
   ```bash
   git clone <your_repo_link>
   cd fraud-detection
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Jupyter notebook  
   ```bash
   jupyter notebook Fraud_Detection.ipynb
   ```

---

## 📌 Future Work  
- Deploy as a **REST API** using Flask/FastAPI  
- Integrate with **real-time streaming (Kafka/Spark)**  
- Experiment with **deep learning models** (RNNs for sequential fraud patterns)  

---

✨ **Author:** chilupuri sanjith
📧 Contact: chilupurisanjith18@gmail.com  
