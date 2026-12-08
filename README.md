# Comparative Study of Price Forecasting Across Assets with Different Volatilities

**Machine Learning Final Project · Fall 2026 · Wright State University**

**Project status:** Completed

## What did we investigate?

Our goal was to predict the next trading day's closing price and understand how different forecasting approaches perform across assets with different levels of historical volatility.

We examined whether more complex models provide better predictions, how consistently the models perform under changing market conditions, and whether their improvements over a simple baseline are meaningful.

Volatility was considered a characteristic of the assets rather than the primary prediction target.

## Datasets

| Asset | Ticker | Annualized Historical Volatility |
|---|---|---:|
| SPDR S&P 500 ETF Trust | SPY | 18.01% |
| Amazon | AMZN | 33.17% |
| Tesla | TSLA | 59.59% |

These assets were selected to represent relatively low, moderate, and high volatility within our historical sample.

The historical data was obtained from Nasdaq and contained 2,512 daily trading observations per asset, covering October 13, 2016, to October 12, 2026.

The available attributes were Date, Close/Last, Volume, Open, High, and Low.

During preprocessing, we converted numerical attributes, sorted observations chronologically, and checked for missing values and duplicates. No duplicate dates were found, but one missing volume entry was identified in SPY.

Annualized volatility was calculated using the standard deviation of daily percentage returns multiplied by the square root of 252.

## Models and Team Responsibilities

| Team Member | Starting Asset | Model |
|---|---|---|
| Sanathan Goud Pantula | SPY | ARIMA |
| Vivek Chinthakindi | AMZN | LSTM |
| Sai Sampan Patrudu Lanka | TSLA | GRU |

Each model was initially developed on its assigned asset and later extended to the remaining two assets.

An ARIMA–LSTM hybrid was also developed by Sampan to investigate whether historical ARIMA prediction errors could improve neural network predictions.

In total, twelve asset-specific model configurations were developed and evaluated.

## Evaluation Approach

- **Target:** Next trading day's closing price.
- **Baseline:** Naive persistence (previous day's closing price).
- **Data split:** Approximately 70% training, 10% validation, and 20% testing in chronological order.
- **Error metrics:** MAE, RMSE, and MAPE.
- **Relative performance:** MAE skill against naive persistence.

Predictions were matched by date across all four forecasting approaches to ensure a fair comparison within each asset.

Apart from overall forecasting accuracy, we examined:

- Validation and test performance
- Forecasting consistency over time
- Model complexity
- Performance under different volatility conditions
- Feature and model component contributions
- Prediction direction and error behavior
- Common forecasting failures

## What did we discover?

### Overall Performance

GRU achieved the lowest MAE for SPY, while the ARIMA–LSTM hybrid performed best for Amazon. None of the developed models outperformed naive persistence for Tesla.

### Reliability of Forecasting Improvements

Eleven configurations outperformed the baseline during validation, but only four did so during testing. The largest test improvement was approximately 0.51%.

Greater model complexity did not consistently provide better predictions.

### Effect of Volatility

Percentage errors were generally higher for assets with greater volatility. However, performance relative to the baseline did not follow the same pattern across all models and assets.

### Shared Prediction Failures

Despite their different architectures, the models shared approximately 59–72% of their worst-error dates. Their predictions also differed in terms of price direction and tendency to overestimate or underestimate closing prices.

These findings suggest that forecasting accuracy alone may not be sufficient to determine the suitability of a model.

## Tools and Libraries

- Python
- Jupyter Notebook
- NumPy and Pandas
- Statsmodels
- TensorFlow/Keras
- PyTorch
- Scikit-learn
- Matplotlib

## Project Progress

- [x] Dataset selection and exploratory data analysis
- [x] Data preprocessing and volatility analysis
- [x] ARIMA development across all three assets
- [x] LSTM development across all three assets
- [x] GRU development across all three assets
- [x] ARIMA–LSTM hybrid development
- [x] Comparative evaluation and analysis
- [x] Research findings and documentation
- [x] Final report preparation

## Data Source

Historical market data was obtained from [Nasdaq Historical Quotes](https://www.nasdaq.com/).

Original market data remains subject to the provider's applicable terms and conditions.

---

*Educational research project. Not financial or investment advice.*
