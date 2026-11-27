# Rainfall Time Series Forecasting (PRAICP-1004)

Forecast **monthly total rainfall** for the next 12 months and the **highest single-day rainfall** of each month, using 38+ years of Changi Climate Station data (Singapore).

**Result:** Evaluation grade **A (90/100)** on the DataMites capstone review.

## Problem
Predict next year's rainfall and the highest daily rainfall for each month, so planners can prepare for wet and dry periods.

## Dataset
- Source: National Environment Agency (NEA), Changi Climate Station, Singapore
- 462 monthly observations, 1982-01 to 2020-06, no missing values, duplicates or gaps
- Files: monthly total rainfall, monthly highest daily total, number of rain days
- Download: <https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1004-RainfallTS.zip> (the notebook downloads it automatically; data is not stored in this repo)

## Approach
1. Data checks (missing values, duplicates, continuity) and merge of the three files
2. EDA: seasonality, yearly totals, decomposition, ADF stationarity test, ACF/PACF
3. Four models compared: Seasonal naive, Monthly average, Holt-Winters, SARIMA (AIC grid search)
4. **8-year rolling-origin validation** (96 forecast months) for a fair comparison
5. 12-month forecast with 80% intervals; final models saved and reloaded (forecasts match)

## Results (rolling-origin validation, 96 months)
| Target | Best model | MAE (mm) | RMSE (mm) |
|---|---|---:|---:|
| Highest daily rainfall | SARIMA(0,0,2)x(0,0,1,12) | 20.37 | 24.81 |
| Monthly total rainfall | Monthly average | 66.73 | 83.44 |

- Next 12 months (2020-07 to 2021-06): about **2,118 mm** total, close to the historical average year (2,115 mm)
- Wettest: November to January (peak December 2020). Driest: February 2021
- For monthly totals, simple seasonal averages beat SARIMA, so complex models are not always better

## Limitations
- Rainfall is mostly seasonal plus random variation, so single months and extreme events are hard to predict
- One station only, no external drivers such as ENSO
- Intervals are empirical (from pooled validation errors), not statistically calibrated
- The target is a monthly maximum statistic, not a true daily forecast

## How to run
```bash
pip install -r requirements.txt
jupyter notebook PRAICP-1004_Rainfall_Time_Series_Forecasting.ipynb
```
Run all cells top to bottom. Needs internet for the dataset download.

## Tech stack
Python, pandas, NumPy, statsmodels, scikit-learn, matplotlib, seaborn
