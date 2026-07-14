# Bogota Residential Real Estate Investment Analysis

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-portfolio--ready-0F766E)
![Analysis](https://img.shields.io/badge/analysis-reproducible-164E63)

A decision-oriented analysis of **1,081 residential property listings** across **9 localities and 22 neighborhoods** in Bogota, Colombia. The project identifies attractive neighborhoods for income, appreciation-oriented, and balanced investor profiles while explicitly accounting for sample comparability and uncertainty.

> This is a market-screening framework based on asking-price listings. It is not an appraisal, return forecast, or investment recommendation.

![Investment ranking](assets/investment_ranking.png)

## Business question

Which selected neighborhoods offer the strongest investment profile based on acquisition price, rental income, price and rent per square meter, asset quality, and the reliability of the available evidence?

## Key findings

| Balanced rank | Neighborhood | Locality | Gross yield per m² | Balanced score | Reliability |
|---:|---|---|---:|---:|---:|
| 1 | Chicó | Chapinero | 8.99% | 77.1 | 66.3 |
| 2 | El Nogal | Chapinero | 8.55% | 70.6 | 47.7 |
| 3 | Normandía | Engativá | 8.23% | 67.0 | 61.8 |
| 4 | Mazurén | Suba | 8.14% | 63.8 | 60.2 |
| 5 | Modelia | Fontibón | 8.03% | 58.2 | 55.8 |

- **Chicó** leads the income and balanced profiles in the comparable-neighborhood universe.
- **Mazurén** leads the appreciation proxy, which combines affordability, rental-demand, and asset-quality signals.
- The leading neighborhoods remain **watchlist candidates**, not high-conviction recommendations, because reliability scores remain below the model's priority threshold.
- Bootstrap intervals show that apparent yield differences can overlap; property-level underwriting is required before capital allocation.

## Analytical approach

1. **Data quality:** standardized fields, corrected neighborhood labels, reviewed missingness and duplicates, and retained economically valid outliers.
2. **Feature engineering:** separated sale and rental markets; calculated price, rent, and administration cost per m²; aggregated robust neighborhood medians.
3. **Comparability controls:** evaluated sample size, built-area gap, age gap, and stratum consistency between sale and rental samples.
4. **Investment KPIs:** estimated gross yield, price-to-rent ratio, appreciation proxy, and profile-specific scores.
5. **Reliability adjustment:** separated market attractiveness from evidence quality through a documented confidence multiplier.
6. **Uncertainty:** used 1,000 stratified bootstrap resamples per comparable neighborhood to estimate 95% gross-yield intervals.
7. **Sensitivity analysis:** tested income, balanced, and growth scenarios and measured ranking stability with Spearman correlations.
8. **Validation:** enforced automated quality gates for uniqueness, positivity, missing scores, score bounds, arithmetic consistency, and bootstrap ordering.

## Repository structure

```text
.
├── Bogota Residential Real Estate Investment Analysis.ipynb
├── FACT_PROPERTIES.xlsx
├── README.md
├── requirements.txt
├── assets/
│   └── investment_ranking.png
└── outputs/
    ├── investment_ranking.csv
    ├── ranking_data_dictionary.csv
    └── ranking_sensitivity.csv
```

## Run locally

```bash
git clone <repository-url>
cd <repository-folder>
python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and open the notebook:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab "Bogota Residential Real Estate Investment Analysis.ipynb"
```

Run all cells from a clean kernel. The final section recreates the CSV files in `outputs/`.

## Model definitions

| Metric | Definition |
|---|---|
| Gross yield per m² | `12 × median rent per m² / median sale price per m²` |
| Price-to-rent years | Reciprocal of gross yield per m² |
| Appreciation proxy | 40% affordability + 40% rental demand + 20% asset quality |
| Balanced score | 55% income score + 45% appreciation proxy |
| Reliability score | 50% sample coverage + 30% area similarity + 20% age similarity |

Percentile scores are relative to the comparable neighborhoods in this dataset. The appreciation metric is a transparent proxy—not a price-growth forecast.

## Limitations

- Asking prices are not closed transactions.
- Sale and rental observations are not matched properties.
- Gross yield excludes vacancy, taxes, insurance, maintenance, financing, and transaction costs.
- A cross-sectional snapshot cannot measure realized appreciation.
- One portal and a selected neighborhood sample may not represent the full Bogota market.
- Bootstrap intervals capture sampling variation, not future market, legal, liquidity, or financing risk.

## Recommended next steps

- Add historical snapshots and closed-transaction benchmarks.
- Deduplicate listings across portals and geocode each property.
- Add transit, safety, education, amenities, new supply, and environmental-risk features.
- Estimate net operating income and leveraged cash flow under financing and vacancy scenarios.
- Build a matched-property or hedonic model to control for asset characteristics.
- Monitor coverage, feature drift, score drift, and ranking stability with each refresh.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, openpyxl, and JupyterLab.
