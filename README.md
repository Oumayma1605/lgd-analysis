# Loss Given Default (LGD) Analysis — Retail vs. Corporate Portfolios

Estimating how much a bank actually loses when a loan defaults, and how that differs between retail and corporate borrowers, using a real portfolio of 409,004 credit accounts tracked from 2015 to 2021.

## Business context

**Loss Given Default (LGD)** is one of the three core risk parameters — alongside PD (Probability of Default) and EAD (Exposure at Default) — used under the Basel II/III Internal Ratings-Based (IRB) framework to compute regulatory capital requirements for credit risk. It represents the share of an exposure a bank expects to lose once a borrower defaults, after accounting for whatever is recovered through collateral, guarantees, or collection.

```
LGD = 1 − Recovery Rate = 1 − (Total Recovered Amount / Exposure at Default)
```

A bank that underestimates LGD understates its expected losses and, in turn, its required capital buffer — which is why LGD estimation is one of the most closely scrutinized components of internal credit risk models by regulators (EBA, ECB, national supervisors).

## What this project does

Starting from raw, year-by-year account data, the notebook:

1. **Detects the default year** for each account (first year its risk class exceeds 1), rewritten as a vectorized NumPy operation instead of a slow row-by-row loop.
2. **Pulls exposure and sector at the moment of default** for each account, since the relevant year differs per account.
3. **Fixes a data-quality issue** in the sector labels (inconsistent capitalization of `PARTICULIERS`) that was silently misclassifying retail accounts as corporate.
4. **Explores the defaulted population**: segment mix, exposure distribution, and recovery patterns.
5. **Computes exposure-weighted LGD** by segment and by year — the correct way to aggregate recovery rates, rather than averaging individual account ratios.
6. **Tests whether the Retail/Corporate gap is statistically significant** at the account level with a Mann-Whitney U test (chosen over a t-test because recovery rates are heavily skewed).
7. **Adds a predictive layer**: frames "will this account end in a total write-off?" as a binary classification problem (Random Forest), the way IRB-compliant LGD models typically extend beyond simple averages.

## Key findings

- **8% of the portfolio** (32,559 of 409,004 accounts) defaulted at least once over the period, concentrated in 2015 and 2018.
- **Retail defaults dominate by count (~77%)**, but **Corporate exposures are an order of magnitude larger** on average.
- **Portfolio-level LGD is materially higher for Retail (~78%) than Corporate (~63%)** — but at the individual-account level, the *typical* defaulted account recovers nothing in both segments (median recovery rate = 0%). The aggregate gap is driven by the tails, not the typical account — an important nuance for anyone deriving segment-level LGD assumptions from this data.
- **76% of defaulted accounts end in a total write-off**, and the account-level LGD distribution is strongly bimodal around 0% and 100%.
- **Retail LGD worsens over time**, approaching 93% by 2021, while Corporate LGD stays comparatively range-bound.
- Exposure size, default year and segment alone already give meaningful predictive signal (ROC-AUC ≈ 0.71) for total write-offs.

Full methodology, charts, and commentary are in [`LGD_Analysis.ipynb`](LGD_Analysis.ipynb).

## Limitations

- Recovery amounts are treated as final; recoveries on the most recent defaults (2021) may still be in progress, which would inflate apparent LGD for that year.
- The "Corporate" segment aggregates sub-sectors with likely different recovery profiles — a natural next step given the granular sector codes already present in the raw data.
- No discounting is applied to recoveries received over multiple years, which the Basel framework typically requires.
- The classification model is illustrative, not production-ready: no hyperparameter tuning, out-of-time validation, or business sign-off.

## Tech stack

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · SciPy · Jupyter

## Project structure

```
lgd-analysis/
├── LGD_Analysis.ipynb   # full analysis: data prep, EDA, LGD calculation, stats test, ML layer
├── requirements.txt
├── LICENSE
└── README.md
```

## Getting started

```bash
git clone https://github.com/Oumayma1605/lgd-analysis.git
cd lgd-analysis
pip install -r requirements.txt
jupyter notebook LGD_Analysis.ipynb
```

## Data

The raw dataset (`LGD_STAGE.xlsx`, ~409,000 credit accounts, 2015–2021) is **not included in this repository**. It comes from a real banking portfolio and contains exposure and recovery amounts that are confidential, so it is excluded via `.gitignore` rather than published.

To reproduce the notebook, place a file named `LGD_STAGE.xlsx` in this folder with the following schema (one row per account):

| Column pattern | Description |
| --- | --- |
| `NUM_COMPTE` | Unique account identifier |
| `Classe risque en <year>` (2015–2021) | Risk class for that year; a value `> 1` marks a default |
| `Total eng au 31/12/<year>` (2015–2021) | Total exposure (engagement) outstanding at year-end |
| `SECTEUR <year>` (2015–2021) | Economic sector code for that year |
| `Total recouvrement` | Cumulative amount recovered after default |

If you're adapting this project to a different portfolio, keep the same column naming convention (or adjust the `YEARS`, `risk_cols`, `eng_cols`, `sector_cols` variables at the top of the notebook) and the rest of the pipeline will run unchanged.

## License

Distributed under the terms of the [MIT license](LICENSE).
