# Data

The raw dataset (`LGD_STAGE.xlsx`, ~409,000 credit accounts, 2015–2021) is **not included in this
repository**. It comes from a real banking portfolio and contains exposure and recovery amounts that
are confidential, so it is excluded via `.gitignore` rather than published.

To reproduce the notebook, place a file named `LGD_STAGE.xlsx` in this folder with the following schema
(one row per account):

| Column pattern | Description |
|---|---|
| `NUM_COMPTE` | Unique account identifier |
| `Classe risque en <year>` (2015–2021) | Risk class for that year; a value `> 1` marks a default |
| `Total eng au 31/12/<year>` (2015–2021) | Total exposure (engagement) outstanding at year-end |
| `SECTEUR <year>` (2015–2021) | Economic sector code for that year |
| `Total recouvrement` | Cumulative amount recovered after default |

If you're adapting this project to a different portfolio, keep the same column naming convention (or
adjust the `YEARS`, `risk_cols`, `eng_cols`, `sector_cols` variables at the top of the notebook) and the
rest of the pipeline will run unchanged.
