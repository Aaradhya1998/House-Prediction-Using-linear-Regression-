# Housing Price Prediction Project

## Project Overview
This project aims to predict housing prices using various features of residential properties. It involves data loading, exploratory data analysis (EDA), data preprocessing, model training, and evaluation. The goal is to build a robust machine learning model that can accurately estimate house prices based on their characteristics.

## Data Source
The dataset used for this project is `Housing.csv`. It contains information about residential properties, including price and several other features.

## Features
The dataset includes the following features:

### Numerical Features
- **price**: The target variable, representing the sale price of the house.
- **area**: The area of the property in square feet.
- **bedrooms**: Number of bedrooms.
- **bathrooms**: Number of bathrooms.
- **stories**: Number of stories in the house.
- **parking**: Number of parking spaces.

### Categorical Features
- **mainroad**: Whether the property is on a main road (yes/no).
- **guestroom**: Whether the property has a guest room (yes/no).
- **basement**: Whether the property has a basement (yes/no).
- **hotwaterheating**: Whether the property has hot water heating (yes/no).
- **airconditioning**: Whether the property has air conditioning (yes/no).
- **prefarea**: Whether the property is in a preferred area (yes/no).
- **furnishingstatus**: The furnishing status of the property (furnished, semi-furnished, unfurnished).

## Methodology
The project follows a standard machine learning pipeline:

1.  **Data Loading**: Load the `Housing.csv` dataset into a Pandas DataFrame.
2.  **Exploratory Data Analysis (EDA)**: Conduct initial analysis to understand data distribution, identify missing values, duplicates, and visualize relationships between features and the target variable.
3.  **Data Preprocessing**:
    *   Handle missing values (if any) by imputation.
    *   Remove duplicate rows.
    *   Encode categorical features using One-Hot Encoding.
    *   Scale numerical features using StandardScaler.
4.  **Model Training**: Train a Linear Regression model.
5.  **Model Evaluation**: Evaluate the model's performance using metrics such as Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-squared (R²).
6.  **Prediction**: Demonstrate how to predict the price for a new, unseen house.

## Results
The Linear Regression model achieved the following performance on the test set:
- **Mean Absolute Error (MAE)**: Measures the average magnitude of the errors in a set of predictions, without considering their direction. A MAE of `970043.40` means that, on average, the model's predictions are off by approximately $970,043.40.
- **Mean Squared Error (MSE)**: Measures the average of the squares of the errors. It gives higher weight to larger errors. An MSE of `1754318687330.67` indicates the average squared difference between predicted and actual values.
- **Root Mean Squared Error (RMSE)**: The square root of MSE. It is in the same units as the target variable, making it more interpretable. An RMSE of `1324506.96` means the standard deviation of the residuals (prediction errors) is approximately $1,324,506.96.
- **R-squared Score (R²)**: Represents the proportion of the variance in the dependent variable that is predictable from the independent variables. An R² score of `0.65` suggests that approximately 65% of the variance in house prices can be explained by the features included in the model.

## How to Run the Notebook

1.  **Ensure `Housing.csv` is available**: Make sure the `Housing.csv` dataset is in the same directory as the notebook, or update the `DATASET_PATH` variable to its correct location.
2.  **Install Dependencies**: All necessary libraries are imported at the beginning of the notebook (`pandas`, `numpy`, `matplotlib`, `seaborn`, `sklearn`). If you encounter any `ModuleNotFoundError`, you might need to install them using `pip install <library_name>`.
3.  **Run Cells Sequentially**: Execute each cell in the notebook in order, from top to bottom. This will perform data loading, preprocessing, model training, and evaluation.
4.  **Review Outputs**: Observe the printed outputs, visualizations, and metrics to understand each step of the analysis and the model's performance.
