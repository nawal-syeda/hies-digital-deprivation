# Does Digital Connectivity Buffer Compound Deprivation? Evidence on Health Outcomes from Pakistan's PSLM/HIES 2024-25

Code companion to the paper of the same title by Syeda Nawal Fatima.

Does household digital connectivity moderate the relationship between compound
deprivation (WASH and food insecurity) and health outcomes (child immunisation,
maternal care, diarrhoea care-seeking, catastrophic health expenditure)?
Analysis of 30,123 households from PSLM/HIES 2024-25.

## Data

The microdata are not included and may not be redistributed. Request the
PSLM/HIES 2024-25 microdata from the Pakistan Bureau of Statistics
(https://www.pbs.gov.pk), then place:

- in `data/raw/`: `plist_roster.dta`, `sec_2ab.dta`, `sec_02c_ict.dta`,
  `Sec_03a_diarrhoea.dta`, `Sec_03b_immunisation.dta`, `Sec_04d_pre_post_natal.dta`,
  `s05m1_housingchr.dta`, `sec_05m2_watersanitation.dta`, `sec_05m4_fies.dta`,
  `sec_6a-consum-Exp.dta`, `sec_8a.dta`, `sec_9a.dta`, `sec_9b.dta`,
  `sec_10a_agrisheet.dta`, `sec_10b_livestock.dta`, `sec_11ab_nonagri.dta`,
  `sec 1b_emp&income.dta`, `weight.dta`
- in `docs/`: `Coding-HIES-2024-25.xls` (the PBS coding sheet)

## Setup

Requires [uv](https://docs.astral.sh/uv/). Python 3.12 and all dependencies are pinned.

    uv sync
    uv run jupyter lab

## Run order

Run the notebooks in `notebooks/` in order; each depends on the previous one.

| Notebook        | Reads                          | Writes                                                   |
|-----------------|--------------------------------|----------------------------------------------------------|
| `01_data`       | `data/raw/*.dta`, coding sheet | `data/interim/`, `data/processed/analytic.parquet`       |
| `02_eda`        | `analytic.parquet`             | `data/processed/analytic2.parquet`, `notebooks/figures/` |
| `03_tests`      | `analytic2.parquet`            | `data/processed/week3_results.csv`                       |
| `04_regression` | `analytic2.parquet`            | `notebooks/figures/`, `notebooks/tables/`                |

`02_eda` builds the analysis file used by `03_tests` and `04_regression`, so it cannot be skipped.

## Methods note

Regressions are weighted logistic GLMs (statsmodels) with survey weights
normalised to mean 1 (`var_weights`) and standard errors clustered by PSU (`prcode`).

## Acknowledgements

This work began as part of the DSS Internship 2026 at the Internet, Data & Society
Lab (IDSL), LUMS.

## License

Code: MIT (see `LICENSE`). The license does not cover PSLM/HIES data, which
remain subject to PBS terms.
