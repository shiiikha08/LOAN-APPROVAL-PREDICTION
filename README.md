# 🏦 Loan Approval Prediction

A beginner-friendly Machine Learning project that predicts whether a loan application is likely to be **Approved or Rejected** based on applicant information.

This project was built as a **learning project** to understand the complete Machine Learning workflow — from data preprocessing and exploratory data analysis to model training, evaluation, and handling overfitting.

---

## 📌 Project Overview

Loan approval decisions can depend on several factors such as:

- Applicant income
- Coapplicant income
- Credit history
- Education
- Marital status
- Number of dependents
- Property area
- Loan amount
- Employment status

The objective of this project is to build a classification model that learns patterns from previous loan applications and predicts the loan status of a new applicant.

### 🎯 Problem Statement

Given information about a loan applicant, predict whether their loan application will be:

- **Y → Approved**
- **N → Rejected**

This is a **Binary Classification** problem.

---

## 📊 Dataset

The dataset contains **614 loan applications**.

### Features

| Feature | Description |
|---|---|
| `Gender` | Gender of the applicant |
| `Married` | Whether the applicant is married |
| `Dependents` | Number of dependents |
| `Education` | Graduate or Not Graduate |
| `Self_Employed` | Whether the applicant is self-employed |
| `ApplicantIncome` | Income of the applicant |
| `CoapplicantIncome` | Income of the coapplicant |
| `LoanAmount` | Requested loan amount |
| `Loan_Amount_Term` | Loan repayment term |
| `Credit_History` | Credit history of the applicant |
| `Property_Area` | Urban, Rural, or Semiurban |
| `Loan_Status` | Target variable — Approved or Rejected |

---

## 🛠️ Technologies & Libraries

- **Python**
- **Pandas** — Data manipulation
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Scikit-learn** — Machine Learning
- **Jupyter Notebook** — Development environment

---

## 🔄 Machine Learning Workflow

The project follows the typical Machine Learning workflow:

```text
Dataset
   ↓
Data Understanding
   ↓
Exploratory Data Analysis
   ↓
Missing Value Handling
   ↓
Feature & Target Separation
   ↓
Train-Test Split
   ↓
Categorical Feature Encoding
   ↓
ColumnTransformer
   ↓
Pipeline
   ↓
Decision Tree Classifier
   ↓
Model Evaluation
   ↓
Overfitting Analysis
   ↓
Hyperparameter Tuning
   ↓
Final Model
