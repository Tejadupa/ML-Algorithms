# 🏠 House Price Prediction using Machine Learning

## 📌 Problem Statement

**HomeVista Properties**, a real estate company operating across multiple cities, handles thousands of residential property sales every year.

The company aims to automate its house pricing process by leveraging **Machine Learning** to predict the market price of houses based on:

- Physical Features
- Location Information
- Property Condition

As a **Machine Learning Engineer**, the objective is to build a **Linear Regression Model** capable of accurately predicting house prices using historical housing data.

---

## 🎯 Project Objectives

- Analyze the housing dataset
- Perform data preprocessing and feature engineering
- Handle missing values and categorical features
- Train a Linear Regression model
- Evaluate model performance using regression metrics
- Predict house prices for unseen properties

---

## 📊 Dataset Description

Each row in the dataset represents a residential house along with its physical, location, and construction-related details.

### Features Used

| Feature | Description |
|----------|------------|
| **Id** | Unique identification number for each house |
| **MSSubClass** | Type of dwelling involved in the sale (20 = 1-Story, 60 = 2-Story, etc.) |
| **MSZoning** | General zoning classification of the property |
| **LotArea** | Lot size in square feet |
| **LotConfig** | Lot configuration (Inside, Corner, Cul-de-sac, etc.) |
| **BldgType** | Type of dwelling (1Fam, 2Fam, Duplex, Townhouse, etc.) |
| **OverallCond** | Overall condition rating of the house (1–10) |
| **YearBuilt** | Original construction year |
| **YearRemodAdd** | Year in which remodeling or additions were made |
| **Exterior1st** | Exterior covering material of the house |
| **BsmtFinSF2** | Type-2 finished basement area (sq.ft) |
| **TotalBsmtSF** | Total basement area (sq.ft) |

---

## 🎯 Target Variable

| Feature | Description |
|----------|------------|
| **SalePrice** | Final selling price of the house |

---

## 🛠️ Machine Learning Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Model Training (Linear Regression)
7. Model Evaluation
8. House Price Prediction

---

## 📈 Evaluation Metrics

The model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score (Coefficient of Determination)

---

## 🚀 Expected Outcome

Develop an intelligent system capable of estimating house prices automatically, helping HomeVista Properties make faster and more accurate pricing decisions.