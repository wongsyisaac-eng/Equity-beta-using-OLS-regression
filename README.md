# Equity Beta Using OLS Regression

Estimates the market beta of five FTSE 100 stocks against the FTSE index from monthly price data, using three equivalent approaches.

Stocks: AstraZeneca (AZN), Rolls-Royce (RR), Tesco (TSCO), Vodafone (VOD), NatWest Group (NWG). (1993/12 - 2026/10)

## Methods


1. **Covariance ratio**: βᵢ = Cov(Rᵢ, Rₘ) / Var(Rₘ)
2. **Single index model (OLS)**: Rᵢₜ = αᵢ + βᵢ·Rₘₜ + εᵢₜ
3. **Excess returns (CAPM form, OLS)**: (Rᵢ − r_f)ₜ = αᵢ + βᵢ(Rₘ − r_f)ₜ + εᵢₜ, with the annualised `rf` column converted to monthly (`rf / 1200`).


