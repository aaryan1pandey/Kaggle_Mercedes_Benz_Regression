# Mercedes-Benz Greener Manufacturing – Kaggle Competition

This repository contains my machine learning solution for the **Mercedes-Benz Greener Manufacturing** Kaggle competition.  
The goal of the challenge is to **reduce the testing time** for customized Mercedes-Benz cars by predicting how long each configuration will take to pass the test bench.

## 🏭 Competition Background

Mercedes-Benz is one of the world leaders in automotive innovation, safety systems, and premium car manufacturing.  
Every customized vehicle configuration must pass a series of tests before being approved.  
Because there are thousands of possible feature combinations, testing is slow and computationally expensive — contributing to higher CO₂ emissions.

To help optimize this system, the competition provides a high-dimensional dataset representing different permutations of car features.  
The goal is to build an algorithm that can **predict the testing time** (`y`), reducing unnecessary delays and making manufacturing greener.

---

## 🎯 Objective

- Build a regression model that predicts the **time a car takes to pass testing**.
- Handle **high-dimensional sparse data** (curse of dimensionality).
- Improve prediction accuracy using feature engineering and advanced ML algorithms.

---

## 📊 Evaluation Metric

The competition uses the **R² (coefficient of determination)** metric:

\[
R^2 = 1 - \frac{SS_{res}}{SS_{tot}}
\]

A perfect score is **1.0**.

---

## 🗂 Project Structure

