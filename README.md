# Task 1: Understanding Dataset & Data Types

## 📌 Project Overview
An exploratory analysis of the **Titanic Dataset** to identify data structures, statistical distributions, and machine learning readiness.

## 🛠️ Implementation Steps
* **Data Loading**: Loaded the dataset using Pandas and inspected the first/last 5 records to understand the row/column structure.
* **Feature Identification**: Classified columns into Numerical (Age, Fare), Categorical (Sex, Embarked), Ordinal (Pclass), and Binary (Survived) types.
* **Statistical Analysis**: Leveraged `df.info()` and `df.describe()` to analyze data types, non-null counts, and summary statistics.
* **Target Identification**: Identified `Survived` as the target variable for ML suitability.

## 🔍 Key Observations
* **Data Quality**: Significant missing values were found in `Age` and `Cabin` columns.
* **Class Balance**: The dataset shows a survival rate of ~38%, indicating a slight class imbalance.
* **ML Readiness**: The data requires encoding of categorical features and imputation of missing values before it can be used for modeling.
