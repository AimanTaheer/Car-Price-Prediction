Car Price Prediction using Machine Learning

Project Overview
This project focuses on predicting the selling price of used cars using Machine Learning. A Linear Regression model was developed using a car dataset.

Technologies & Libraries
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Joblib
Google Colab

Project Workflow

1. Data Cleaning & Preprocessing
Loaded and inspected the dataset.
Checked missing values and dataset information.
Removed the Car_Name column.
Created a new feature, Car_Age, from the manufacturing year.
Encoded categorical variables using one-hot encoding.

2. Exploratory Data Analysis (EDA)
Created visualizations including:
Correlation heatmap
Selling price distribution
Car age vs. selling price
Fuel type distribution

3. Model Building
Separated the features and target variable.
Split the data into training and testing sets.
Trained a Linear Regression model.
Generated predictions on test data.

4. Model Evaluation
Evaluated the model using:
Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score
Also visualized actual vs. predicted prices and the distribution of prediction errors.

5. Model Saving
Saved the trained model using Joblib.
Repository Contents
Jupyter Notebook: Complete project implementation.
CSV Dataset: Dataset used for training and testing.
PKL File: Saved trained Linear Regression model.

Internship
CodeAlpha Data Science Internship — Task 2
