# Customer Churn Prediction – Classification

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-orange)
![Churn Analysis](https://img.shields.io/badge/Domain-Customer%20Churn-green)

## 1. Executive Summary

This Customer Churn Prediction project presents an end-to-end machine learning classification workflow to investigate customer churn potential using a synthetic dataset containing **1,215 records and 14 columns**.
The primary objective of building this model is to identify factors associated with customer churn and demonstrate how machine learning can be applied to understand customer behavior and predict churn likelihood.
The project follows the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** methodology, covering business understanding, data understanding, data preparation, modeling, evaluation, and deployment.

## 2. Introduction

### a. Project Background
Customer churn is a significant challenge for businesses that rely on customer retention and recurring revenue. Understanding the factors that influence customers to discontinue their services is essential for developing effective retention strategies.
This project applies an end-to-end machine learning approach to a synthetic customer dataset with purpose to showcase the factors that drive customer churn potential through classification algorithms
rather than focusing solely on predictive performance. This project also emphasizes identifying relationships between customer demographics, subscription characteristics, payment behavior, and customer support interactions.
The workflow incorporates statistical analysis, feature engineering, cross-validation, classification threshold optimization, model evaluation, and deployment to demonstrate a comprehensive machine learning lifecycle.

### b. Dataset Overview
The dataset used in this project is synthetically generated and contains 1,215 customer records with 14 columns representing customer demographics, service subscriptions, payment behavior, and customer support interactions.
The `churn` column serves as the target variable for binary classification.

**Dataset Summary**

| Attribute | Description |
|---|---|
| Dataset source | [churn_messy_dataset](https://github.com/andyemerik23/Machine-learning/edit/main/classification/churn_messy_dataset.csv) |
| Total Records | 1,215 |
| Total Columns | 14 |
| Learning Approach | Supervised Learning |
| Problem Type | Binary Classification |

**Data Dictionary**

| Data Category | Features |
|---|---|
| Customer Identification | `customer_id` |
| Demographics | `gender`, `age`, `senior_citizen` |
| Subscription | `tenure_months`, `contract_type`, `internet_service` |
| Additional Services | `online_security`, `tech_support` |
| Payment & Charges | `payment_method`, `monthly_charges`, `total_charges` |
| Customer Support | `support_calls_90d` |
| Target Variable | `churn` |

Key observations:

- `total_charges` contains 136 missing values, representing the highest number of missing observations.
- `age` contains 133 missing values.
- `monthly_charges` and `total_charges` are initially stored as object data types despite representing numerical values.
- Numerical attributes such as `senior_citizen` and `support_calls_90d` require type validation.
- Missing values and inconsistent data types must be addressed before model development.

## 3. Analysis Objectives

This project aims to achieve the following objectives:

1. **Understand Customer Behavior:** Explore customer demographics, subscription characteristics, payment behavior, and support interactions.
2. **Identify Churn Drivers:** Investigate which customer attributes and service-related factors are associated with churn.
3. **Develop Classification Models:** Apply supervised machine learning algorithms to predict customer churn.
4. **Evaluate Model Performance:** Compare classification models using appropriate evaluation metrics and determine an effective classification threshold.
5. **Interpret Feature Relationships:** Examine the strength and direction of feature relationships to understand relevant churn patterns.
6. **Generate Business Insights:** Translate analytical findings into insights that can support customer retention strategies and data-driven business decisions.
7. **Deploy the Model:** Serialize the finalized machine learning pipeline using Joblib for future inference.

## 4. Tools, Frameworks, and Process

### a. Tools and Technologies

| Category | Tools / Frameworks | Purpose |
|---|---|---|
| Programming Language | Python | Data processing and machine learning implementation. |
| Data Manipulation | Pandas, NumPy | Data inspection, cleaning, and transformation. |
| Statistical Analysis | SciPy, Scikit-learn | Statistical association analysis and feature evaluation. |
| Data Visualization | Matplotlib, Seaborn | Exploratory data analysis and visualization. |
| Machine Learning | Scikit-learn | Preprocessing, cross-validation, model training, and evaluation. |
| Model Deployment | Joblib | Model and pipeline serialization. |
| Development Environment | Jupyter Notebook / Google Colab | Interactive analysis and experimentation. |

### b. Methodology: CRISP-DM

The project adopts the CRISP-DM methodology, consisting of six interconnected phases.

| CRISP-DM Phase | Implementation |
|---|---|
| Business Understanding | Define the customer churn problem, analytical objectives, and potential business applications. |
| Data Understanding | Load the dataset, inspect data characteristics, assess data quality, and perform exploratory data analysis. |
| Data Preparation | Clean data types, handle missing values, transform numerical variables, encode categorical features, scale features, and perform feature engineering. |
| Modeling | Apply classification algorithms, perform stratified 5-fold cross-validation, and select suitable models. |
| Evaluation | Optimize classification thresholds, examine classification reports and confusion matrices, and interpret feature relationships. |
| Deployment | Serialize the finalized model and preprocessing pipeline using Joblib. |

### c. Machine Learning Workflow

The implementation follows a structured workflow:

1. **Data Loading:** Import the synthetic customer churn dataset and inspect its initial structure.
2. **Data Cleaning:** Validate and convert data types, identify inconsistencies, and prepare columns for analysis.
3. **Exploratory Data Analysis (EDA):** Examine feature distributions, target distribution, and correlation patterns.
4. **Data Preprocessing:** Apply preprocessing transformations within a stratified 5-fold cross-validation framework, including:
   - Missing-value imputation.
   - Log transformation for appropriate numerical features.
   - Numerical feature scaling.
   - Categorical feature encoding.
5. **Feature Engineering:** Investigate feature relationships using:
   - Spearman correlation for numerical and ordinal associations.
   - Cramér's V and Chi-square tests for categorical associations.
   - Eta coefficient for categorical-numerical associations.
   - Feature creation to derive additional predictive information.
6. **Model Selection and Training:** Compare classification algorithms, perform cross-validation, and select suitable model configurations.
7. **Threshold Optimization:** Determine an appropriate classification probability threshold based on model performance and classification requirements.
8. **Final Model Evaluation:** Evaluate the finalized model using a classification report and confusion matrix.
9. **Feature Interpretation:** Investigate feature relationships, association strength, and positive or negative directions where applicable to understand churn-related patterns.
10. **Deployment:** Serialize the finalized model and preprocessing pipeline using Joblib.

## 5. Project Structure

```text
classification/
│
├── classification.ipynb   # End-to-end machine learning workflow
├── customer_churn.csv     # Synthetic customer churn dataset
├── README.md              # Project documentation and methodology
└── insight.md             # Analytical findings and business insights
```

### File Description

| File | Description |
|---|---|
| [classification.ipynb](classification/Classification_churn.ipynb) | Contains the complete machine learning lifecycle, including data loading, cleaning, EDA, preprocessing, feature engineering, model selection, training, evaluation, and deployment. |
| [customer_churn.csv](https://github.com/andyemerik23/Machine-learning/blob/main/classification/churn_messy_dataset.csv) | Synthetic dataset containing 1,215 customer records and 14 attributes. |
| [README.md](https://github.com/andyemerik23/Machine-learning/edit/main/classification/readme.md) | Provides project background, dataset documentation, analytical objectives, tools, and methodology. |
| [insight.md](https://github.com/andyemerik23/Machine-learning/blob/main/classification/insight.md) | Documents key analytical findings, feature relationships, model interpretation, and business insights. |
---
## 6. Author
This repo is made by [Andy Emerik](https://github.com/andyemerik23)
