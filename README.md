Project Overview

This repository contains the complete analysis for the StrathPrime Equity Fund, a portfolio construction and optimisation project applying Modern Portfolio Theory (MPT), risk-return analysis, and stock-specific valuation. The objective was to design a diversified, long-only equity portfolio using S&P 500 constituents, optimise allocation using mean-variance modelling, and evaluate performance against a benchmark.

Methodology
1. Asset Selection

Selected 10 large-cap S&P 500 companies across sectors to reduce unsystematic risk.

Sectors included Technology, Healthcare, Consumer Staples, Energy, Financials, Telecommunications, and Retail.

Selection based on historical return stability, moderate volatility, and sector resilience.

2. Portfolio Optimisation

Used Excel Solver for mean-variance optimisation with no short-selling constraint.

Generated the efficient frontier to assess risk-return trade-offs.

Objective: maximise the Sharpe Ratio.

Optimal portfolio weighted heavily in Microsoft (49.2%), JPMorgan (29.3%), and Walmart (21.5%).

3. Performance and Risk Analysis

Calculated expected monthly return (2.93%), standard deviation (3.19%), and Sharpe Ratio (0.7798).

Compared portfolio metrics to the S&P 500 benchmark.

Conducted CAPM regressions to estimate Beta and R² values.

4. Company Valuation – Microsoft (MSFT)

Selected for its high portfolio weighting and industry position.

Calculated Value at Risk (VaR) at 95% confidence (~9.65% one-month).

Analysed business drivers including cloud computing, AI integration, and diversified revenue streams.

Key Findings

Portfolio outperformed the S&P 500 on a risk-adjusted basis.

High asset concentration boosted returns but limited diversification.

Microsoft delivered the highest risk-adjusted returns.

CAPM regression showed stronger explanatory power for the portfolio than the benchmark.

Repository Contents

Section_A_B.xlsm – Data, calculations, and optimisation models.

Section_C.pdf – Final portfolio report, valuation, and conclusions.

README.md – Documentation and overview.

Data Sources

Historical price data from Yahoo Finance.

S&P 500 benchmark from MarketWatch.

Company filings and annual reports.
