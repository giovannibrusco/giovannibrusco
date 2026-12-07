# Giovanni Brusco

**MSc Finance (110/110 cum laude), Università Cattolica del Sacro Cuore, Milan | Derivatives, Volatility & Python**

I study how trading strategies behave once real-world frictions are priced in: execution costs, fill assumptions, margin and data quality. Most of my projects start from a published or personal strategy and end with one question: which assumption is actually carrying the result?

Interests: options and implied volatility, futures, execution and market microstructure, robust backtesting.

## Selected projects

### [Can day trading be profitable? QQQ opening range breakout](https://github.com/giovannibrusco/zarattini-2023-orb-qqq)

Replication of Zarattini & Aziz (2023), followed by an execution stress test. The paper's $138,639 backtest profit falls to $4,860 with 2¢ per share of slippage; break-even is about 2.2¢, against a spread of roughly 1¢. An NQ futures confirmation filter carries real information (t = 2.05, against 1.27 for a placebo), but 76% of the filtered profit comes from 2022 alone.

### [Beat the market? Intraday momentum on SPY and ES](https://github.com/giovannibrusco/zarattini-2024-momentum-spy)

Replication of Zarattini, Aziz & Barbon (2024) on SPY, cross-validated on ES futures from a second data vendor (return correlation 0.97). Sharpe 1.11 with near-zero market beta. Optimisation does not improve it: with protocols frozen before any result and a Deflated Sharpe Ratio correction, the best of 27 variants is the paper's own setup, and quarterly walk-forward reselection cuts Sharpe from 0.92 to 0.57.

### [What moves a backtest: NQ opening range breakout](https://github.com/giovannibrusco/nq-intraday-breakout)

Ten years of one-minute Nasdaq-100 futures data. With realistic stop fills the strategy runs at Sharpe 1.00 with a 16.7% max drawdown, against 35.1% for QQQ buy & hold. Eleven convention corrections together move net PnL by 5.8%, while a single fill convention moves it by 20.2%. Even the benchmark shifts with the time grid alone (QQQ Sharpe 0.64 vs 0.77), so the audit reports which assumption carries each number.

### [Bitcoin volatility risk premium (MSc thesis)](https://github.com/giovannibrusco/btc-vrp-strategy)

A systematic short-volatility strategy on Deribit BTC options, delta-hedged with futures. Implied volatility exceeded realized on 74% of days (+6.2 vol points on average). An October 2026 audit of my own backtest found two biases: corrected, in-sample Sharpe falls from 1.75 to 0.83 (p = 0.12, not significant), out-of-sample is 2.16 on only 9 trades, and the SPY cross-asset check gives 0.79. Published as a research and engineering exercise, with the errata in the repo.

## Toolkit

Python (pandas, NumPy, SciPy, statsmodels), pytest and GitHub Actions, Jupyter. Market data through the Interactive Brokers, Alpaca and Deribit APIs.

## Background

- **MSc in Finance**, Università Cattolica del Sacro Cuore, Milan: 110/110 cum laude, GPA 30/30. Coursework in Derivatives, Advanced Derivatives, Econometrics and Quantitative Methods for Finance
- **Exchange semester**, Butler University, Indianapolis: GPA 4.0/4.0
- **BSc in Business Administration**, Ca' Foscari University of Venice: thesis on market inefficiencies using Python-based regression analysis

## Contact

[LinkedIn](https://www.linkedin.com/in/giovannibrusco) · [Email](mailto:giovanni.brusco@icloud.com)
