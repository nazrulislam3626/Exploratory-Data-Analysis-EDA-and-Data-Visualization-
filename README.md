# Exploratory Data Analysis and Visualization: Bank Personal Loan Acceptance

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![seaborn](https://img.shields.io/badge/seaborn-4C72B0) ![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

An Exploratory Data Analysis (EDA) and Data Visualization project on 5,000 anonymized US bank customer records to identify key drivers behind personal loan acceptance for targeted marketing strategies.

## Description
This is Bank Customer Dataset for Personal Loan Prediction. This dataset contains demographic, financial, and behavioral data of 5,000 bank customers collected during a marketing campaign aimed at offering personal loans.

The primary objective was to predict whether a customer accepted the personal loan offer (personal_loan), making this a supervised binary classification problem.


## Key Features & Workflow

- **Dataset:** 5,000 rows, 14 demographic and financial features (Source: Mendeley Data, Abbas, 2025).

- **Data Preprocessing & Cleaning:** Loaded CSV/Excel sources, evaluated missing values, removed duplicates, and validated categorical distributions.

- **Statistical Analysis:** Analyzed central tendencies and feature distributions; verified zero severe outliers using IQR methods across categorical and binary features.

- **Exploratory Visualizations:** Built univariate, bivariate, and multivariate visualizations (histograms, KDE plots, boxplots, pair plots, and custom visual charts).

## Core Data Insights

- **Strongest Loan Predictor:** Income shows the highest positive correlation with Personal Loan acceptance (r=0.50), followed by average credit card spending (CCAvg, r=0.37) and holding a Certificate of Deposit (CD Account, r=0.32).

- **Spending Patterns:** Income strongly correlates with credit card spending (CCAvg, r=0.65), confirming higher earners spend significantly more on credit.

- **Cross-Selling Potential:** Customers with a CD Account demonstrate a moderate correlation (r=0.32) with holding a Securities Account.

- **Demographics:** Near-perfect collinearity exists between Age and Experience (r≈0.99).

## Repository Structure

| File | What it is |
|---|---|
| `Asignmen_2_ipynb.ipynb` | Full notebook: cleaning, statistics, visualizations and findings |

## How to Run

1. Download the *Bank Personal Loan* dataset (Mendeley Data, Abbas, 2025) as `bank_personal_loan_data.csv`.
2. Open the notebook in Google Colab with the *Open in Colab* badge at the top.
3. The notebook reads the CSV from Google Drive (`/content/drive/MyDrive/...`). Upload the file there, or change the `pd.read_csv(...)` path to wherever you saved it.

Locally: `pip install -r requirements.txt`, then `jupyter notebook`.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, Google Colab.
