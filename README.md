# Credit Card Default Prediction

## Project Overview

This project focuses on predicting whether a credit card customer will default on their payment in the following month using machine learning classification techniques.

The objective is to analyze customer demographic information, credit limits, repayment history, and bill payment patterns to identify customers who may be at risk of default.

This project demonstrates an end-to-end machine learning workflow, from data exploration and preprocessing to model development and evaluation.

## Dataset

The project uses the **Default of Credit Card Clients** dataset.

- **Observations:** 30,000 customers
- **Features:** 23 predictor variables
- **Target variable:** Default payment next month
- **Problem type:** Binary classification

The target variable has the following distribution:

- Non-default customers: 77.88%
- Default customers: 22.12%

This indicates class imbalance, which is an important consideration when developing and evaluating classification models.

## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Examined dataset structure and variable distributions.
- Analyzed customer demographics and credit information.
- Investigated repayment status and payment patterns.
- Explored relationships between customer characteristics and default behaviour.

### 2. Data Preprocessing
- Prepared the dataset for machine learning.
- Examined data quality and feature distributions.
- Prepared predictor variables and the target variable for model development.

### 3. Model Development
Developed and evaluated machine learning classification models to predict credit card default.

### 4. Model Evaluation
Evaluated model performance using classification metrics, including:

- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Special attention was given to identifying default customers rather than relying solely on overall accuracy.

## Model Performance

One evaluated model configuration achieved the following results:

| Metric | Result |
|---|---:|
| F1-score | 0.5214 |
| ROC-AUC | 0.7583 |
| Classification threshold | 0.25 |

The classification threshold was adjusted to explore the trade-off between identifying default customers and generating false positives.

## Key Learning Outcomes

- Understanding imbalanced classification problems.
- Performing exploratory data analysis on financial data.
- Preparing data for machine learning models.
- Evaluating classification models using multiple performance metrics.
- Understanding the importance of classification thresholds in financial risk prediction.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Contents

- `credit_card_default_Logistic_regression.ipynb` - Jupyter Notebook containing the project analysis, visualizations, preprocessing, model development, and evaluation.

## Conclusion

This project explores how machine learning can support credit risk analysis by identifying customers who may be more likely to default on their credit card payments.

It also highlights the importance of evaluating classification models beyond accuracy, particularly when working with imbalanced financial datasets.
