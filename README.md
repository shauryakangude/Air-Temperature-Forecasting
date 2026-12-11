# Air Temperature Forecasting

Forecasting the monthly mean surface air temperature at the Changi Climate Station (Singapore) with baselines, exponential smoothing, SARIMA and regression models.

## Data
462 monthly values from January 1982 to June 2020, in °C (published by the National Environment Agency of Singapore). The data file is not included in this repository. The notebook reads it from a zip file on Google Drive.

## What the notebook does
- Checks and explores the series (seasonality, trend, autocorrelation, unusual months).
- Splits the data by time: 438 training months and 24 test months.
- Compares 14 models with rolling-origin validation (25 origins, 12-month horizon, MAE as the headline metric).
- Checks the finalists on an earlier period (37 origins) and scores the test months once.
- Forecasts July 2020 to June 2021 with an 80% band.
- Includes a Data Analysis report, a Model Comparison report and a Challenges report.

## Results
- Final model: SARIMA(1,0,1)(0,1,1,12), selected by a rule fixed before the test.
- Validation MAE 0.360 °C, against 0.402 °C for the best simple baseline.
- Test MAE 0.543 °C. This did not beat seasonal naive (0.533 °C), and an ETS model scored better (0.459 °C). All models forecast too low in the test period.
- The 80% bands are probably too narrow (50% coverage in the 24-month holdout).

## Files
- `PRAICP_1003_AirTempTS.ipynb`: the full notebook with outputs.

## How to run
Open the notebook in Google Colab, put the dataset zip in Google Drive, and set `DRIVE_ZIP` in the loading cell to its path. Then run the cells in order. The notebook uses pandas, scikit-learn, statsmodels, LightGBM and XGBoost.
