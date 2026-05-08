# Telecom Customer Churn Prediction

## Project Overview

Customer churn is one of the biggest challenges in the telecom industry. This project uses Machine Learning techniques to predict whether a telecom customer is likely to discontinue services based on customer demographics, billing information, subscribed services, and behavioral patterns.

The main objective of this project is to help telecom companies proactively identify high-risk customers and improve customer retention strategies.

---

# Business Problem

Telecom companies lose substantial revenue when customers switch to competitors. Acquiring new customers is significantly more expensive than retaining existing customers.

This project aims to:

* Predict customer churn
* Identify key churn-driving factors
* Improve retention strategies
* Support data-driven business decisions

---

# Dataset Information

Dataset: **Telco Customer Churn Dataset**

The dataset contains information about:

* Customer demographics
* Internet and phone services
* Billing information
* Contract types
* Customer tenure
* Payment methods
* Churn status

### Important Features

| Feature         | Description              |
| --------------- | ------------------------ |
| gender          | Customer gender          |
| SeniorCitizen   | Senior citizen status    |
| Partner         | Partner status           |
| Dependents      | Dependents status        |
| tenure          | Customer tenure          |
| InternetService | Type of internet service |
| Contract        | Contract type            |
| MonthlyCharges  | Monthly bill amount      |
| TotalCharges    | Total amount charged     |
| Churn           | Target variable          |

---

# Technologies Used

## Programming Language

* Python
* Machine Learning

## Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Scikit-learn

---

# Project Workflow

## 1. Data Preprocessing

The following preprocessing steps were performed:

* Removed unnecessary columns (`customerID`)
* Cleaned string columns
* Converted `TotalCharges` to numeric
* Handled missing values
* Encoded categorical variables
* Applied One-Hot Encoding
* Converted boolean columns to integer format
* Performed train-test split

---

## 2. Exploratory Data Analysis (EDA)

EDA was performed to understand customer behavior and identify churn patterns.

### Key Findings

* Approximately **26.6%** customers churned
* Customers with **month-to-month contracts** had higher churn rates
* Customers using **Fiber Optic internet** churned more frequently
* Customers with **higher monthly charges** were more likely to churn
* Customers without **tech support** or **online security** showed high churn
* **New customers** were more likely to leave
* Customers using **paperless billing** had higher churn rates

---

# Machine Learning Models Used

The following models were trained and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Gaussian Naive Bayes
4. Decision Tree Classifier
5. Random Forest Classifier
6. AdaBoost Classifier
7. Gradient Boosting Classifier
8. Voting Classifier

---

# Model Evaluation Metrics

Models were evaluated using:

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Cross Validation Score

---

# Best Performing Model

## Voting Classifier

The final selected model was a soft Voting Classifier combining:

* Gradient Boosting
* Logistic Regression
* AdaBoost

### Final Accuracy

```python
84.68%
```

---

# Confusion Matrix Insights

| Metric          | Value |
| --------------- | ----- |
| True Negatives  | 1400  |
| False Positives | 149   |
| False Negatives | 280   |
| True Positives  | 281   |

### Interpretation

* The model performs strongly for identifying loyal customers
* A significant number of churn customers are correctly predicted
* Some churn customers are still missed, indicating opportunities for future optimization

---

# Business Impact

This project can help telecom companies:

* Reduce customer attrition
* Improve customer retention
* Increase revenue stability
* Identify high-risk customers proactively
* Optimize marketing campaigns
* Improve customer engagement strategies

---

# Stakeholder Insights

### High-Risk Customer Segments

* Month-to-month contract customers
* Fiber optic users
* Customers with high monthly charges
* Customers without tech support
* New customers
* Customers using electronic checks

### Business Recommendations

* Encourage long-term contracts
* Improve technical support services
* Optimize pricing strategies
* Improve onboarding for new customers
* Create targeted retention campaigns

---

# Future Enhancements

Potential future improvements include:

* Hyperparameter tuning
* Feature engineering
* SMOTE for class imbalance
* Real-time churn prediction
* Flask/FastAPI deployment
* Power BI/Tableau dashboards
* Cloud deployment

---

# Project Structure

```bash
├── data.csv
├── Customer churn prediction.ipynb
├── README.md
├── churn_stakeholder_summary.pdf
├── Telecom_Customer_Churn_Project_Explanation.pdf
```

---

# Conclusion

This project demonstrates the practical application of machine learning in predicting telecom customer churn. The final Voting Classifier achieved strong predictive performance and provides valuable business insights that can help telecom companies improve customer retention and reduce revenue loss.

---

# Author
Gouripriya

## AI & Data Science Project

Developed using:

* Machine Learning
* Data Analytics
* Predictive Modeling
* Customer Behavior Analysis

---
