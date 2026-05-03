# Telco Customer Churn Prediction

## Overview

Customer churn is a major challenge for telecom companies, as losing customers directly impacts revenue.
This project focuses on analyzing customer behavior and building machine learning models to predict whether a customer is likely to churn.

## Objective

The main objective of this project is to:

* Identify key factors that influence customer churn
* Build predictive models to classify customers as churn or non-churn
* Help businesses take proactive decisions to retain customers

## Dataset

* Dataset: Telco Customer Churn Dataset
* Contains customer demographics, account details, and service usage information

## Tools & Technologies Used

* Programming Language: Python
* Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
* Techniques:

  * Data Cleaning & Preprocessing
  * Exploratory Data Analysis (EDA)
  * Feature Engineering
  * Model Building & Evaluation

## Exploratory Data Analysis (EDA)

* Analyzed customer distribution based on gender, tenure, and contract type
* Observed that customers with **month-to-month contracts** have higher churn
* Customers with **longer tenure** are less likely to churn
* High churn observed in customers with **higher monthly charges**

## Model Building

The following models were implemented and compared:

* Logistic Regression
* Random Forest
* XG Boost

## Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

The best-performing model was selected based on overall performance and generalization ability.

## Key Insights

* Contract type is one of the strongest predictors of churn
* Customers with fiber optic internet show higher churn rates
* Lack of add-on services (Tech Support, Online Security) increases churn probability
* Senior citizens tend to churn more compared to younger customers

## Conclusion

This project demonstrates how data-driven insights and machine learning can help telecom companies:

* Predict customer churn
* Improve retention strategies
* Enhance customer satisfaction

## Future Improvements

* Deployment using Flask / Streamlit
* Real-time churn prediction system

