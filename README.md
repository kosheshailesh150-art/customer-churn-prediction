# Customer Churn Prediction & Retention Analysis

## Project Overview

An end-to-end machine learning project that predicts customer churn in the telecom industry, analyzes customer behavior, and provides data-driven customer retention recommendations.

## Dataset

- IBM Telco Customer Churn Dataset
- 7,043 customer records
- Customer demographics, subscription details, billing information and churn status

## Tech Stack

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

- Data cleaning and exploratory data analysis
- Feature encoding and scaling
- Machine learning pipeline development
- Model training and comparison
- Stratified K-Fold cross-validation
- Hyperparameter tuning using GridSearchCV
- Class imbalance handling
- Model evaluation and feature importance
- Customer churn prediction

## Models Implemented

- Logistic Regression
- Random Forest
- Support Vector Machine
- K-Nearest Neighbors
- Naive Bayes

## Final Model Performance

Logistic Regression with balanced class weights was selected to prioritize the identification of churning customers.

| Metric | Score |
|---|---:|
| Accuracy | 72.57% |
| Recall | 79.68% |
| F1-Score | 60.69% |
| ROC-AUC | 83.51% |

Hyperparameter tuning improved the mean cross-validation F1-score from 59.53% to 63.22%.

## Business Applications

- Identify customers at risk of leaving.
- Prioritize targeted customer retention campaigns.
- Understand factors associated with customer churn.
- Support data-driven customer retention decisions.

## How to Run

1. Clone the repository.
2. Install the required dependencies:

   `pip install -r requirements.txt`

3. Open `customer_churn_prediction.ipynb`.
4. Run all notebook cells.

## Limitations

The test set was also used during initial model comparison. The tuned model prioritizes recall at the expense of accuracy and precision.

## Author

Shailesh Koshe