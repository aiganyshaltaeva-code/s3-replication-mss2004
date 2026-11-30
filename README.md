# Replication: Miguel, Satyanath & Sergenti (2004)

*Economic Shocks and Civil Conflict: An Instrumental Variables Approach*,
Journal of Political Economy 112(4), 725–753. DOI: 10.1086/421174

Empirical Methods (UZH, HS 2026), Problem Set 3.

## Data
- `mss_repdata.dta`: authors' replication data (743 country-years,
  41 Sub-Saharan African countries, 1981–1999).
  Source: Harvard Dataverse, https://doi.org/10.7910/DVN/27324 (accessed 29.11.2026).
- The raw data are never modified; all variables are built in `01_data_prep.R`.
- The authors' original code and documentation are not included; see the Dataverse link above.

## Software
R 4.6 (tested with R 4.3.3 and R 4.4.2 as well). Packages: `haven`, `AER`, `sandwich`, `lmtest`
(installed automatically by the master script if missing).

## How to run
1. Open
