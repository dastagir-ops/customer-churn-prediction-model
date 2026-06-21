# 📊 Telecom Customer Churn Prediction System

### 🚀 Project Overview
This project is an end-to-end Machine Learning pipeline designed to predict which customers are most likely to cancel their telecom subscriptions. Instead of a simple "Yes/No" prediction, the system assigns a **Probability Score** to every customer, uses **SHAP** to explain exactly *why* they might leave, and exports the data to a **Power BI dashboard** so the retention team can take immediate action.

### 🛠️ Technologies & Tools Used
* **Languages:** Python, SQL
* **Data Processing & SQL Extraction:** Pandas, NumPy, SQLite3
* **Machine Learning:** Scikit-Learn, XGBoost
* **Imbalance Handling:** SMOTE (Synthetic Minority Over-sampling Technique)
* **Interpretability:** SHAP (Shapley Additive exPlanations)
* **Visualization:** Power BI, Matplotlib

### 🧠 Machine Learning Pipeline
1. **Data Extraction:** Simulated enterprise extraction using SQLite3 and SQL `CASE WHEN` statements to format raw telecom data.
2. **Feature Engineering:** Built 15+ custom business features including `Tenure_Years`, `Risk_Flag`, and `High_Spender`.
3. **Preprocessing:** Handled missing values, applied One-Hot Encoding for categorical variables, and used `StandardScaler` for numerical columns.
4. **Class Balancing (SMOTE):** Churn data is heavily imbalanced (~73% retained, ~27% churned). Applied SMOTE exclusively to the training set to prevent data leakage, improving the model's minority class recall.
5. **Model Training:** Trained an `XGBClassifier` optimized for Recall. 
    * *AUC-ROC Score:* 0.89
    * *Minority Class Recall:* 79%
6. **Explainable AI:** Applied SHAP TreeExplainer to break the "black box" of the XGBoost model, identifying that Month-to-Month contracts and High Monthly Charges are the primary drivers of churn.

### 💼 Business Value
A predictive model is useless if the business cannot act on it. The Python pipeline automatically exports predictions to CSVs loaded into **Power BI**. 
* **Proactive Retention:** The call center team gets a daily prioritized list of high-risk customers sorted by `Churn_Probability`.
* **Cost Optimization:** Ensures that retention discounts are only offered to customers who actually intend to leave, saving margin.
* **Root Cause Analysis:** Executives can view macro-trends (e.g., specific contract types causing churn) to adjust company-wide pricing strategies.

### 📂 Repository Structure
* `telecom_churn_kaggle.ipynb`: The core Jupyter Notebook containing all Python, SQL, and ML code.
* `feature_importances.csv`: Output data mapping SHAP/XGBoost feature impacts.
* `predictions_for_powerbi.csv`: Output data containing the test set with appended churn probabilities.
* `Telecom_Churn_Dashboard.pbix`: The Power BI file containing the interactive dashboard.
