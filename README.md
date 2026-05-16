# Predicting Housing Prices using Machine Learning

## Overview
This project focuses on predicting housing prices using machine learning techniques and data analysis. The objective is to build a predictive model capable of estimating house prices based on various housing features such as location, number of rooms, area, and other property-related attributes.

The project covers the complete machine learning workflow including:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Model building
- Model evaluation
- Prediction and interpretation

---

## Problem Statement
Accurately predicting housing prices is an important task in the real estate industry. Housing prices depend on multiple factors such as property size, location, number of bedrooms, and neighborhood characteristics. This project aims to use regression-based machine learning models to predict housing prices efficiently.

---

## Dataset
The dataset contains housing-related features and target price values.

### Features may include:
- Number of bedrooms
- Number of bathrooms
- Area / square footage
- Location
- Floors
- Parking availability
- Age of property
- Furnishing status

### Target Variable
- Housing Price

---

## Technologies Used

### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

### 1. Data Collection
The dataset was imported and inspected for structure, missing values, and data types.

### 2. Data Preprocessing
- Handling missing values
- Removing duplicates
- Encoding categorical variables
- Feature scaling

### 3. Exploratory Data Analysis (EDA)
Performed visual and statistical analysis to understand:
- Distribution of housing prices
- Correlation between variables
- Outliers and trends
- Important features affecting prices

### 4. Feature Engineering
Relevant features were selected and transformed to improve model performance.

### 5. Model Building
Regression models were trained on the processed dataset for price prediction.

Possible models used:
- Linear Regression
- Decision Tree Regression
- Random Forest Regression

### 6. Model Evaluation
The models were evaluated using performance metrics such as:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## Results
The machine learning models successfully predicted housing prices with good accuracy. The project demonstrates how data preprocessing and feature engineering significantly improve predictive performance.

---

## Key Learnings
- Data cleaning and preprocessing techniques
- Exploratory data analysis using visualizations
- Regression-based machine learning models
- Feature engineering methods
- Model evaluation and interpretation

---

## Folder Structure

```bash
├── Predicting_Housing_Prices.ipynb
├── dataset.csv
├── README.md
```

---

## How to Run the Project

### Clone the Repository
```bash
git clone https://github.com/your-username/predicting-housing-prices.git
```

### Navigate to the Project Folder
```bash
cd predicting-housing-prices
```

### Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the Notebook
Open the Jupyter Notebook and execute all cells.

```bash
jupyter notebook
```

---

## Future Improvements
- Hyperparameter tuning
- Deployment using Flask or Streamlit
- Adding advanced ensemble models
- Using larger real-world datasets

---

## Author
**Mohit Kulhari**  
M.Sc. Statistics, IIT Kanpur
