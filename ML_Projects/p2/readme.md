# 👨‍💼 Employee Turnover Prediction using Machine Learning

## 📌 Problem Statement

**TalentCore Pvt. Ltd.**, a multinational organization, has been experiencing a high rate of employee resignations. This has led to:

- Increased recruitment costs
- Project delivery delays
- Loss of skilled talent
- Reduced workforce stability

To address this challenge, the HR department aims to build an **intelligent Machine Learning system** that can predict whether an employee is likely to leave the company based on various workplace and personal factors.

As an **AI/ML Engineer**, the objectives are:

1. Build a **Baseline Logistic Regression Model**
2. Improve performance using **Regularization Techniques (L1 & L2)**
3. Compare the models and recommend the best-performing solution

---

## 🎯 Project Objectives

- Analyze employee-related data
- Perform data preprocessing and feature engineering
- Build a baseline Logistic Regression model
- Apply L1 (Lasso) and L2 (Ridge) regularization
- Compare model performance
- Identify important factors influencing employee turnover
- Predict whether an employee is likely to leave the organization

---

## 📊 Dataset Overview

The dataset contains **900 employee records** and **15 features**, representing various employee performance, compensation, and workplace-related metrics.

Each row corresponds to a unique employee.

### Features Description

| Feature | Description |
|----------|------------|
| **Job_Satisfaction** | Employee's satisfaction level with their job |
| **Performance_Rating** | Employee performance score |
| **Years_At_Company** | Number of years worked in the company |
| **Work_Life_Balance** | Balance between work and personal life |
| **Distance_From_Home** | Distance between employee's home and workplace |
| **Monthly_Income** | Employee's monthly salary |
| **Education_Level** | Educational qualification level |
| **Age** | Employee age |
| **Num_Companies_Worked** | Number of previous companies worked for |
| **Employee_Role** | Encoded employee job role |
| **Annual_Bonus** | Annual bonus received |
| **Training_Hours** | Total training hours attended |
| **Department** | Encoded department information |
| **Annual_Bonus_Squared** | Engineered feature representing bonus² |
| **Annual_Bonus_Training_Hours_Interaction** | Interaction feature between annual bonus and training hours |

---

## 🎯 Target Variable

| Target | Description |
|---------|------------|
| **Employee_Turnover** | **1 = Employee Left**, **0 = Employee Stayed** |

---

## 🤖 Models Used

### 1️⃣ Baseline Model
- Logistic Regression

### 2️⃣ Regularized Models
- Logistic Regression with **L1 Regularization (Lasso)**
- Logistic Regression with **L2 Regularization (Ridge)**

---

## ⚙️ Machine Learning Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Feature Engineering
5. Feature Scaling
6. Train-Test Split
7. Model Training
8. Hyperparameter Tuning
9. Performance Evaluation
10. Model Comparison

---

## 📈 Evaluation Metrics

The models are evaluated using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report
- ROC-AUC Score

---

## 🔍 Business Impact

This predictive system can help HR teams:

- Identify employees at risk of leaving
- Improve employee retention strategies
- Reduce hiring and training costs
- Enhance workforce planning
- Improve organizational productivity

---

## 🚀 Expected Outcome

Develop a reliable employee attrition prediction system that enables **proactive HR decision-making** and helps TalentCore Pvt. Ltd. retain valuable employees.