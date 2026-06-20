# House Price Prediction using Linear Regression

## Project Overview
This project predicts house prices using a Linear Regression model based on:

- Square Footage (GrLivArea)
- Number of Bedrooms (BedroomAbvGr)
- Number of Bathrooms (FullBath)

The model is trained using the Kaggle House Prices dataset and can estimate house prices from user-provided inputs.

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-Learn

---

## Dataset

Dataset: House Prices - Advanced Regression Techniques (Kaggle)

File Used:
- train.csv

---

## Features Used

- GrLivArea (Square Footage)
- BedroomAbvGr (Bedrooms)
- FullBath (Bathrooms)

Target Variable:
- SalePrice

---

## Model Performance

- R² Score: 0.6341
- Mean Squared Error (MSE): 2806426667.24

---

## Sample Prediction

Input:
- Square Footage: 2000
- Bedrooms: 3
- Bathrooms: 2

Predicted House Price:
- $240,377.51

---

## Project Workflow

1. Import Libraries
2. Load Dataset
3. Select Features and Target
4. Split Data into Training and Testing Sets
5. Train Linear Regression Model
6. Evaluate Model Performance
7. Visualize Results
8. Predict House Prices using User Input

---

## Conclusion

A Linear Regression model was successfully implemented to predict house prices. The model achieved an R² score of 0.6341 and can estimate house prices based on square footage, number of bedrooms, and number of bathrooms.