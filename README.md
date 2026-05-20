# Direct Lending Risk Engine

**End-to-End Credit Risk Framework for a $30.5B Synthetic Middle-Market Leveraged Loan Portfolio**

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Overview

I built an end-to-end credit risk engine for a $30.5B synthetic middle-market Direct Lending portfolio (125 facilities, 115 borrowers). The pipeline integrates portfolio construction, PD calibration, loan-level Greeks, sector correlation, Gaussian and Student-t copula Monte Carlo, stress testing, CECL accounting reserve, and a CDX HY partial hedge frontier — all in a single reproducible Python codebase.

## Headline Findings

| Question | Finding |
|---|---|
| Spread vs rate risk in floating-rate DL | **CS01 / DV01 ≈ 100×** — spread risk dominates |
| Copula choice impact on tail capital | Student-t df=5 VaR99 = **1.69× Gaussian** ($1.37B incremental capital) |
| Private credit reported vol | **2.9× understatement** vs LSTA mark-to-market (CDLI 4.6% vs LSTA 13.5%) |
| Hedging strategy | **25% CDX HY hedge** optimal: 1.09% NAV cost, 12% ES99 reduction in 2008-style stress |

## Key Results

- **Portfolio**: 125 facilities, 115 borrowers, $30.51B exposure, wavg spread 413 bp, avg maturity 5.9 years
- **1Y Expected Loss**: $460M (1.51% NAV)
- **VaR99 (Gaussian)**: $1.98B (6.49% NAV)
- **VaR99 (Student-t df=5)**: $3.35B (10.97% NAV)
- **2008 GFC stress ES99**: $8.59B (28.13% NAV)
- **CECL weighted reserve**: $2.32B (7.61% NAV, 5× of 1Y EL)

## Repository Structure
## Methodology Pipeline

1. **Portfolio Universe Construction** (Step 1): Dealscan filtering 216K → 125 facilities via 8-step waterfall
2. **Borrower Enrichment** (Step 2): Sector, spread-implied rating, covenant, LGD assignment
3. **PD Calibration** (Step 2.5): FISD cohort method on 85K issuer-years + Moody's 2.0× lev-loan adjustment + PAV monotonicity
4. **Loan-Level Greeks** (Step 3): CS01, DV01, spread/rate duration, convexity per facility
5. **Sector Correlation** (Step 4): HY bond return correlation → Basel-anchored asset correlation via affine rescaling (Spearman = 1.0 preservation)
6. **Gaussian Copula MC** (Step 5): 100K-path simulation with sector factor model
7. **Student-t Copula** (Step 6): Tail dependence via common chi-squared scale factor
8. **Stress Testing** (Step 7): 6 scenarios (2008 GFC, COVID, rate shock, energy, concentration)
9. **Volatility Smoothing** (Step 8): CDLI vs LSTA cross-sectional analysis
10. **CECL Lifetime ECL** (Step 9): FISD transition matrix + 60/30/10 macro scenario weighting (ASC 326)
11. **Hedging Frontier** (Step 10): CDX HY partial hedge with ρ uncertainty band (BSL 0.94 vs DL literature 0.65)

## Setup and Reproduction

```bash
# Clone the repository
git clone https://github.com/[your-username]/direct-lending-risk-engine.git
cd direct-lending-risk-engine

# Install dependencies
pip install -r requirements.txt

# Open the notebook
jupyter notebook notebooks/direct_lending_risk_engine.ipynb
```

**Note on data**: Raw input data (Dealscan facility data, FISD ratings/defaults) is proprietary and not included. The methodology, code logic, and aggregated results are fully reproducible given independent access to the same data sources.

All stochastic steps use `random_state=42` for full reproducibility.

## Limitations

I'm transparent about model limitations throughout:

- **Synthetic portfolio**: Built from Dealscan filtering, not actual fund holdings. Top-10 concentration (20.5%) is lower than typical BDC (30–40%).
- **Identifier mismatch**: Dealscan borrowers don't link to FISD issuers (private vs public universe). FISD used for *population-level* PD calibration only.
- **PD calibration**: 2.0× leveraged-loan adjustment is mid-range from Moody's literature (1.5–3.0×); choice is transparent.
- **Geltner AR(1)**: With N=21 annual observations, smoothing parameter is statistically unidentified. Cross-sectional vol gap (Section 9) is the strongest claim.
- **Hedge ρ uncertainty**: Measured 0.94 (BSL upper bound) vs literature 0.65 (DL estimate). Results shown under both assumptions.
- **Anchor date 2020-09-30**: Near-zero rate environment. Spread duration findings robust; DV01 magnitude environment-specific.

## Author

**Taeha Park**

This project was built independently as part of preparing for buy-side credit risk and Direct Lending roles (BlackRock RQA, Apollo, 26North, etc.). It demonstrates competency in quantitative credit modeling, Python-based portfolio analytics, and the full risk management workflow from data engineering through hedging strategy.

## License

MIT License — see [LICENSE](LICENSE) for details.
