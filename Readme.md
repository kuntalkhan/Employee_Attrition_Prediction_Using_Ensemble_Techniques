# Employee Attrition Prediction Using XGBoost

## Project Overview

This project aims to predict employee attrition using the XGBoost (Extreme Gradient Boosting) machine learning algorithm.

Employee attrition refers to employees leaving an organization. Predicting potential attrition can help organizations understand employee turnover patterns and take preventive retention measures.

This project uses historical employee data to classify whether an employee is likely to stay or leave the organization.

## Problem Statement

Employee turnover leads to recruitment costs, training expenses, productivity loss, and loss of experienced employees.

The objective is to develop a binary classification model that predicts employee attrition based on demographic, professional, financial, and satisfaction-related attributes.

**Target Variable:**
- 0 – Employee Stayed
- 1 – Employee Left

## Dataset Description

**Dataset:** IBM HR Analytics Employee Attrition Dataset

- Total Records: 1,470
- Original Features: 35
- Target Variable: Attrition
- Classification Type: Binary Classification

The dataset contains information related to:

- Employee demographics
- Job roles and departments
- Salary and compensation
- Job satisfaction
- Work experience and tenure
- Overtime and working conditions

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Project Workflow

1. Dataset Loading and Understanding
2. Exploratory Data Analysis (EDA)
3. Missing Value Inspection
4. Data Preprocessing
5. Removal of Unnecessary Features
6. Categorical Feature Encoding using One-Hot Encoding
7. Target Variable Encoding
8. Train-Test Splitting (80:20)
9. XGBoost Model Training
10. Model Evaluation
11. Feature Importance Analysis
12. Class Weight Adjustment
13. Classification Threshold Tuning
14. Final Model Evaluation

## Algorithm Used: XGBoost

XGBoost (Extreme Gradient Boosting) is an optimized gradient boosting algorithm that combines multiple decision trees to improve prediction performance.

### Key Features

- Sequential tree-based learning
- Gradient-based optimization
- Regularization to reduce overfitting
- Efficient model training
- Feature importance analysis

## Handling Class Imbalance

The dataset contains an imbalanced target distribution:

- Stayed: 1,233 (83.88%)
- Left: 237 (16.12%)

To improve the identification of employees who leave, class weighting was applied using the `scale_pos_weight` parameter.

Classification threshold tuning was also performed to find a better balance between Precision and Recall.

The selected validation threshold was 0.60.

## Model Performance

### Original XGBoost

| Metric | Score |
|---|---:|
| Accuracy | 85.71% |
| Precision | 64.71% |
| Recall | 23.40% |
| F1-Score | 34.38% |
| ROC-AUC | 78.58% |

### Optimized XGBoost

| Metric | Score |
|---|---:|
| Accuracy | 82.31% |
| Precision | 43.59% |
| Recall | 36.17% |
| F1-Score | 39.53% |
| ROC-AUC | 77.44% |

### Key Observation

The optimized XGBoost model improved Recall from 23.40% to 36.17% and F1-Score from 34.38% to 39.53%.

It identified 17 out of 47 actual attrition cases in the test dataset.

Although Accuracy decreased, the optimized model became better at identifying employees who actually left.

## Feature Importance Analysis

The top influential features identified by XGBoost include:

1. JobLevel
2. TotalWorkingYears
3. OverTime_Yes
4. JobRole_Sales Executive
5. YearsAtCompany
6. StockOptionLevel
7. MaritalStatus_Single
8. YearsWithCurrManager
9. Age
10. BusinessTravel_Travel_Frequently

These features contribute to the model's predictions and help understand patterns associated with employee attrition.

Feature importance indicates predictive contribution, not causation.

## Project Limitations

- The dataset contains an imbalanced target variable.
- The optimized model still misses some actual attrition cases.
- Model performance depends on the available historical data.
- Predictions do not establish the actual reasons behind employee resignation.

## Future Scope

- Apply SMOTE and other class balancing techniques.
- Perform hyperparameter tuning.
- Explore additional feature engineering techniques.
- Develop a web-based employee attrition prediction application.
- Evaluate the model on additional employee datasets.

## Conclusion

This project demonstrates the application of XGBoost for predicting employee attrition.

By applying class weighting and classification threshold tuning, the optimized model improved its ability to identify employees who leave the organization.

The project highlights how machine learning can support data-driven employee retention strategies.

---

**Developed using Python and XGBoost.**