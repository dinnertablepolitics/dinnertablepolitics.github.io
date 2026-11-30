# Replication package: Cornelson (2026), "Politics at the Dinner Table"

This folder is our replication package for Problem Set 3 in Empirical Methods (UZH, HS 2026), by Julian Hasler, Lilly Schiemann and Yuhan Ye. In R, we replicate column 1 of Table 1 and Figures 1 and 2 (panels a to c) of

> Cornelson, K. (2026). Politics at the Dinner Table: Thanksgiving and Social Influences on
> Political Polarisation. *The Economic Journal*, 136(675), 1125–1139. https://doi.org/10.1093/ej/ueaf085

The folder also contains the robustness extension and the checks from the critical evaluation in our report. In the report itself, the combined-sample panels of both figures appear together as one two-panel figure. The PS4 website in the repository root uses the same numbers.

## The original replication package

We did not copy the author's Stata package into this repository. We took the raw data from it, and we read its `data_cleaning.do` and the table do-files so that we could translate the cleaning steps into R:

> Cornelson, K. (2025). Replication package for "Politics at the Dinner Table". Zenodo.
> https://doi.org/10.5281/zenodo.16962525 (CC BY 4.0)

## Data

The only data we use is `data/raw/data_raw.dta`, the raw survey file from that package (it is in `3-replication-package.zip`, folder `Data/`, license CC BY 4.0, downloaded November 23, 2026). We never change this file. All the cleaning happens in `code/01_clean.R`, which writes the analysis files to `data/derived/`.

## How to run it

You need R 4.3 or newer with `haven`, `data.table`, `fixest`, `ggplot2` and `jsonlite`. Then run this from inside `replication/`:

```
Rscript 00_master.R
```

The master script runs the scripts in `code/` in their numbered order, from 01 to 06. On a laptop this takes about two and a half minutes, most of it for the 50 tie-break seeds and the wild bootstrap. The run log, including `sessionInfo()`, ends up in `output/logs/master_log.txt`. The results in the report come from R 4.5.2 with data.table 1.18.6.1, fixest 0.14.2, haven 2.5.5, ggplot2 4.0.3 and jsonlite 2.0.0.

## Folder structure

```
replication/
├── 00_master.R          runs everything
├── code/                one script per step (see the tables below)
├── data/raw/            the author's raw survey file (input)
├── data/derived/        cleaned analysis files, written by 01_clean.R
└── output/
    ├── tables/          LaTeX tables for the report, plus the numbers as csv
    ├── figures/         figures (pdf), plus the estimates as csv
    └── logs/            run log
```

## Which script produces what

| In the report | Script | File |
|---|---|---|
| Table 1: main replication (paper vs. ours, tie rules) | `code/02_table1.R` | `output/tables/table1.tex` |
| Figure 1: event studies, combined sample (panels a and b) | `code/03_figures.R` | `output/figures/figure_combined.pdf` |
| Table 2: main result without the 2019 waves (critical evaluation) | `code/05_threats.R` | `output/tables/table_threats.tex` |
| Selective response check in Section 4.1 (numbers in the text) | `code/05_threats.R` | `output/tables/threats_selection.csv`, `threats_response_rates.csv` |
| Table 3: extension and robustness | `code/04_extension.R` | `output/tables/table_extension.tex` |
| Country panels of the paper's Figures 1 and 2 (referred to in the report) | `code/03_figures.R` | `output/figures/figure1.pdf`, `figure2.pdf` |
| Numbers on the PS4 website (not in the report) | `code/06_website_data.R` | `../assets/data/results.json`, `results.js` |

## All scripts

| File | What it does | Output |
|---|---|---|
| `00_master.R` | runs everything in order and sets `N_SEEDS` and `N_BOOT` | `output/logs/master_log.txt` |
| `code/00_functions.R` | variable construction, regression helpers, LaTeX formatting, wild cluster bootstrap | – |
| `code/01_clean.R` | our R version of the author's `data_cleaning.do` (only the variables we need), including the k-nearest-neighbor opinion index | `data/derived/data_clean_random.csv`, `data_clean_missing.csv` |
| `code/02_table1.R` | column 1 of Table 1: the paper's estimates next to ours under two tie rules and over 50 random seeds, plus all 8 columns of the paper's Table 1 for comparison | `output/tables/table1.tex`, `table1_seeds.csv`, `table1_all_columns.csv` |
| `code/03_figures.R` | the event-study figures (paper Figures 1 and 2, panels a to c) and the combined figure for the report | `output/figures/figure1.pdf`, `figure2.pdf`, `figure_combined.pdf` (and the estimates as csv) |
| `code/04_extension.R` | the extension: simple index, dropping low-quality answers, placebo week, and country × week clustering with a wild cluster bootstrap | `output/tables/table_extension.tex`, `extension_results.csv` |
| `code/05_threats.R` | checks for the critical evaluation: Table 1 column 1 without the 2019 waves, and response behavior in the Thanksgiving week on a person × week grid | `output/tables/table_threats.tex`, `threats_*.csv` |

## Where our code differs from the original

The opinion index classifies each answer pattern with Stata's `discrim knn` (k = 5). Sometimes two classes get the same number of neighbor votes, and then the prediction is a tie. We break these ties at random with a fixed seed (`seed = 1`, column 2 of our Table 1), and we also show what happens if ties are set to missing, which is Stata's documented default (column 3). Neither rule gives exactly the author's numbers, so column 4 reports the range over 50 seeds. All sample sizes match the paper exactly.

Standard errors are clustered the same way as in the do-files, and the default small-sample correction in fixest matches the one in `reghdfe`.

We wrote the wild cluster bootstrap ourselves in `code/00_functions.R` so the package needs one dependency less. It is the restricted version with Rademacher weights and 9,999 draws (seed 20261130), and it resamples the 66 country × survey-week clusters, 11 of which contain Thanksgiving weeks.
