# House Price Prediction using Linear Regression

## Project Overview

This project focuses on predicting house prices using a Linear Regression machine learning model.

The model is trained using the Kaggle House Prices dataset and uses important house-related features such as lot area, overall quality, year built, living area, neighborhood, and basement area.

The main goal of the project is to demonstrate the complete machine learning workflow, starting from loading and understanding the data and ending with model evaluation and visualization.

## Objective

The objective of this project is to build a regression model that can predict the sale price of a house based on selected property features.

The project follows these main steps:

* Load the dataset
* Explore and understand the data
* Check missing values and duplicate records
* Select relevant features
* Handle categorical data using One-Hot Encoding
* Split the dataset into training and testing sets
* Train a Linear Regression model
* Predict house prices
* Evaluate the model using RMSE and R² Score
* Visualize the relationship between features and house prices
* Compare actual and predicted prices

## Dataset

The project uses the House Prices: Advanced Regression Techniques dataset from Kaggle.

Dataset:
House Prices - Advanced Regression Techniques

The training dataset contains 1,460 records and 81 columns, including the target variable `SalePrice`.

The Kaggle test dataset contains 1,459 records and does not contain the actual `SalePrice` values.

For this project, the Kaggle training dataset was divided into an 80% training set and a 20% testing set so that the model could be evaluated using actual house prices.

## Features Used

The following six features were selected for the Linear Regression model:

* `LotArea` - Lot size in square feet
* `OverallQual` - Overall material and finish quality of the house
* `YearBuilt` - Original construction year
* `GrLivArea` - Above-ground living area
* `Neighborhood` - Physical location within Ames city limits
* `TotalBsmtSF` - Total basement area

The target variable is:

* `SalePrice` - Sale price of the house

## Technologies Used

* Python 3.x
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn
* Google Colab
* Git and GitHub

## Data Preprocessing

The selected numerical and categorical features were processed using a Scikit-Learn preprocessing pipeline.

Numerical features were handled using median imputation.

The categorical `Neighborhood` feature was converted into numerical features using One-Hot Encoding.

The preprocessing and model training steps were combined into a Scikit-Learn Pipeline to ensure that the same preprocessing process is consistently applied during training and prediction.

## Model

The machine learning algorithm used in this project is Linear Regression.

The dataset was divided as follows:

* Training data: 80%
* Testing data: 20%
* Random state: 42

The model was trained using the training portion of the dataset and evaluated on the unseen testing portion.

## Model Performance

The final baseline Linear Regression model achieved the following results:

| Metric   |    Result |
| -------- | --------: |
| RMSE     | 36,567.38 |
| R² Score |    0.8257 |

The R² score of 0.8257 indicates that the model explains approximately 82.57% of the variation in house sale prices in the test dataset.

The RMSE represents the typical magnitude of prediction error in the same unit as the target house price.

## Visualizations

The project includes several visualizations to better understand the dataset and model performance:

* Sale price and feature relationships
* GrLivArea vs SalePrice
* LotArea vs SalePrice
* OverallQual vs SalePrice
* Correlation heatmap
* Actual vs Predicted SalePrice
* Residual plot

These visualizations help identify relationships between the input features and house prices and provide a visual understanding of the model's prediction performance.

## Project Structure

```text
House_Price_Prediction_Linear_Regression/
│
├── House_Price_Prediction_Linear_Regression.ipynb
├── README.md
└── .gitignore
```

The dataset files are not included in the repository. They can be downloaded from the Kaggle competition page.

## How to Run the Project

### Option 1: Google Colab

1. Open the notebook in Google Colab.
2. Download the Kaggle House Prices dataset.
3. Upload `train.csv` and `test.csv` to the Colab environment.
4. Run the notebook cells sequentially.
5. Review the model evaluation metrics and visualizations.

### Option 2: Local Environment

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

Place the dataset files in the appropriate project directory and run the notebook using Jupyter Notebook, JupyterLab, or VS Code.

## Conclusion

This project demonstrates a complete machine learning regression workflow for house price prediction.

A Linear Regression model was trained using six selected house-related features. Categorical data was handled using One-Hot Encoding, while the data was divided into training and testing sets for proper evaluation.

The model achieved an RMSE of 36,567.38 and an R² score of 0.8257 on the test dataset.

The project provides a simple and interpretable baseline for house price prediction while demonstrating important machine learning concepts including data preprocessing, feature selection, model training, evaluation, and visualization.
