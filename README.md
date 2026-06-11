# Telco Customer Churn Prediction and Explainability Analysis

## Project Overview

This project analyzes telecom customer churn behavior and builds machine learning models to identify customers with higher churn risk. The goal is to connect data analysis with practical business retention strategies.

The project includes exploratory data analysis, feature engineering, model comparison, and model explainability using SHAP.

## Business Problem

Customer churn directly affects revenue and customer lifetime value. This project aims to answer three business questions:

1. Which customer groups are more likely to churn?
2. Which features are most associated with churn risk?
3. How can model results support customer retention decisions?

## Dataset

The dataset contains approximately 7,000 telecom customer records, including customer demographics, account information, service subscriptions, payment method, monthly charges, tenure, and churn status.

Dataset file:

```text
data/WA_Fn-UseC_-Telco-Customer-Churn.csv
```

## Methods

- Exploratory Data Analysis (EDA)
- Feature Engineering
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- ROC-AUC evaluation
- SHAP model explainability

## Key Findings

- New customers were more likely to churn than long-term customers.
- Month-to-Month contract customers had the highest churn risk among contract types.
- Fiber Optic users showed higher churn rates than DSL users.
- Electronic Check users were more likely to churn than customers using other payment methods.
- Customers without Online Security or Tech Support services showed higher churn rates.
- Customers with both Fiber Optic service and Month-to-Month contracts represented one of the highest-risk groups.

## Model Performance

XGBoost achieved the strongest model performance, with a cross-validated AUC of approximately **0.85**. Random Forest produced comparable results and helped validate similar churn drivers.

## Business Recommendations

- Strengthen onboarding and early engagement for new customers.
- Offer incentives for Month-to-Month customers to move into longer-term contracts.
- Promote Online Security and Tech Support through bundles or free trials.
- Monitor Fiber Optic users more closely and collect feedback on service quality.
- Provide personalized retention offers to customers with high monthly charges.

## Project Structure

```text
Telco-Customer-Churn-Prediction/
├── README.md
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── notebooks/
│   └── telco_churn_prediction.ipynb
├── report/
│   └── Telco_Customer_Churn_Project.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```text
notebooks/telco_churn_prediction.ipynb
```

4. Run the notebook from top to bottom.

## Tools Used

- Python
- Pandas
- NumPy
- scikit-learn
- XGBoost
- LightGBM
- SHAP
- Matplotlib
- Seaborn

## Full Project Report

A longer written report is available here:

```text
report/Telco_Customer_Churn_Project.md
```
