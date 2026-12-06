# Equity Beta Using OLS Regression

Estimates the market beta of five FTSE 100 stocks against the FTSE index from monthly price data, using three equivalent approaches.

Stocks: AstraZeneca (AZN), Rolls-Royce (RR), Tesco (TSCO), Vodafone (VOD), NatWest Group (NWG).

## Methods

All three are run in [Beta calculations.ipynb](Beta%20calculations.ipynb) on simple monthly returns (`pct_change`).

1. **Covariance ratio**: βᵢ = Cov(Rᵢ, Rₘ) / Var(Rₘ)
2. **Single index model (OLS)**: Rᵢₜ = αᵢ + βᵢ·Rₘₜ + εᵢₜ
3. **Excess returns (CAPM form, OLS)**: (Rᵢ − r_f)ₜ = αᵢ + βᵢ(Rₘ − r_f)ₜ + εᵢₜ, with the annualised `rf` column converted to monthly (`rf / 1200`).

## Sample periods

- **Sample 1**: Dec 1993 to Feb 2020 (pre-COVID). The results below use this sample.
- **Sample 2**: Nov 2021 onwards (prepared in the notebook as `ret2`).

## Results (Sample 1)

| Stock | β (covariance / OLS) | β (excess returns) |
|-------|---------------------:|-------------------:|
| AZN   | 0.5449 | 0.5451 |
| RR    | 1.2669 | 1.2652 |
| TSCO  | 0.7033 | 0.6943 |
| VOD   | 0.8647 | 0.8566 |
| NWG   | 1.5825 | 1.5730 |

The covariance ratio and the plain OLS slope give identical betas, as expected. Using excess returns changes them only slightly, because the risk-free rate varies little relative to equity returns.

## Data

The notebook reads an Excel file that is **not included** in this repository:

```
~/Desktop/Bayes Quant/Asset Pricing & Derivatives/Coursework_data_python.xlsx
```

Expected columns: `Date`, `AZN`, `RR`, `TSCO`, `VOD`, `NWG`, `rf` (annualised %, e.g. `5.10`), `FTSE`, at monthly frequency. To run it elsewhere, update the path in the first cell.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook "Beta calculations.ipynb"
```
