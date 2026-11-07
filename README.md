
# Financial Time Series Analysis & Forecasting

Quantitative financial analysis, risk modeling, portfolio optimization and deep learning-based time series forecasting using Python and PyTorch.

## Overview

Academic project developed for the Business Intelligence for Financial Services course at the University of Milano-Bicocca.

The project analyzes historical financial data from March 2016 to March 2026 for six S&P 500 stocks.

## Technologies

- Python
- Pandas, NumPy, Matplotlib, Seaborn
- SciPy, Statsmodels, ARCH
- PyTorch, scikit-learn
- yfinance

## Main Features

### Exploratory Data Analysis
- Historical price and return analysis
- Descriptive statistics and statistical tests
- Correlation and covariance matrices
- Rolling correlation analysis

### Financial Modeling
- CAPM and Fama-French three-factor model
- GARCH volatility modeling
- Monte Carlo simulations
- Mean-variance portfolio optimization

### Deep Learning
- LSTM neural network implemented with PyTorch
- Time series preprocessing and sequence generation
- Chronological training and testing split
- Hyperparameter configuration comparison
- Evaluation using MAE, RMSE and MAPE

### Trading Strategies
- CPPI strategy and backtesting
- SMA crossover strategy
- VIX-based market filtering

## Dataset

Historical stock data is downloaded using yfinance.

Analyzed companies:
- JPMorgan Chase (JPM)
- Goldman Sachs (GS)
- Microsoft (MSFT)
- NVIDIA (NVDA)
- Tesla (TSLA)
- Ford (F)

## Getting Started

1. Clone the repository.
2. Install dependencies from `requirements.txt`.
3. Open `notebooks/financial_analysis.ipynb`.
4. Run the notebook cells in order.

Internet access may be required to download market data.

## Documentation

The full academic report is available in `reports/project_report.pdf` (Italian).

## Author

Computer Science undergraduate student at the University of Milano-Bicocca.

Academic project completed in June 2026.