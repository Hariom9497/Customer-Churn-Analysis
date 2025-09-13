# 📊 Telecom Customer Churn Analysis

## 📌 Project Overview
This project performs an **exploratory data analysis (EDA)** and modeling on the **Telco Customer Churn dataset**.  
The main objective is to analyze customer behavior, identify key factors influencing churn, and provide actionable insights to help reduce customer attrition in the telecom industry.

---

## 📂 Dataset
- **Name:** Telco Customer Churn  
- **Source:** [Kaggle - Telco Customer Churn](https://www.kaggle.com/blastchar/telco-customer-churn)  
- **Shape:** 7,043 rows × 21 columns  
- **Target Variable:** `Churn` (Yes/No)  

The dataset includes customer demographics, account information, and service usage details.

---

## 🛠️ Tools & Libraries Used
- Python 🐍  
- Jupyter Notebook 📒  
- Pandas & NumPy → Data manipulation & preprocessing  
- Matplotlib & Seaborn → Data visualization  
- Scikit-learn → Machine learning (model building & evaluation)  

---

## 🔍 Key Steps in Analysis
1. **Data Cleaning & Preprocessing**
   - Handling missing values  
   - Encoding categorical variables  
   - Feature scaling  

2. **Exploratory Data Analysis (EDA)**
   - Customer demographics (gender, senior citizen, partner, dependents)  
   - Service-related features (internet service, contract type, payment method)  
   - Account information (tenure, monthly charges, total charges)  
   - Churn distribution and correlations  

3. **Data Visualization**
   - Bar plots, histograms, and boxplots for categorical and numerical variables  
   - Correlation heatmaps  
   - Distribution analysis of churn vs. non-churn customers  

4. **Modeling & Evaluation**
   - Splitting dataset into training & test sets  
   - Applying classification models (e.g., Logistic Regression, Decision Tree, Random Forest, etc.)  
   - Evaluating performance using accuracy, precision, recall, F1-score, ROC curve  

---

## 📈 Insights & Findings
- Customers with **month-to-month contracts**, **higher monthly charges**, and **electronic check payment method** are more likely to churn.  
- Longer-tenure customers show a significantly lower churn rate.  
- Senior citizens and customers without partners/dependents tend to churn more.  
- Contract type plays a crucial role: **long-term contracts** reduce churn likelihood.  

---

## 🚀 How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/telecom-churn-analysis.git
   cd telecom-churn-analysis

Author

👤 Hariom Tripathi

📧 Email: hariomtripathi383@gmail.com
Linkedin : https://www.linkedin.com/in/hariom-tripathi-0a287929b
