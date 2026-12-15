# House Price Prediction with Linear Regression

**Oasis Infobyte · Data Analytics Internship · Level 2 · Task 1**
**Author:** Ahmed Essam

## Objective
Build and evaluate a linear regression model that predicts house sale prices from property features (area, quality, age, location), covering the full workflow from data cleaning to model interpretation.

## Dataset
Kaggle "House Prices: Advanced Regression Techniques" (`train.csv`): 1,460 houses in Ames, Iowa, 81 columns, target `SalePrice`.
The file is included in this folder as `train.csv`. Original source: https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

## Tech Stack
Python, pandas, numpy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## Workflow
1. EDA: null check, descriptive statistics, target distribution (log transform reduces skewness from 1.88 to 0.12)
2. Correlation heatmap and feature selection discussion
3. Data preparation: 2 outliers removed, missing values handled by rule, one-hot encoding (270 features)
4. 80/20 train/test split and Linear Regression
5. Evaluation: MSE, RMSE and R², on the log scale and in dollars
6. Actual vs predicted scatter plot and residual analysis
7. Coefficient analysis on standardised features
8. Bonus: Ridge and Lasso comparison

## Results
| Model | RMSE (log) | R² (log) | RMSE ($) | R² ($) |
|---|---|---|---|---|
| Linear Regression | 0.14 | 0.88 | 22,318 | 0.91 |
| Ridge (alpha=10) | 0.12 | 0.91 | 20,006 | 0.93 |
| Lasso (alpha=0.001) | 0.12 | 0.91 | 19,910 | 0.93 |

## Key Findings
- Size, build quality and age drive price most: `GrLivArea` and floor areas, `OverallQual`, `OverallCond` and `YearBuilt`.
- Regularised models beat plain Linear Regression. Lasso matches Ridge while keeping only 82 of 270 features.
- Residuals are centred on zero with no clear pattern, so a linear model on log(price) is appropriate.
- Dummy-variable coefficients are relative to the dropped baseline category, so rare categories (for example `PoolQC`) give unreliable coefficients and were excluded from the coefficient analysis.

## Limitations
Single train/test split with fixed regularisation strengths, a small imputation leak (LotFrontage imputed before splitting), and data from one city only.

## Screenshots
![Target distribution](screenshots/target_distribution.png)
![Correlation heatmap](screenshots/correlation_heatmap.png)
![Actual vs predicted](screenshots/actual_vs_predicted.png)
![Residuals](screenshots/residuals.png)
![Model comparison](screenshots/model_comparison.png)

## How to Run
1. Install the requirements: `pip install pandas numpy matplotlib seaborn scikit-learn notebook`
2. Keep `train.csv` next to the notebook (already included in this folder).
3. Run `jupyter notebook`, open `House_Price_Prediction.ipynb` and choose Restart & Run All.

## Files
- `House_Price_Prediction.ipynb`: the full workflow
- `screenshots/`: key outputs
- `train.csv`: raw dataset (Kaggle)

## Demo Video
[Watch the demo on LinkedIn](https://lnkd.in/p/eVvPbA_R)
