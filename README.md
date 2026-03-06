# HDFC Loan Prediction Model

This project builds a **machine learning model to predict loan approval status** using applicant demographic and financial information.  
The objective is to assist financial institutions in **automating loan approval decisions** based on historical data.

---

## Project Structure

HDFC_LOAN_PREDICTION_MODEL  
│  
├── train.csv                    # Training dataset used to build the model  
├── test.csv                     # Test dataset for predictions  
├── HDFC_Loan_Prediction.ipynb   # Jupyter notebook containing analysis and model training  
└── README.md                    # Project documentation  

---

## Dataset Features

The dataset contains information about loan applicants:

- **Gender** – Applicant gender  
- **Married** – Marital status  
- **Dependents** – Number of dependents  
- **Education** – Education level of applicant  
- **Self_Employed** – Self-employment status  
- **ApplicantIncome** – Income of applicant  
- **CoapplicantIncome** – Income of co-applicant  
- **LoanAmount** – Requested loan amount  
- **Loan_Amount_Term** – Loan repayment period  
- **Credit_History** – Credit history of applicant  
- **Property_Area** – Urban / Semiurban / Rural  

**Target Variable**

Loan_Status  
- **Y** → Loan Approved  
- **N** → Loan Rejected  

---

## Workflow

1. Data Loading  
2. Data Cleaning and Missing Value Handling  
3. Exploratory Data Analysis  
4. Feature Encoding and Preprocessing  
5. Model Training using classification algorithms  
6. Model Evaluation

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook

---

## Goal

Build a reliable **classification model** that predicts whether a loan application should be **approved or rejected**, helping banks make faster and data-driven lending decisions.
