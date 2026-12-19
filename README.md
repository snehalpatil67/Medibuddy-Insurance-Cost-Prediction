# Medibuddy-Insurance-Cost-Prediction
Medical Insurance Cost Prediction using Python and Machine Learning

## Project Overview
This project focuses on analyzing medical insurance data and predicting insurance charges using Machine Learning techniques.

## Objectives
- Analyze the factors affecting medical insurance charges.
- Study the impact of age, gender, BMI, smoking status, number of children, and region.
- Build and evaluate Machine Learning models to predict insurance costs.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Dataset
The project uses two datasets:
- Personal Details Dataset
- Insurance Price Dataset

Both datasets are merged using the Policy Number.

## Exploratory Data Analysis
The analysis includes:
- Gender vs Insurance Charges
- Average Insurance Charges
- Region-wise Insurance Charges
- Number of Children vs Charges
- BMI vs Insurance Charges
- Smoking Status vs Charges
- Age vs Insurance Charges
- BMI Category vs Charges

## Machine Learning Algorithms
The following algorithms were implemented:
- Linear Regression
- Random Forest
- Decision Tree
- Gradient Boosting
- XGBoost

## Model Performance
XGBoost performed best among the evaluated models.

- R² Score: 86.55%
- Mean Absolute Error (MAE): ₹2,332.11

Hyperparameter tuning was performed using GridSearchCV.

## Conclusion
The project successfully analyzes medical insurance costs and builds a Machine Learning model to predict insurance charges. XGBoost was selected as the final model based on its performance.

## Author
MediBuddy Insurance Cost Prediction Project
