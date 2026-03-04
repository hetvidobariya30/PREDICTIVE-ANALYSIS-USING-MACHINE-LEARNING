# 🏥 PREDICTIVE ANALYSIS USING MACHINE LEARNING

# 🚀 Project Overview

This project focuses on performing predictive analysis using machine learning on a real-world healthcare dataset, hospital_patients_real_world.csv. The dataset contains 5,000 patient records with demographic information, diagnosis details, hospital identifiers, and admission/discharge dates.

The objective of this project was to analyze hospital patient data, extract meaningful insights, and build a predictive model capable of forecasting healthcare-related outcomes such as patient diagnosis trends or hospital stay duration. The complete workflow was implemented in Jupyter Notebook, demonstrating an end-to-end machine learning pipeline.

# 📂 Dataset Description

The dataset contains the following key features:

PatientID – Unique identifier for each patient

Age – Patient age (numeric, contains some missing values)

Gender – Gender of the patient (Male, Female, Other, Unknown)

Diagnosis – Medical condition (e.g., Pneumonia, Influenza, Type 2 Diabetes, Myocardial Infarction, Acute Bronchitis, etc.)

AdmissionDate – Date of hospital admission

DischargeDate – Date of discharge

HospitalID – Unique hospital identifier

The dataset includes missing values in demographic and diagnosis columns, making preprocessing an essential part of the project.

# 🎯 Objectives

Perform exploratory data analysis (EDA) on hospital patient records.

Handle missing values and clean real-world healthcare data.

Engineer useful features such as Length of Stay (derived from admission and discharge dates).

Identify patterns in patient demographics and diagnosis distribution.

Build and evaluate a machine learning model for predictive analysis.

# ⚙️ Project Workflow
1️⃣ Data Loading & Exploration

Imported dataset using Pandas.

Examined structure, data types, and missing values.

Analyzed summary statistics of age distribution.

Explored diagnosis frequency and hospital distribution.

2️⃣ Data Cleaning & Preprocessing

Handled missing values in Age, Gender, and Diagnosis.

Converted date columns into datetime format.

Engineered a new feature: Length of Stay (LOS) by calculating the difference between DischargeDate and AdmissionDate.

Encoded categorical variables for machine learning compatibility.

3️⃣ Exploratory Data Analysis (EDA)

Analyzed patient distribution across age groups.

Studied diagnosis trends across different demographics.

Evaluated average hospital stay duration.

Identified frequently occurring medical conditions.

4️⃣ Model Building

Depending on the prediction objective, machine learning models were applied for:

Classification (e.g., predicting diagnosis category), or

Regression (e.g., predicting length of hospital stay)

Algorithms such as Logistic Regression, Decision Tree, or Random Forest were trained using Scikit-learn.

5️⃣ Model Evaluation

Evaluated classification models using Accuracy, Precision, Recall, and F1-score.

Evaluated regression models using MAE, MSE, and R² score.

Compared performance to select the most reliable predictive model.

# 📊 Key Insights

Certain diagnoses appeared more frequently across specific age groups.

Missing demographic data required careful preprocessing to maintain data integrity.

Length of Stay varied significantly depending on diagnosis type.

Hospital-wise distribution showed variability in patient intake.

Feature engineering significantly improved model performance.

# 🧠 Learning Outcomes

Practical experience with real-world healthcare data.

Hands-on implementation of feature engineering techniques.

Strong understanding of supervised machine learning workflow.

Improved skills in handling missing and categorical data.

Model evaluation and performance comparison expertise.

# 📌 Conclusion

This project demonstrates how machine learning can be applied to healthcare datasets to generate predictive insights. By combining data preprocessing, feature engineering, and model training, the project provides a structured approach to solving real-world predictive problems in the healthcare domain.

It showcases practical skills in data analysis, machine learning, and Jupyter-based workflow development, making it highly relevant for Data Science and Healthcare Analytics roles.
