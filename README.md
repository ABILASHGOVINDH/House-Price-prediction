# House Prices Prediction

## Project Overview
The objective of this project is to predict house prices using the **Kaggle House Prices dataset**. The project follows a structured workflow including data cleaning, exploratory data analysis (EDA), model training, evaluation, and comparison of multiple regression algorithms. Optional steps involve feature importance analysis and hyperparameter tuning to improve model performance.

---

## Dependencies
This project relies on the following Python libraries:

- **Data Handling & Computation:** `numpy`, `pandas`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Preprocessing & Encoding:** `LabelEncoder` from `sklearn`
- **Modeling & Evaluation:**  
  - `LinearRegression`, `RandomForestRegressor` from `sklearn`  
  - `XGBRegressor` from `xgboost`  
  - `train_test_split` from `sklearn`  
  - `GridSearchCV` for hyperparameter tuning  
- **Evaluation Metrics:** RMSE and R² score from `sklearn`
### Installation
Install dependencies using `pip`:
---

## Workflow & Methodology

### Step 1: Data Cleaning & Preprocessing
- Handled missing values using appropriate strategies (mean/mode or removal).  
- Encoded categorical variables using `LabelEncoder`.  
- Scaled numerical features when necessary to improve model performance.

### Step 2: Exploratory Data Analysis (EDA)
- Visualized feature distributions and relationships using `matplotlib` and `seaborn`.  
- Identified important features influencing house prices.  
- Extracted insights to guide model selection and feature engineering.

### Step 3: Model Training
- Split dataset into training and testing sets using `train_test_split`.  
- Trained multiple regression models:  
  - **Linear Regression** – baseline model for predicting prices  
  - **Random Forest Regressor** – captures non-linear relationships  
  - **XGBoost Regressor** – gradient boosting for improved accuracy  

### Step 4: Model Evaluation
- Compared models using **RMSE** (Root Mean Squared Error) and **R² score**.  
- Optional: performed `GridSearchCV` for hyperparameter tuning.

### Step 5: Optional Analysis
- Extracted feature importance from tree-based models (Random Forest & XGBoost).  
- Identified features that most affect house prices.

---

## Results Summary

**EDA Insights:**  
- Features such as **overall quality**, **square footage**, and **year built** are highly correlated with house prices.  

**Model Performance:**

| Model                    | RMSE      | R² Score  |
|---------------------------|-----------|-----------|
| Linear Regression         | 0.582970  | 0.660593  |
| Random Forest Regression  | 0.455048  | 0.793203  |
| XGBoost                   | 0.405072  | 0.836132  |

**Observations:**  
- Linear Regression serves as a baseline but may underfit complex relationships.  
- Random Forest improves predictions by capturing non-linear patterns.  
- XGBoost achieves the best performance after hyperparameter tuning.

---

## Summary
This project demonstrates a complete machine learning workflow for **house price prediction**, from data cleaning and EDA to model training, evaluation, and feature importance analysis. The results show that ensemble and boosting methods (Random Forest and XGBoost) outperform linear models for capturing complex relationships in housing data.

---

## How to Run
1. Clone the repository:  
   ```bash
   git clone <repo_url>
