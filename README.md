# Mercedes-Benz Greener Manufacturing – Kaggle Competition

This repository contains my machine learning solution for the **Mercedes-Benz Greener Manufacturing** Kaggle competition. The goal of the competition is to predict the testing time of customized Mercedes-Benz cars and help reduce unnecessary testing time.

## 🏭 Competition Background

Mercedes-Benz vehicles can have many different feature combinations, and each configuration needs to go through a testing process before approval. The competition provides a high-dimensional dataset containing different combinations of vehicle features.

The objective is to build a regression model that can predict the testing time (`y`) for each configuration.

---

## 🎯 Objective

* Build a regression model to predict vehicle testing time.
* Handle high-dimensional categorical features.
* Perform data preprocessing and feature encoding.
* Evaluate the model using a train-validation split.
* Analyze model performance and prediction errors.

---

## 📊 Evaluation Metric

The competition uses the **R² (coefficient of determination)** metric to evaluate model performance.

A score closer to **1.0** indicates better predictive performance.

---

## 🤖 Model & Results

I implemented a **Linear Regression** model using a **75/25 train-validation split**.

* **Training R²:** ~0.54
* **Validation R²:** ~0.54

The similar scores on the training and validation datasets indicate consistent model performance.

---

## 🛠️ Technologies & Techniques

* Python
* Pandas
* NumPy
* Scikit-learn
* Linear Regression
* Data Preprocessing
* Feature Encoding
* Train-Validation Split
* R² Evaluation
* Error Analysis

---

## 📁 Project Structure

```text
Kaggle_Mercedes_Benz_Regression/
│
├── data/
├── notebooks/
├── src/
├── README.md
└── ...
```

---

## 📌 Key Takeaway

This project helped me understand how regression models can be applied to high-dimensional datasets and how preprocessing, feature encoding, and validation affect model performance.

**Project:** Mercedes-Benz Greener Manufacturing – Regression Modeling
