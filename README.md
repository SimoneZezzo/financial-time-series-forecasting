# Financial Time Series Analysis & Forecasting

An academic project combining statistical analysis, financial risk modeling, portfolio optimization, and deep learning-based forecasting in Python.

Developed for the **Business Intelligence for Financial Services** course at the University of Milano-Bicocca (June 2026).

[Notebook](notebooks/financial_analysis.ipynb) · [Academic report (Italian)](reports/project_report.pdf) · [All figures](assets/figures/)

## Dataset and methodology

Ten years of historical market data (March 2016–March 2026), obtained from Yahoo Finance, covering six equities across three sectors:

| Sector | Tickers |
| --- | --- |
| Financials | JPM, GS |
| Technology | MSFT, NVDA |
| Automotive | TSLA, F |

The notebook uses adjusted closing prices, daily and monthly returns, statistical diagnostics, factor models, chronological splits, and historical and simulated strategy comparisons.

## Selected results

### 1. Exploratory data analysis

Descriptive statistics, simple and logarithmic returns, hypothesis tests, distribution diagnostics, covariance matrices and 12-month rolling Pearson correlations.

![Rolling 12-month correlations for three pairs of equities](assets/figures/05-rolling-correlations.png)

Full-period monthly return correlations were **0.838** (JPM–GS), **0.629** (MSFT–NVDA) and **0.282** (TSLA–F). The rolling estimates illustrate how dependence changes over time.

### 2. Risk modeling and dynamic allocation

CAPM and Fama–French three-factor regressions, GARCH(1,1) volatility modeling and 5,000 simulated price paths per asset. Constant Proportion Portfolio Insurance (CPPI) is compared with buy-and-hold using return, volatility, Sharpe ratio, VaR and CVaR.

![CAPM regressions for six equities](assets/figures/07-capm-regressions.png)

The fitted CAPM betas range from 1.06 (JPM) to 2.36 (NVDA) in the saved analysis. The three-factor model achieved a higher in-sample R² for all six equities; this does not establish improved predictive performance.

![CPPI sensitivity to multiplier and floor assumptions](assets/figures/10-cppi-sensitivity.png)

Five CPPI configurations illustrate the modeled trade-off between expected return and downside risk. The baseline uses a multiplier of 3 and an initial floor of 85% of capital. Simulated outcomes are conditional on model assumptions, not guaranteed returns or capital protection.

### 3. Portfolio optimization

Mean–variance analysis uses constrained numerical optimization (SciPy SLSQP) and 100,000 randomly sampled long-only portfolios. Historical mean returns and CAPM-derived expected returns are compared with an equally weighted allocation.

![Sampled mean-variance portfolios using historical expected returns](assets/figures/11-mean-variance.png)

The plot shows the sampled risk–return opportunity set, highlighting maximum-Sharpe and minimum-volatility candidates. The original notebook also contains a comparison over the final 12 months; the CAPM estimates use end-of-period information, and ticker ordering must be aligned before interpreting the portfolio weights or treating this comparison as a valid out-of-sample backtest.

### 4. LSTM forecasting

A shared PyTorch LSTM predicts the next month's adjusted closing price for each of the six equities.

- **Training:** April 2016–March 2025 (108 months).
- **Evaluation:** April 2025–March 2026 (12 months).
- **Preprocessing:** per-asset MinMaxScaler fitted on training data only.
- **Baseline architecture:** 2 LSTM layers, 64 hidden units, 12-month input window, Adam and MSE loss.
- **Protocol:** rolling one-step-ahead forecasts, updating the input window with the observed price after each prediction.

![LSTM predictions versus observed monthly prices](assets/figures/14-lstm-predictions.png)

Baseline forecast errors from the saved notebook:

| Ticker | MAE (USD) | RMSE (USD) | MAPE |
| --- | ---: | ---: | ---: |
| JPM | 34.93 | 36.10 | 12.01% |
| GS | 115.04 | 122.03 | 14.99% |
| MSFT | 49.80 | 58.33 | 10.33% |
| NVDA | 28.65 | 31.20 | 16.69% |
| TSLA | 44.13 | 56.81 | 11.21% |
| F | 0.93 | 1.05 | 7.96% |

![Mean MAPE across seven LSTM configurations](assets/figures/15-lstm-hyperparameters.png)

The smaller configuration (32 hidden units, one layer) achieved a mean MAPE of **9.13%**, compared with **12.20%** for the baseline LSTM. These seven configurations were evaluated on the same 12-month period, so the comparison is exploratory rather than an independent estimate of generalization.

### 5. Trading strategies

A 20-day/120-day simple moving average crossover is compared with buy-and-hold, including a 0.2% transaction-cost assumption per position change and an extension that filters exposure when VIX is at least 25.

![SMA crossover compared with buy-and-hold, with and without transaction costs](assets/figures/16-sma-backtest.png)

The saved backtests illustrate the trade-off between market exposure and cumulative returns. Buy-and-hold finished ahead of the crossover strategies for these six equities over the observed period.

## Limitations

- Six retrospectively selected stocks and a single historical period limit generalizability.
- LSTM hyperparameters are compared on the evaluation period, without a separate untouched final test or a naive persistence benchmark.
- The portfolio section requires consistent ticker ordering and estimation of all inputs using only information available before the backtest cutoff.
- Historical and simulated strategy outcomes depend on assumptions and do not establish future performance.

## Getting started

```bash
git clone https://github.com/SimoneZezzo/financial-time-series-forecasting.git
cd financial-time-series-forecasting
python -m venv .venv
```

Activate the virtual environment, then run:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Open [notebooks/financial_analysis.ipynb](notebooks/financial_analysis.ipynb) and execute the cells in order. Internet access is required for downloading the data. Saved outputs and figures are from the committed notebook; a fresh run may differ as data sources and software versions change.

## Technologies

Python, NumPy, pandas, Matplotlib, Seaborn, SciPy, statsmodels, ARCH, PyTorch, scikit-learn, yfinance.

## Documentation

The complete [academic report (Italian)](reports/project_report.pdf) and [notebook](notebooks/financial_analysis.ipynb) provide the detailed methodology and outputs. The [figure gallery](assets/figures/) contains all 17 plots extracted directly from the saved notebook outputs.

This repository is an academic study, not investment advice.
