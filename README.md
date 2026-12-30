## Healthcare Claims Fraud Detection

An end-to-end data analytics and machine learning project focused on identifying potentially fraudulent Medicare providers using real-world Centers for Medicare & Medicaid Services (CMS) claims data.

This project integrates data preprocessing, exploratory data analysis (EDA), SQL analytics, feature engineering, machine learning, model explainability, and Power BI visualization into a comprehensive healthcare fraud detection pipeline.

## Project Overview

Healthcare fraud represents a significant financial challenge for the US healthcare system, resulting in billions of dollars in annual losses.

This project develops a data-driven approach to detecting suspicious Medicare billing patterns using a dataset containing 558,000+ claims across 5,400+ healthcare providers.

The objective is to identify behavioral and financial patterns that distinguish potentially fraudulent providers from legitimate providers through statistical analysis and supervised machine learning.

The final XGBoost model achieved an AUC-ROC score of 0.958, demonstrating strong discriminatory performance in distinguishing fraudulent providers from legitimate ones.

## Key Findings

The exploratory analysis and machine learning results revealed several important patterns:

- Higher Billing Amounts: Fraudulent providers generate nearly twice the average billing amount per claim compared to
  legitimate providers ($1,400 vs. $750).
- Claim Duration: Fraudulent claims tend to have longer durations than legitimate claims.
- Key Fraud Indicators: Total billing amount emerged as the strongest predictor, followed by claims per patient and average hospital stay.
- Geographic Concentration: State 46, State 5, and State 49 demonstrated the highest reported fraud concentrations, exceeding 57%.

These findings highlight the importance of billing behavior, patient utilization patterns, and geographic distribution in identifying potential healthcare fraud.

## Technology Stack

Technology Purpose
Python Data preprocessing, analysis, and machine learning
Pandas & NumPy Data manipulation and numerical computation
Scikit-learn Model development and evaluation
XGBoost Gradient boosting classification
SHAP Model explainability and feature importance
SQL / SQLite Relational database design and analytical queries
Jupyter Notebook Reproducible analytical workflows
Power BI Interactive fraud analytics dashboard
Dataset

Source: Healthcare Provider Fraud Detection Analysis – Kaggle

The project uses publicly available Medicare claims data containing four primary data files:

Beneficiary information
Inpatient claims
Outpatient claims
Provider-level fraud labels

The data is aggregated at the healthcare provider level to support fraud classification and behavioral analysis.

Note: Raw dataset files are not included in this repository due to their size. They can be downloaded directly from the Kaggle source linked above.

Development Environment

The project was developed using the following environment:

Operating System: Ubuntu 24.04 running on WSL 2
Development Environment: Visual Studio Code on Windows
Python Environment: A dedicated Python virtual environment within WSL 2
Remote Connectivity: Windows VS Code connected to the Ubuntu environment through SSH

All data processing, SQL operations, and machine learning workflows were executed within the Ubuntu environment to maintain a consistent development setup.

Project Structure
text
Healthcare_Fraud_Detection/
│
├── notebooks/
│ ├── EDA_1.ipynb
│ │ └── Data loading, cleaning, and exploratory analysis
│ │
│ ├── SQL_2.ipynb
│ │ └── SQLite schema creation and analytical queries
│ │
│ └── ML_3.ipynb
│ └── Feature engineering, model training,
│ evaluation, SHAP analysis, and data exports
│
├── outputs/
│ ├── fraud_distribution.png
│ ├── fraud_insights.png
│ ├── roc_curve.png
│ ├── confusion_matrix.png
│ ├── shap_importance.png
│ ├── dashboard_providers.csv
│ ├── dashboard_claims.csv
│ ├── dashboard_states.csv
│ └── dashboard_shap.csv
│
├── .gitignore
└── README.md

Machine Learning Results

Two supervised machine learning models were developed and evaluated using provider-level aggregated features.

Model Performance
Model AUC-ROC
Random Forest 0.955
XGBoost 0.958

XGBoost was selected as the final classification model based on its superior AUC-ROC performance.

Model Explainability

SHAP (SHapley Additive exPlanations) was used to interpret model predictions and identify the features contributing most significantly to fraud classification.

The three most influential predictors were:

Total Billing Amount – Overall financial volume associated with a provider.
Claims per Patient – Average number of claims submitted per beneficiary.
Average Hospital Stay – Average inpatient stay duration associated with claims.

This explainability analysis provides additional insight into the billing characteristics associated with potentially fraudulent provider behavior.

SQL Analysis

A relational SQLite database was designed to support structured querying and analytical exploration of healthcare claims data.

Four analytical queries were developed to investigate:

Fraud rates across different claim types.
Top healthcare providers by total billing amount.
Average claim metrics segmented by fraud classification.
State-level fraud distribution and concentration.

The results of these SQL queries were subsequently used to support the development of the Power BI dashboard.

Power BI Dashboard

An interactive, four-page Power BI dashboard was developed to communicate the project's findings and provide an accessible view of healthcare fraud patterns.

The dashboard integrates processed datasets and analytical outputs generated through Python and SQL.

The visualization layer supports exploration of provider-level billing behavior, claims distribution, geographic fraud patterns, and machine learning feature importance.

How to Run the Project

1. Clone the Repository
   bash
   git clone <repository-url>
   cd Healthcare_Fraud_Detection

2. Download the Dataset

Download the dataset from Kaggle.

Create a data/ directory in the project root and place the four downloaded CSV files inside it.

3. Create a Python Virtual Environment
   bash
   python3 -m venv .venv
   source .venv/bin/activate

4. Install Dependencies
   bash
   pip install pandas numpy scikit-learn xgboost shap matplotlib seaborn jupyter

5. Launch Jupyter Notebook
   bash
   jupyter notebook

6. Execute the Notebooks in Sequence

Run the notebooks in the following order to reproduce the analytical workflow:

Order Notebook Description
1 EDA_1.ipynb Data loading, preprocessing, and exploratory analysis
2 SQL_2.ipynb SQLite database creation and analytical queries
3 ML_3.ipynb Feature engineering, model training, evaluation, and SHAP analysis

The notebooks generate the analytical outputs and CSV files used in the final reporting and Power BI dashboard.

Project Objectives

This project demonstrates the practical application of data analytics and machine learning in healthcare fraud detection, including:

Processing and analyzing large-scale healthcare claims datasets.
Designing relational databases and performing SQL-based analysis.
Engineering meaningful provider-level predictive features.
Developing and evaluating classification models using XGBoost and Random Forest.
Applying SHAP for interpretable machine learning.
Translating analytical findings into an interactive Power BI dashboard.
Disclaimer

This project is developed for educational and analytical purposes. Model predictions indicate potential fraud patterns and should not be interpreted as definitive evidence of fraudulent activity.

Actual healthcare fraud investigations require additional validation, domain expertise, and appropriate regulatory review.

Author: [Your Name]

Project Domain: Healthcare Analytics | Data Analytics | Machine Learning | Fraud Detection
