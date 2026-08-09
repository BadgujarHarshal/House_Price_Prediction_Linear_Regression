# House Price Prediction using Linear Regression

## Project Overview

This project implements an end-to-end machine learning system for predicting residential house sale prices using Linear Regression.

The project uses the Kaggle House Prices - Advanced Regression Techniques dataset, which contains detailed information about residential properties in Ames, Iowa.

The complete workflow includes:

- Loading the dataset
- Exploratory data analysis
- Dataset inspection
- Missing-value analysis
- Duplicate detection
- Target-variable analysis
- Feature correlation analysis
- Numerical and categorical feature identification
- Data preprocessing
- Missing-value imputation
- Feature scaling
- One-Hot Encoding
- Train-validation splitting
- Linear Regression model training
- Model evaluation
- Residual analysis
- Actual-vs-predicted analysis
- Final model training
- Test-set prediction
- Submission file generation
- Model serialization

The final Linear Regression model is saved using Joblib and can be reused for future predictions.

---

## Objective

The primary objective of this project is to build a regression model capable of predicting house sale prices from property characteristics.

The target variable is:

`SalePrice`

The model learns relationships between house characteristics such as:

- Overall quality
- Living area
- Basement area
- Garage information
- Year built
- Neighborhood
- Lot area
- Number of rooms
- Bathrooms
- Exterior characteristics
- Property condition
- Sale information

and the final sale price of the property.

---

## Dataset

The project uses the:

**House Prices - Advanced Regression Techniques**

dataset from Kaggle.

The dataset contains information about residential properties in Ames, Iowa.

### Training Dataset

The original training dataset contains:

- Rows: 1,460
- Columns: 81
- Features before encoding: 79
- Target variable: `SalePrice`

### Kaggle Test Dataset

The Kaggle test dataset contains:

- Rows: 1,459
- Columns: 80
- Features before encoding: 79

The Kaggle test dataset does not contain the actual `SalePrice` values.

Therefore, the original training dataset was divided into:

- 80% training data
- 20% validation data

This validation split was used to evaluate the model using known `SalePrice` values.

---

## Target Variable

The target variable is:

`SalePrice`

`SalePrice` represents the final sale price of each residential property.

### SalePrice Statistics

| Statistic | Value |
|---|---:|
| Count | 1,460 |
| Mean | 180,921.20 |
| Standard Deviation | 79,442.50 |
| Minimum | 34,900 |
| 25th Percentile | 129,975 |
| Median | 163,000 |
| 75th Percentile | 214,000 |
| Maximum | 755,000 |

There are no missing values in the `SalePrice` column.

---

## Dataset Inspection

The dataset contains:

- 1,460 training records
- 1,459 test records
- 79 original input features
- 1 target variable
- 36 numerical features
- 43 categorical features

No duplicate rows were found in the training dataset.

Duplicate rows:

`0`

Missing values were identified and handled through the preprocessing pipeline.

---

## Missing Values

Several columns contain missing values.

The columns with the highest number of missing values include:

| Feature | Missing Values | Missing Percentage |
|---|---:|---:|
| PoolQC | 1,453 | 99.52% |
| MiscFeature | 1,406 | 96.30% |
| Alley | 1,369 | 93.77% |
| Fence | 1,179 | 80.75% |
| MasVnrType | 872 | 59.73% |
| FireplaceQu | 690 | 47.26% |
| LotFrontage | 259 | 17.74% |
| GarageQual | 81 | 5.55% |
| GarageFinish | 81 | 5.55% |
| GarageType | 81 | 5.55% |

Additional missing values occur in several basement, garage, masonry, and electrical-related features.

Instead of manually modifying the dataset, missing values are handled automatically through the Scikit-Learn preprocessing pipeline.

---

## Feature Analysis

Several features show strong relationships with `SalePrice`.

### Top Positive Correlations

| Feature | Correlation with SalePrice |
|---|---:|
| OverallQual | 0.790982 |
| GrLivArea | 0.708624 |
| GarageCars | 0.640409 |
| GarageArea | 0.623431 |
| TotalBsmtSF | 0.613581 |
| 1stFlrSF | 0.605852 |
| FullBath | 0.560664 |
| TotRmsAbvGrd | 0.533723 |
| YearBuilt | 0.522897 |
| YearRemodAdd | 0.507101 |

`OverallQual` has the strongest positive correlation with `SalePrice` among the original numerical features.

### Selected Feature Analysis

The project also analyzes important individual features including:

- `LotArea`
- `OverallQual`
- `YearBuilt`
- `GrLivArea`
- `Neighborhood`
- `TotalBsmtSF`

These features are used for exploratory analysis and visualization.

The final Linear Regression model, however, uses the complete set of 79 original input features rather than only these six features.

---

## Features Used by the Model

The model uses:

- 36 numerical features
- 43 categorical features

Total:

**79 original input features**

### Numerical Features

```text
MSSubClass
LotFrontage
LotArea
OverallQual
OverallCond
YearBuilt
YearRemodAdd
MasVnrArea
BsmtFinSF1
BsmtFinSF2
BsmtUnfSF
TotalBsmtSF
1stFlrSF
2ndFlrSF
LowQualFinSF
GrLivArea
BsmtFullBath
BsmtHalfBath
FullBath
HalfBath
BedroomAbvGr
KitchenAbvGr
TotRmsAbvGrd
Fireplaces
GarageYrBlt
GarageCars
GarageArea
WoodDeckSF
OpenPorchSF
EnclosedPorch
3SsnPorch
ScreenPorch
PoolArea
MiscVal
MoSold
YrSold
