📊 Loan Eligibility Analysis (EDA Project)

📌 Project Overview

This project focuses on exploratory data analysis (EDA) of loan application data to understand the key factors that influence loan approval decisions. The analysis aims to uncover patterns, trends, and relationships within applicant financial and demographic data to support data-driven decision making in the lending domain.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🎯 Objectives

Understand the structure and quality of loan application data

Identify important factors affecting loan approval

Analyze income, loan amount, credit history, and demographic attributes

Detect missing values, outliers, and skewed distributions

Generate actionable insights for business and modeling purposes

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🗂️ Dataset Description

The dataset contains information about loan applicants, including:

Gender

Marital Status

Education

Self Employment Status

Number of Dependents

Applicant Income

Coapplicant Income

Loan Amount

Loan Amount Term

Credit History

Property Area

Loan Status (Target Variable)

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🔍 Analysis Performed
1️⃣ Data Understanding & Cleaning

Checked dataset shape, columns, and data types

Handled missing values using appropriate strategies (mode/median)

Corrected inconsistent and corrupted data entries

2️⃣ Categorical Data Analysis

Frequency analysis of categorical variables

Visualized distributions using bar charts and pie charts

Studied the impact of categorical features on loan approval

3️⃣ Numerical Data Analysis

Analyzed distributions using histograms and KDE plots

Used boxplots to detect outliers

Examined skewness in income and loan-related features

4️⃣ Outlier & Skewness Handling

Identified outliers using IQR and percentile-based methods

Applied transformations (log / power transformation where needed)

Compared distributions before and after transformation

5️⃣ Correlation Analysis

Analyzed relationships between numerical features

Visualized correlations using a heatmap

Interpreted positive, negative, and weak relationships

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📈 Key Insights

Credit History is the strongest indicator of loan approval

Higher applicant income is generally associated with higher loan amounts

Loan amount relative to income plays a critical role in approval decisions

Coapplicant income often compensates for lower applicant income

Demographic features provide supporting context but are not sole decision-makers

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🛠️ Tools & Technologies Used

Python

Pandas & NumPy – data manipulation

Matplotlib & Seaborn – data visualization

Statistical Analysis – correlation and distribution analysis

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🎯 Outcome

This EDA helped build a strong understanding of the loan dataset and highlighted the most influential features affecting loan eligibility. The insights from this analysis were later used to guide feature engineering and machine learning model development.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📌 Note

This repository focuses only on the data analysis and EDA part of the loan eligibility problem.
The machine learning model and deployment are handled in a separate project.
