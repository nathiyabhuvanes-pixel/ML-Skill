# Indian Electric Vehicle Price Prediction Using Machine Learning

## Introduction

This project uses Machine Learning to estimate the prices of electric vehicles in India. Ridge Regression is applied to understand the relationship between vehicle specifications and their prices.

## Aim

To develop a Ridge Regression model that predicts electric vehicle prices and reduces overfitting using regularization.

## Dataset Description

- Dataset: Indian Electric Vehicle Dataset
- Input: Vehicle specifications and related attributes
- Output: Electric Vehicle Price

## Software Requirements

- Python
- Google Colab
- Jupyter Notebook

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Implementation Steps

1. Import the required Python libraries.
2. Load the Indian Electric Vehicle dataset.
3. Explore the dataset and understand its features.
4. Check and handle missing values.
5. Encode categorical variables into numerical values.
6. Select important features related to vehicle prices.
7. Divide the dataset into training and testing sets.
8. Standardize the input features.
9. Create and train the Ridge Regression model.
10. Predict vehicle prices using training and testing data.
11. Calculate MAE, RMSE and R² Score.
12. Compare training and testing results.
13. Test different alpha values.
14. Visualize the model performance using graphs.

## Algorithm

**Ridge Regression**

Ridge Regression is a supervised Machine Learning algorithm that uses L2 regularization to reduce overfitting and control large coefficient values.

## Evaluation Metrics

**1. MAE:** Measures the average absolute prediction error.

**2. RMSE:** Measures prediction errors by giving more importance to larger errors.

**3. R² Score:** Measures how well the model explains the variation in vehicle prices.

## Regularization Analysis

Different alpha values are used to analyze the effect of regularization.

- Alpha = 0.01
- Alpha = 0.1
- Alpha = 1
- Alpha = 10
- Alpha = 100

The results are compared to identify a suitable alpha value.

## Graphs

1. Alpha vs R² Score
2. Alpha vs RMSE
3. Alpha vs MAE
4. Actual Price vs Predicted Price

## Benefits

- Helps predict electric vehicle prices.
- Reduces model overfitting.
- Improves understanding of regularization.
- Helps analyze important vehicle features.
- Provides performance comparisons using evaluation metrics.

## Conclusion

This project demonstrates the use of Ridge Regression for electric vehicle price prediction. By applying feature scaling and L2 regularization, the model performance can be analyzed and overfitting can be controlled.
