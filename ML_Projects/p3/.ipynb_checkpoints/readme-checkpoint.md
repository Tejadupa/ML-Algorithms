# 🌸 Iris Flower Species Classification

## 📌 Problem Statement

A botanical research center is studying different species of Iris flowers to automate the plant identification process.

Currently, botanists identify flower species manually by measuring sepal and petal dimensions, which makes the process:

- ⏳ Time-consuming
- ❌ Error-prone
- 📈 Difficult to scale

To solve this problem, the research center aims to develop a **Machine Learning-based Classification System** capable of automatically predicting the species of an Iris flower using its physical measurements.

As an **ML Engineer**, the objective is to build and compare multiple classification models to determine the most effective approach for species prediction.

---

## 🎯 Project Objectives

- Analyze the Iris dataset
- Perform data preprocessing and exploration
- Train multiple classification algorithms
- Compare model performance
- Identify the best-performing classifier
- Predict flower species based on sepal and petal measurements

---

## 📊 Dataset Overview

The Iris dataset is one of the most popular datasets in Machine Learning and contains measurements of different Iris flower species.

Each record represents a single flower sample.

### Features Description

| Feature | Description |
|----------|------------|
| **SepalLengthCm** | Length of the sepal (cm) |
| **SepalWidthCm** | Width of the sepal (cm) |
| **PetalLengthCm** | Length of the petal (cm) |
| **PetalWidthCm** | Width of the petal (cm) |

---

## 🎯 Target Variable

| Target | Classes |
|----------|----------|
| **Species** | Iris-setosa, Iris-versicolor, Iris-virginica |

---

## 🤖 Models Implemented

### 1️⃣ K-Nearest Neighbors (KNN)
A distance-based classification algorithm that predicts the class based on the nearest neighboring samples.

### 2️⃣ Logistic Regression
A statistical classification model that predicts probabilities for each class and assigns the most likely category.

### 3️⃣ Naive Bayes
A probabilistic classifier based on Bayes' Theorem with an assumption of feature independence.

---

## ⚙️ Machine Learning Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Feature Scaling
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Performance Comparison
9. Species Prediction

---

## 📈 Evaluation Metrics

The classification models are evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

## 🔍 Model Comparison

The performance of the following algorithms is compared:

| Model | Type |
|---------|---------|
| K-Nearest Neighbors (KNN) | Distance-Based |
| Logistic Regression | Linear Classifier |
| Naive Bayes | Probabilistic Classifier |

The model with the highest overall classification performance is selected as the final solution.

---

## 📌 Dataset Note

The Iris dataset is:

- Small and clean
- Well-balanced across all classes
- Contains **150 samples**
- Includes **50 samples per species**

Because of its simplicity, most classification algorithms achieve very high accuracy on this dataset. Therefore, results obtained on Iris should not be considered representative of real-world datasets, which are often:

- Imbalanced
- Noisy
- Incomplete
- More complex

To create a slightly more challenging scenario, only **50% of the dataset** is used for training while evaluation is performed on the remaining data.

---

## 🚀 Expected Outcome

Develop a reliable classification system capable of automatically identifying Iris flower species based on flower measurements and determine which algorithm performs best for this task.