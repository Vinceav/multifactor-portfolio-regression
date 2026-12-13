# Multifactor Portfolio Regression

Multifactor regression analysis of US equity ETFs, the 25 Fama-French size/value portfolios, and 15 actively managed mutual funds, testing how much of their returns the CAPM, FF3, and FF5 models explain.

## Overview

| Part | Question | Data |
|------|----------|------|
| 1. ETF baseline | How well do the models fit broad market ETFs (SPY, VTI, RSP, IWM)? | Feb 2004 to Dec 2024 |
| 2. 25 size/value portfolios | Do the added factors explain returns beyond market beta? | Jan 2004 to Dec 2024 |
| 3. Out-of-sample check | Are factor loadings stable over time? | Estimated 2004-2014, tested 2015-2024 |
| 4. Active funds | How much of active fund returns is factor exposure versus alpha? | 15 active funds, SPY as control |

All regressions use Newey-West standard errors (3 lags). Regression diagnostics cover heteroskedasticity, serial correlation, multicollinearity, and normality.

## Takeaways

- **ETFs:** FF5 explains 99.7% of SPY's monthly excess return variance, almost entirely through market beta (0.994). This is largely by construction, since the market factor closely resembles the fund itself.
- **25 portfolios:** Mean adjusted R² rises from 0.77 (CAPM) to 0.93 (FF3 and FF5). FF5 cuts mean absolute alpha from 2.14% to 1.08% a year, but a few cells are still off by about 3% a year (small/growth, big/4, and the small/value and big/value corners), so the model does not fully price the grid.
- **Out-of-sample:** Loadings are reasonably stable. Mean out-of-sample R² on the 25 portfolios is 0.71 (CAPM), 0.90 (FF3), and 0.91 (FF5).
- **Active funds:** 4 of 15 funds have statistically significant positive alphas (FDGRX, PRNHX, FCNTX, FBGRX). They cluster in growth-tilted funds with shared exposures, so they are not independent evidence of skill and might reflect an omitted factor such as momentum.

## Limitations

- Parts of the fit are built in: SMB and HML are built by ranking stocks on size and book-to-market, the same characteristics used to form the 25 portfolios.
- Some alphas are probably noise (4 of 25 FF5 alphas are significant versus about 1 expected by chance), and no joint test was run.
- Residuals show fat tails, so significance tests are approximate.
- The fund sample has survivorship bias, which biases alphas upward.

## Data sources

- Fama-French factors and portfolios: [Ken French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
- ETF and fund prices: Yahoo Finance via `yfinance`

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Multifactor_Portfolio_Regression.ipynb
```
