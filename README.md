# 🏡 House Prices Prediction — End-to-End Machine Learning

An end-to-end regression pipeline built in Python to predict residential property sale prices using the Ames Housing dataset.

## 📌 Project Workflow
1. **Exploratory Data Analysis (EDA):** Analyzed target price distributions and feature correlations.
2. **Data Preprocessing:** Removed features with >50% missing values, imputed remaining numerical/categorical nulls using median/mode, and removed extreme spatial-price outliers.
3. **Feature Engineering:** Converted categorical variables via One-Hot Encoding and performed an 80/20 train-test split.
4. **Model Benchmarking:** Trained and evaluated Linear Regression, Random Forest, and Gradient Boosting Regressors.

## 📊 Model Performance

| Model | R² Score | MAE | RMSE |
| :--- | :---: | :---: | :---: |
| Linear Regression | 0.8764 | $18,141.47 | $26,125.04 |
| Random Forest | 0.8921 | $17,038.67 | $24,407.75 |
| **Gradient Boosting** | **0.9178** | **$15,227.56** | **$21,303.77** |

## 📈 Visualizations
* `actual_vs_predicted.png` — Prediction alignment against actual sale prices.
* `feature_importance.png` — Top 10 property attributes influencing valuation.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
