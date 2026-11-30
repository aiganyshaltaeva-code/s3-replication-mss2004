# s3-replication-mss2004
# Replication of Miguel, Satyanath & Sergenti (2004)

Empirical Methods, UZH, HS26 – Problem Set 3

## Structure
- `ps3_part1.R` – replicates Tables 1–4 and Figures 1–2 of MSS (2004);
  writes LaTeX tables to `tables/` and figures to `figures/`
- `mss_repdata.dta` – data used (from the authors' replication package)
- `tables/`, `figures/` – output used in the report

## Data source
Original replication package (Harvard Dataverse):
https://doi.org/10.7910/DVN/27324

## How to run
1. Install packages: `install.packages(c("haven", "AER", "sandwich", "lmtest"))`
2. Set the working directory to this folder
3. Run `ps3_part1.R`

## Software
R 4.4.2; packages haven, AER, sandwich, lmtest
