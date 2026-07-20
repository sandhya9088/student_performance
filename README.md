# 🎓 Student Performance Prediction using Machine Learning

A Machine Learning project that predicts whether a student is likely to **Pass** or **Fail** based on academic, social, and lifestyle factors. The project helps identify students who may need additional support before their final examinations.

---

## 📌 Project Overview

Student performance depends on several factors beyond exam scores, such as study habits, attendance, family support, and previous academic history. This project uses Machine Learning to analyze these factors and predict whether a student will pass or fail.

---

## 🎯 Objectives

- Predict student performance using Machine Learning.
- Identify students at risk of failing.
- Analyze important factors affecting academic performance.
- Build an end-to-end ML pipeline from data preprocessing to prediction.

---

## 📂 Dataset

**Source:** UCI Machine Learning Repository

The dataset contains student information such as:

- Age
- Study Time
- Previous Failures
- Absences
- Family Support
- Internet Access
- Parent Education
- Health
- Going Out
- School Support
- and many more.

### Target Variable

A new target column named **pass_fail** is created using the final grade (G3).

- Pass → G3 ≥ 10
- Fail → G3 < 10

The grade columns **G1**, **G2**, and **G3** are removed during model training to avoid data leakage and make the prediction realistic.

---

## 🔄 Project Workflow

Dataset

↓

Exploratory Data Analysis (EDA)

↓

Data Preprocessing

↓

Feature Encoding & Scaling

↓

Train-Test Split

↓

Model Training

↓

Model Evaluation

↓

Prediction Interface

---

## 📊 Exploratory Data Analysis

EDA was performed to understand the dataset and identify relationships between different features.

Visualizations include:

- Pass vs Fail Distribution
- Study Time Analysis
- Absence Analysis
- Previous Failure Analysis
- Feature Relationships

---

## ⚙️ Data Preprocessing

- One-Hot Encoding
- Standard Scaling
- Train-Test Split (80:20)
- Pipeline Implementation

---

## 🤖 Machine Learning Models

- Logistic Regression
- Random Forest Classifier

The best-performing model is selected based on evaluation metrics.

---

## 📈 Model Evaluation

The models are evaluated using:

- Accuracy
- Confusion Matrix
- Classification Report

---

## 💻 Features

- Data Analysis
- Machine Learning Pipeline
- Interactive Prediction Interface
- Model Comparison
- Model Saving using Joblib

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- ipywidgets

---

## 📷 Prediction

Users can enter student information through an interactive interface to predict whether the student is likely to pass or fail.

---

## 🚀 Future Improvements

- Improve prediction accuracy
- Handle class imbalance using SMOTE
- Test additional Machine Learning models
- Deploy as a web application
- Add real-time analytics dashboard

---

## 👨‍💻 Author

**Sandhya Pandey**
