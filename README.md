# UK Company Insolvency Analysis (2000–2026)

Analysis of 25 years of UK corporate insolvency data from the Insolvency Service, exploring structural trends, COVID-era distortions, and the post-pandemic surge in Creditors' Voluntary Liquidations.

## Questions explored

1. How have total insolvencies trended over 25 years?
2. Which insolvency type is driving the recent surge?
3. How does the insolvency *rate* (per 10,000 companies) compare to raw counts?
4. What was the real impact of COVID-19 government support measures?
5. Are we in a structural shift or a cyclical peak?

## Data

Monthly time-series published by the UK Insolvency Service via GOV.UK — England & Wales, Scotland, and Northern Ireland, January 2000 to January 2026.

- 313 monthly observations × 57 columns
- Covers compulsory liquidations, CVLs, administrations, CVAs, receiverships, and moratoriums
- Seasonally-adjusted and non-seasonally-adjusted series
- Insolvency rates per 10,000 active companies (E&W only)

## Setup

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn
jupyter notebook notebook.ipynb
```

## Structure

```
.
└── notebook.ipynb   # all analysis in a single self-contained notebook
```
