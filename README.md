# spx-tariff-shock-rnd
Breeden-Litzenberger RND & SABR tail-risk analysis on 1-minute SPX options during the April 2025 tariff shock.

Empirical derivatives module implementing **Breeden–Litzenberger risk-neutral density extraction** with **Hagan SABR ($\beta = 0.7$) wing extrapolation** across 1-minute SPX options and E-mini S&P 500 (ES) futures snapshots during the 1–10 April 2025 tariff shock.

## Notebook
- [`spx_breeden_litzenberger_rnd.ipynb`](./spx_breeden_litzenberger_rnd.ipynb) — Full object-oriented Python implementation (`Black76Engine`, `SABRModel`, `RNDEstimator`, `RNDVisualizer`) with saved summary tables and matplotlib figures.

## Key Findings
- **Crisis Left-Tail Expansion:** Left-tail crash probability $\mathbb{Q}(S_T \le 0.90F)$ jumped from **2.9%** (2 Apr pre-announcement) to **11.3%** (4 Apr China 34% retaliation) on the 16-Apr expiry, peaking at **20.3%** on the 15-May expiry at the 7 Apr overnight trough ($F = 4,833.2$).
- **Headline Credibility vs. Persistence:** Over the initial 15-minute reaction window, options compressed crash probability almost identically on the 7 Apr false pause rumor (**17.3% → 13.5%**) and the 9 Apr confirmed pause (**17.3% → 12.6%**), before reverting to **17.2%** on denial versus compressing further to **10.6%** by the 9 Apr close.
- **Strike-Floor Truncation Bias:** At the 7 Apr trough, **29.3%** of risk-neutral probability mass fell below the $K = 4,600$ quoted strike floor, demonstrating the sensitivity of deep-tail VaR estimates to parametric wing extrapolation.

## Tech Stack
`Python` · `NumPy` · `pandas` · `SciPy` (`brentq`, `least_squares`, `UnivariateSpline`, `trapezoid`) · `Matplotlib`

*Data Note: Raw 1-minute SPX/ES market data files are omitted due to licensing restrictions; all computed outputs and plots are preserved inline inside the notebook.*
