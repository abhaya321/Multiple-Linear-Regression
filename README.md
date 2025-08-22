# Manual Multivariable Linear Regression Project

## Overview
This project implements multivariable linear regression from scratch using Python and NumPy, without using sklearn's built-in regression functions. The goal is to understand the underlying mechanics of linear regression including:

- Data preprocessing and feature scaling
- Adding intercept term
- Implementing gradient descent algorithm
- Cost function computation (Mean Squared Error)
- Model training and convergence checking
- Model evaluation (MSE and R²)
- Visualization of cost convergence and predictions

## Dataset
The project uses the Boston Housing dataset (or any similar dataset with multiple features and continuous target variable).

## How It Works
1. Load and preprocess the data.
2. Scale features manually or using libraries.
3. Add intercept term for bias.
4. Split data into training and test sets.
5. Initialize model parameters.
6. Use gradient descent to iteratively optimize parameters by minimizing cost.
7. Implement convergence criteria to stop training early.
8. Evaluate the model on test data using MSE and R².
9. Plot cost decrease and actual vs predicted values.

## How to Run
- Ensure you have Python installed with NumPy, Pandas, and Matplotlib.
- Place the dataset as a CSV and load it.
- Run the script manual_linear_regression.py (or your notebook).
- Check console output for training progress and evaluation.
- View generated plots for cost convergence and prediction accuracy.

## Key Files
- manual_linear_regression.py (main script with manual implementation)
- Dataset file (e.g., boston_housing.csv)

## Learnings
- Understanding matrix operations in linear regression.
- Implementing gradient descent manually.
- Effect of learning rate and iterations on convergence.
- Importance of feature scaling.
- Evaluating regression models with MSE and R².
