# 🏠 House Price Prediction – Exploratory Data Analysis & Baseline Modeling 🏡

## 📌 Project Overview
This project presents a comprehensive **Exploratory Data Analysis (EDA)** and a **baseline regression model** for predicting house sale prices. The analysis focuses on understanding the dataset structure, cleaning and preprocessing data, exploring feature–target relationships, and extracting actionable insights to support predictive modeling.

This work was completed as part of a **Machine Learning Internship Assessment**, with emphasis on clarity, correctness, and real-world data science practices.

---

## 🎯 Objectives
- Understand the dataset structure and identify data quality issues  
- Perform robust data cleaning and domain-aware imputation  
- Explore distributions, relationships, and correlations with `SalePrice`  
- Derive meaningful insights and modeling recommendations  
- Train and evaluate a baseline regression model  

---

## 🧠 Insights & Recommendations
### Key Insights
- House prices are strongly driven by **quality and size-related features**
- Several variables exhibit **right-skewed distributions**
- Multicollinearity exists among size-related predictors

### Recommendations for Future Modeling
- Apply **log transformation** to `SalePrice`
- Use **regularized models** (Ridge/Lasso) to address multicollinearity
- Engineer composite features (e.g., total living area)
- Explicitly encode ordinal quality variables
- Explore tree-based models for non-linear relationships

---

## 📁 Dataset Information
Kaggle Competition: House Prices – Advanced Regression Techniques

Link:
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

---

## ▶️ Setup Instructions (Google Colab)
Option 1: Open Directly in Google Colab (Recommended)

- Download the notebook file: YurvanRamjan_ML_Intern_Assessment.ipynb
- Go to: https://colab.research.google.com
- Click File -> Upload notebook
- Upload the .ipynb file
- Run all cells sequentially from top to bottom

Google Colab already includes all required libraries
(Pandas, NumPy, Matplotlib, Seaborn, scikit-learn), so no manual installation is required.

Option 2: Open via GitHub (If hosted in a repository)

- Go to: https://colab.research.google.com
- Select the GitHub tab
- Paste the repository URL
- Choose YurvanRamjan_ML_Intern_Assessment.ipynb
- Click Open Notebook in New Tab

---

## 🧹 Data Understanding & Cleaning
Key preprocessing steps include:
- Removal of non-predictive identifiers (`Id`)
- Domain-aware handling of missing values (e.g., garages and basements)
- Conditional imputation distinguishing **true absence vs missing data**
- Type consistency between training and test datasets
- Data integrity validation using assertions

These steps ensure the dataset is **logically consistent, interpretable, and model-ready**.

---

## 📊 Exploratory Data Analysis (EDA)
The EDA process includes:
- **Descriptive statistics** (mean, median, mode, variance, missing values)
- **Distribution analysis** using histograms and KDE plots
- **Outlier detection** via boxplots
- **Univariate and multivariate analysis**
- **Correlation analysis** using heatmaps and ranked feature importance

### Key factors influencing house prices:
- Overall quality (`OverallQual`)
- Above-ground living area (`GrLivArea`)
- Basement size (`TotalBsmtSF`)
- Garage capacity and area (`GarageCars`, `GarageArea`)

---

## 🤖 Baseline Regression Model
A **Linear Regression** model was trained using EDA-selected features:
- `OverallQual`
- `GrLivArea`
- `GarageCars`
- `TotalBsmtSF`

### 📈 Model Performance
- **RMSE:** ~40,036  
- **R² Score:** ~0.79  

This indicates that the model explains approximately **79% of the variance** in house prices, providing a strong baseline for further improvement.

---

## 🛠️ Tools & Libraries
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- scikit-learn  
- Jupyter Notebook  

---

## 🧑 Author
Yurvan Ramjan