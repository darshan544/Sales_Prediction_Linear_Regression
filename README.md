# Sales Prediction using Linear Regression

This project predicts product sales based on advertising budgets across TV, Radio, and Newspaper using Simple and Multiple Linear Regression.

## Dataset
- **Source:** `Advertising.csv` (200 rows, 4 columns: `TV`, `radio`, `newspaper`, `sales`)

## Tech Stack & Libraries
- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-Learn

To install the required libraries, run:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

## Steps Performed
1. **Data Cleaning & EDA:** Removed unnamed index column, checked for missing values, and visualized distributions and correlations (Histograms, Boxplots, Regplots, Heatmap).
2. **Simple Linear Regression (TV only):** Trained a baseline model using only `TV` advertising spend.
3. **Multiple Linear Regression:** Trained a model using all three features (`TV`, `radio`, `newspaper`).
4. **Evaluation:** Compared models using MSE, MAE, RMSE, and R² Score, along with an Actual vs. Predicted plot.

## Results
| Model                         | R² Score |  MAE  |  RMSE |
|:-----------------------------:|:--------:|:-----:|:-----:|
| Simple Linear Regression (TV) |   0.671  | 2.276 | 2.995 |
| Multiple Linear Regression    |   0.861  | 1.512 | 1.949 |
