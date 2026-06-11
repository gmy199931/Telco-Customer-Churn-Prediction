# Telco Customer Churn Analysis

## Executive Summary

This project analyzed customer churn behavior using the Telco Customer Churn dataset. The objective was to identify high-risk customers, understand the factors associated with churn, and develop business recommendations to improve customer retention.

The analysis began with exploratory data analysis to identify patterns in customer demographics, services, contracts, and payment methods. Several machine learning models were then developed, including Logistic Regression, Decision Tree, Random Forest, and XGBoost. Additional feature engineering and model explainability techniques such as SHAP were used to better understand customer behavior and model predictions.

The results showed that new customers, Fiber Optic users, Month-to-Month contract customers, Electronic Check users, and customers without Online Security or Tech Support services were more likely to churn. Customers with higher monthly charges also showed increased churn risk, while long-term customers demonstrated significantly stronger retention. In addition, customers who combined Fiber Optic service with Month-to-Month contracts represented one of the highest-risk customer groups identified during the analysis.

Among all models tested, XGBoost achieved the best performance with a cross-validated AUC of approximately 0.85, slightly outperforming Random Forest. Model interpretation results from both Random Forest and XGBoost consistently identified similar high-risk customer groups, increasing confidence in the findings.

Based on these results, several retention strategies were recommended, including enhanced onboarding programs for new customers, targeted promotions for Month-to-Month customers, expanded adoption of Online Security and Tech Support services, proactive engagement with Fiber Optic users, and personalized offers for customers with high monthly charges.

---

## Key Findings

New customers were more likely to churn than long-term customers.

Fiber Optic users showed higher churn rates than DSL users.

Customers who combined Fiber Optic service with Month-to-Month contracts represented one of the highest-risk customer groups.

Month-to-Month contract customers had the highest churn rates among all contract types.

Electronic Check users were more likely to leave compared with customers using other payment methods.

Customers without Online Security or Tech Support services showed significantly higher churn rates.

Customers with higher monthly charges tended to show higher churn rates.

Long-term customers showed much stronger retention and lower churn rates.

---

## Business Recommendations

Since new customers were identified as a high-risk group, the company should focus on onboarding and retention efforts during the first three months of service. Welcome campaigns, follow-up emails, and early promotional offers may help improve customer engagement and reduce early churn.

Fiber Optic users showed relatively high churn rates. The company should regularly collect customer feedback, monitor service quality, and address technical issues before they lead to customer dissatisfaction.

Customers without Online Security or Tech Support services were more likely to churn. The company could encourage adoption of these services through free trials, bundled packages, or targeted marketing campaigns.

Month-to-Month customers represented the highest-risk contract group. Offering discounts and incentives for one-year or two-year contracts may improve customer retention and increase customer lifetime value.

Customers with high monthly charges may be more price-sensitive. Personalized discounts, loyalty rewards, and package optimization could help reduce churn among these customers.

Special attention should also be given to customers who use Fiber Optic service while remaining on Month-to-Month contracts, as this group demonstrated one of the highest churn risks observed during the analysis.

---

## Limitations

The dataset contains approximately 7,000 customer records, which may not fully represent the complexity of a real telecommunications business.

The analysis is based on historical customer information and does not include customer feedback, service quality metrics, or call center interactions.

The dataset does not contain time-series information, making it difficult to analyze customer behavior changes over time.

Although XGBoost achieved a CV AUC of approximately 0.85, prediction errors still exist and the model should be used as a decision-support tool rather than a replacement for business judgment.

---

## Project Reflection

Several approaches were explored throughout this project, including exploratory data analysis, feature engineering, machine learning models, and model explainability techniques.

Feature engineering helped identify meaningful customer segments, particularly the Fiber_Monthly customer group, which consistently appeared as a high-risk segment across multiple analyses.

SHAP analysis proved useful for understanding model predictions and validating findings from earlier exploratory analysis. The explanations provided by SHAP were generally consistent with the patterns observed in the data.

Among all models tested, XGBoost achieved the strongest predictive performance, while Random Forest provided comparable results with simpler implementation.

Some engineered features improved interpretability but did not significantly improve model performance. After the model reached an AUC of approximately 0.85, additional improvements became increasingly difficult, suggesting that model performance may be approaching the practical limit of the available data.

---

## Final Conclusion

This project successfully identified several key factors associated with customer churn in the telecommunications industry. New customers, Fiber Optic users, Month-to-Month contract customers, Electronic Check users, and customers without Online Security or Tech Support services consistently showed higher churn risk across multiple analyses.

Machine learning models were used to predict customer churn, with XGBoost achieving the best overall performance and a cross-validated AUC of approximately 0.85. Model explainability techniques further confirmed the reliability of the identified risk factors.

The results suggest that targeted retention strategies focused on high-risk customer groups may help reduce customer churn and improve long-term customer value. Overall, the project demonstrated how data analysis and machine learning can support customer retention decision-making in a business environment.
