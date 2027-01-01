
# Features and Hyperparameter Tuning

## Project Overview

This project improves a Machine Learning model using feature engineering and hyperparameter tuning on the Iris dataset.

## Dataset

Iris Dataset from Scikit-learn.

## Feature Engineering

Two new features are created:

1. Petal Area = Petal Length × Petal Width
2. Petal Length-to-Width Ratio = Petal Length / Petal Width

## Machine Learning Model

Logistic Regression

## Cross-Validation

5-Fold Stratified Cross-Validation is used to evaluate model performance.

## Hyperparameter Tuning

GridSearchCV is used to find the best value of the C parameter for Logistic Regression.

## Evaluation Metric

Macro F1 Score is used to compare model performance.

## Before and After Comparison

The baseline model is compared with the model using engineered features and hyperparameter tuning.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- Scikit-learn

## How to Run

1. Install Python and Jupyter Notebook.
2. Install the required libraries.
3. Open features_tuning.ipynb.
4. Run all cells.

## Expected Outcome

A notebook showing feature engineering, cross-validation, hyperparameter tuning, and measured before-and-after model performance.
