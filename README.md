# Customer-Churn-Analysis-Prediction 

## 📌 Overview
Customer churn refers to when customers stop doing business with a company.  
In this project, we use **data analysis** and **machine learning** to understand the factors affecting churn and to predict whether a customer is likely to leave.  

This project is built using **Python**, **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, and **Scikit-learn**.  
The dataset used is from a telecommunications company containing information about customers, their account information, and whether they have churned.

---

## 🎯 Objectives
1. **Data Understanding** – Explore the dataset and understand customer behavior.
2. **Exploratory Data Analysis (EDA)** – Identify patterns, trends, and correlations.
3. **Data Preprocessing** – Handle missing values, encode categorical variables, and scale numerical data.
4. **Model Building** – Train machine learning models to predict churn.
5. **Model Evaluation** – Evaluate model performance using metrics like accuracy, precision, recall, and F1-score.
6. **Insights & Recommendations** – Provide actionable insights to reduce churn.

---

## 🗂 Dataset Information
**Columns:**
- `customerID` – Unique ID for each customer  
- `gender` – Male / Female  
- `SeniorCitizen` – 1 if the customer is a senior citizen, 0 otherwise  
- `Partner` – Whether the customer has a partner (Yes/No)  
- `Dependents` – Whether the customer has dependents (Yes/No)  
- `tenure` – Number of months the customer has stayed  
- `PhoneService` – Yes/No  
- `MultipleLines` – Multiple lines service (Yes/No/No phone service)  
- `InternetService` – DSL/Fiber optic/No  
- `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` – Yes/No  
- `Contract` – Month-to-month/One year/Two year  
- `PaperlessBilling` – Yes/No  
- `PaymentMethod` – Electronic check / Mailed check / Bank transfer / Credit card  
- `MonthlyCharges` – Monthly fee  
- `TotalCharges` – Total amount billed  
- `Churn` – Target variable (Yes/No)

--- 

## 🔧 Technologies & Tools Used
- **Python** 🐍
- **Pandas** – Data manipulation
- **NumPy** – Numerical computations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning
- **Jupyter Notebook** – Interactive development

---

## 📊 Project Workflow
1. **Import Libraries**  
2. **Load Dataset**  
3. **Data Cleaning** – Handling missing/invalid values  
4. **EDA (Exploratory Data Analysis)** – Visualizing churn distribution, tenure vs churn, contract types, etc.  
5. **Feature Engineering** – Encoding categorical data, scaling features  
6. **Model Training** – Logistic Regression, Random Forest, XGBoost, etc.  
7. **Model Evaluation** – Accuracy, Precision, Recall, F1-score, ROC curve  
8. **Prediction** – Predict churn for new customers

--- 

## 📈 Model Performance
Example results (will vary based on tuning):
- Logistic Regression: **Accuracy – 80%**
- Random Forest: **Accuracy – 85%**
- XGBoost: **Accuracy – 86%**

Best performing model: **XGBoost** with highest F1-score and recall.

---

## 📢 Insights & Recommendations
Customers with month-to-month contracts and high monthly charges are more likely to churn.

Offering discounts or long-term contracts may reduce churn.

Improving tech support and online security services can help retain customers.



