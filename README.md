# Portfolio-Risk-Analysis-Value-at-Risk-VaR-
📌 Project Overview

This project performs a comprehensive Value at Risk (VaR) analysis on a diversified equity portfolio using three industry-standard approaches:

Parametric (Variance–Covariance) VaR

Historical Simulation VaR

Monte Carlo Simulation VaR

The portfolio consists of major US tech stocks, and the analysis includes visualizations, method comparison, and time-horizon scaling of risk.

🎯 Objectives

Measure downside risk of a multi-asset portfolio

Compare different VaR methodologies

Visualize loss distributions and risk thresholds

Analyze VaR across 1-day, 10-day, and 21-day horizons

🛠 Tech Stack

Python

NumPy

Pandas

yFinance

Matplotlib

Seaborn

Quantitative Risk Modeling

📊 Portfolio Details

Assets: AAPL, MSFT, NVDA, TSLA, META, AMZN

Data Source: Yahoo Finance

Time Period: 2023 – 2025

Portfolio Value: $1,000,000

Portfolio Construction: Equal-weighted (average returns)

📐 Risk Methodologies Used
1️⃣ Parametric VaR (Variance–Covariance)

Assumes normally distributed returns

Uses portfolio mean and standard deviation

Z-scores:

95% → 1.65

99% → 2.33

𝑉
𝑎
𝑅
=
𝑉
(
−
𝜇
+
𝑧
𝜎
)
VaR=V(−μ+zσ)
2️⃣ Historical Simulation VaR

No distributional assumptions

Uses empirical return percentiles

95% VaR → 5th percentile

99% VaR → 1st percentile

3️⃣ Monte Carlo Simulation VaR

Generates 10,000 simulated returns

Based on estimated mean and volatility

VaR computed from simulated loss distribution
