# Syntecxhub_House_Price_Prediction
Linear Regression based House Price Prediction using Ames Housing Dataset


AIM: House Price Prediction using Linear Regression

# Project Description
This project is about predicting house prices using a basic Machine Learning approach.  
I used **Linear Regression** to estimate house sale prices based on different features such as house size, quality, location, and other properties.

# Language used: Python

# Dataset Information
- Dataset: Ames Housing Dataset  
- Source: Kaggle  
- Target variable: `SalePrice`  
- Number of rows: 2930  

The dataset contains both numerical and categorical features related to residential houses.



# Data Cleaning and Preparation
Before training the model, several preprocessing steps were performed:

- Removed unnecessary or sparse columns such as IDs and features with very few values
- Handled missing values:
  - Used `0` or `"None"` where a feature does not exist (e.g. basement, garage)
  - Filled `Lot Frontage` using median
  - Filled `Electrical` using the most frequent value(mode)
- Converted categorical variables into numerical format using one-hot encoding
- Separated input features and the target variable

These steps helped make the data suitable for training this Linear Regression model.

# Model Training
- Algorithm used: Multiple Linear Regression
- Library: scikit-learn, Numpy, Pandas
- Data split: 80% training, 20% testing

The model was trained on the cleaned dataset to learn the relationship between features and house prices.


# Model Evaluation
The model was evaluated using:

- RMSE (Root Mean Squared Error) – shows the average prediction error
- R² Score– shows how much variance in house prices is explained by the model

These metrics help understand how well the model performs on unseen data.



# Feature Importance (Coefficient Interpretation)
The coefficients of the Linear Regression model were analyzed to understand feature impact:

- Positive coefficient → feature increases house price
- Negative coefficient → feature decreases house price
- Higher absolute value → stronger influence

This makes the model easier to interpret.
# Model Saving
The trained model was saved using `joblib` so it can be reused later without retraining.



# Example Prediction
An example prediction was made on test data to compare the predicted house price with the actual sale price. This helps demonstrate how the model works in practice.




# Conclusion
This project covers the full machine learning pipeline including data preprocessing, model training, evaluation, and interpretation. It helped me build a strong understanding of how regression models work on real-world datasets.



# Author
Samriddhi Sharma 


## Model Training
- Algorithm used: **Linear Regres**
