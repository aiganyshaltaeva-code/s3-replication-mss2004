# Replication: Miguel, Satyanath & Sergenti (2004)

*Economic Shocks and Civil Conflict: An Instrumental Variables Approach*,
Journal of Political Economy 112(4), 725–753. DOI: 10.1086/421174

Empirical Methods (UZH, HS 2026), Problem Set 3.

## Data
- `data/raw/mss_repdata.dta`: authors' replication data (743 country-years,
  41 Sub-Saharan African countries, 1981–1999).
  Source: Harvard Dataverse, https://doi.org/10.7910/DVN/27324 (accessed 29.11.2026).
- The raw data are never modified; all variables are built in `code/01_data_prep.R`.
- `docs/authors_package/`: paper, appendices and the authors' original Stata do-file
  (for reference only, not used by our code).

## Software
R 4.6 (tested with R 4.3.3 as well). Packages: `haven`, `AER`, `sandwich`, `lmtest`
(installed automatically by the master script if missing). No random numbers are used,
so no seeds are needed.

## How to run
1. Open `MSS_Replication.Rproj` in RStudio (sets the working directory to this folder).
2. Run `code/00_master.R` (Source). Runtime: under one minute.

All paths are relative to the project root.

## Scripts (run in this order by `00_master.R`)
| Script | Content | Output |
|---|---|---|
| `01_data_prep.R` | load data, trend, log rainfall levels | – |
| `02_helpers.R` | clustered SEs (Stata small-sample correction), Wald/F tests, LIML, Cragg-Donald, Sanderson-Windmeijer F, LaTeX writer | – |
| `03_benchmark.R` | Table 2 col. 3 (first stage), Table 3 (reduced form), Table 4 cols. 4, 6, 7 | `tab_main_replication.tex` |
| `04_weak_iv.R` | first-stage F, Sanderson-Windmeijer F, Cragg-Donald F, Anderson-Rubin test, LIML | `tab_weak_iv.tex/.csv` |
| `05_ciccone.R` | Ciccone (2011): reduced form and IV with log rainfall levels, test b(t-1)+b(t-2)=0, Hansen J | `tab_extension_ciccone.tex`, `tab_ciccone_reducedform.tex`, `fig_coefplot_growth_lag.pdf` |
| `06_exclusion.R` | placebo (future rainfall), sensitivity of the IV estimate to a direct rainfall effect | `tab_exclusion_sensitivity.csv`, `fig_exclusion_sensitivity.pdf` |
| `07_appendix_table.R` | collects results reported only in the text (placebo, weak-IV diagnostics, sensitivity, Ciccone reduced form) | `tab_appendix_A1.tex` |

## Standard errors
Clustered by country (41 clusters), with Stata's correction G/(G-1)·(N-1)/(N-K) and
t(G-1) p-values. With this correction the benchmark SEs match the paper exactly.
