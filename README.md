# Value_at_Risk_and_Backtesting

VaR Backtesting on S&P500 — performing backtesting on the latest 1 year of S&P500 data, computing 10-day VaR using 21 days rolling standard deviation of daily returns (histocrical), comparing the 10-day VaR to 10 Day forward returns, identifying breaches, and plotting traffic-light zones using binomial percentiles.

EWMA Volatility — re-running the backtest using an EWMA variance forecast (λ = 0.72) and comparing adaptability across three methods: Rolling SD, EWMA, and Historical Simulation. 
