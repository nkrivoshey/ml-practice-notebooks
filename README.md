# ML Practice Notebooks

> A structured collection of machine learning practice tasks — from raw data to tuned models.

Each folder contains a standalone Jupyter notebook covering a full ML pipeline: EDA, feature engineering, model training, evaluation, and hyperparameter tuning.

## Projects

| Folder | Task | Algorithm(s) | Dataset |
|--------|------|-------------|---------|
| [`car-price/`](car-price/) | Regression: predict used car price | Linear Regression, Random Forest, XGBoost | ~10K cars, mixed features |
| [`citrus-type/`](citrus-type/) | Classification: orange vs. grapefruit | Logistic Regression, Decision Tree, SVM | ~10K samples |
| [`diamond-price/`](diamond-price/) | Regression: predict diamond price | Random Forest, Gradient Boosting | ~50K diamonds (carat, cut, clarity) |
| [`wine-price/`](wine-price/) | Regression: predict wine quality score | Ridge, Lasso, XGBoost | UCI Wine dataset |
| [`income-level/`](income-level/) | Binary classification: income >50K | Logistic Regression, XGBoost, Random Forest | Census income dataset |

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189fdd?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)

## What each notebook covers

1. **EDA** — distributions, correlations, outlier detection
2. **Feature engineering** — encoding, scaling, missing value handling
3. **Baseline model** — simple model to set the floor
4. **Model comparison** — 3-5 algorithms benchmarked
5. **Tuning** — GridSearchCV / RandomizedSearchCV
6. **Evaluation** — RMSE/MAE for regression, F1/ROC-AUC for classification

## How to run

```bash
pip install pandas scikit-learn xgboost matplotlib seaborn jupyter
jupyter notebook
```

---

*Part of [nkrivoshey's portfolio](https://github.com/nkrivoshey)*
