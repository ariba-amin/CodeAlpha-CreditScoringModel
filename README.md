

# Loan Approval Prediction System

## Project Overview

This project is a machine learning model that predicts whether a loan application will be approved or rejected based on applicant details such as income, CIBIL score, loan amount, assets, and other financial factors. The goal is to automate the loan approval process using data-driven predictions.

---

## Machine Learning Models Used

Logistic Regression
Logistic Regression is a linear classification model that uses a weighted sum of all input features to make predictions.

Random Forest Classifier
Random Forest is an ensemble learning model that uses multiple decision trees and combines their results using majority voting.

---

## Project Workflow

1. Data loading and preprocessing
2. Handling missing values and encoding categorical variables
3. Splitting dataset into training and testing sets
4. Model training using Logistic Regression and Random Forest
5. Model evaluation using performance metrics
6. Feature importance analysis using Random Forest

---

## Evaluation Metrics

Confusion Matrix
Used to measure correct and incorrect predictions.

ROC-AUC Score
Used to evaluate how well the model distinguishes between approved and rejected cases.

Accuracy Score
Used to measure overall performance of the model.

---

## Key Findings

* Random Forest performed better compared to Logistic Regression
* CIBIL score is the most important feature in predicting loan approval
* Other important features include income, loan amount, and asset values

---

## Technologies Used

Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn

---

## Conclusion

Logistic Regression provides a simple baseline model for prediction, while Random Forest gives better accuracy by capturing complex patterns in the data. This project demonstrates how machine learning can be used to automate and improve loan approval decisions.


