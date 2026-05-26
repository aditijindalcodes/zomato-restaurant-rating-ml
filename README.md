# Zomato Restaurant Rating Prediction

End-to-end ML project predicting restaurant ratings using the Zomato dataset.  
Covers both **regression** (predicting exact rating) and **multiclass classification** (Poor / Average / Good / Excellent).

## Problem Statement
Given restaurant features (location, cost, votes, type, online ordering), predict:
1. The exact Zomato rating (regression)
2. The rating category — Poor / Average / Good / Excellent (classification)

## Dataset
[Zomato Bangalore Restaurants Dataset](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants) — ~50,000 restaurant records

## Models Implemented

### Regression
| Model | Test R² | RMSE |
|-------|---------|------|
| Linear Regression (Baseline) | — | — |
| Ridge (L2) | — | — |
| Lasso (L1) | — | — |
| Random Forest Regressor | — | — |

### Classification (4-class)
Decision Tree, Logistic Regression (L1 & L2), Random Forest, KNN, SVM, XGBoost, Bagging Classifier

## Key Results
- Best classifier: **XGBoost** (fill in your accuracy here)
- Best regressor: **Random Forest** (fill in your R² here)
- Visualizations: EDA plots, correlation heatmap, ROC curves, confusion matrices, coefficient analysis

## Tech Stack
`Python` `Scikit-learn` `XGBoost` `Pandas` `Seaborn` `Matplotlib` `NumPy`

## How to Run
1. Clone the repo: `git clone https://github.com/YOUR_USERNAME/zomato-restaurant-rating-ml`
2. Download the dataset from Kaggle and place it in the project folder
3. Open `zomato_rating_prediction.ipynb` in Jupyter or Google Colab
4. Run all cells in order
