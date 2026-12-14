# Explainable Machine Learning for Predictive Maintenance

This project develops an **explainable machine learning framework for predicting manufacturing equipment failures**.

## Overview
The project compares four machine learning algorithms:
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

The **AI4I 2020 Predictive Maintenance Dataset** is used for model development and evaluation.

## Key Features
- Data preprocessing and exploratory analysis
- Class imbalance handling using **SMOTE**
- Comparative machine learning modelling
- Hyperparameter tuning
- Performance evaluation using Accuracy, Precision, Recall, F1-score, ROC-AUC and PR-AUC
- Explainable AI using **SHAP and LIME**

## Best Model
The tuned **XGBoost model** achieved:
- Accuracy: **98.70%**
- Precision: **92.00%**
- Recall: **67.65%**
- F1-score: **77.97%**
- PR-AUC: **0.8291**

## Technologies
Python • Pandas • NumPy • Scikit-learn • XGBoost • SHAP • LIME • Imbalanced-learn

## Repository Structure
```text
├── Dissertation_ML.ipynb
├── ai4i2020.csv
├── final_model_results.csv
├── shap_feature_importance.csv
├── lime_feature_explanation.csv
└── README.md
```

## Purpose
The project demonstrates how machine learning and explainable AI can support **predictive maintenance and more transparent manufacturing failure prediction**.
