# Climate Risk, Flood Insurance Losses, and Financial Vulnerability

### A Data-Driven Analysis of NFIP Claims (2010–2024)

**Author:** Astha Dahiya  
**Institution:** Columbia University  
**Course:** IEOR 4572 — Data Science Applications in Insurance and Banking

## Project Overview

This research investigates the relationship between flood hazards,
insurance losses, geographic exposure, and socioeconomic financial
vulnerability across the United States.

Using FEMA National Flood Insurance Program (NFIP) claims and
policy records, integrated with climate, economic, demographic,
and geospatial datasets, the project develops a comprehensive
framework combining statistical analysis, spatial statistics,
explainable machine learning, and financial risk modeling.

The study distinguishes between observed insured losses,
exposure-adjusted financial risk, and underlying socioeconomic
vulnerability.

## Research Scope

| Metric | Value |
|---|---:|
| Study period | 2010–2024 |
| Original FEMA claims records | 2,731,064 |
| Final analytical claims cohort | 960,544 |
| Integrated county-year observations | 45,042 |
| Primary analytical county-year observations | 37,650 |
| Number of research notebooks | 5 |

All inflation-adjusted financial values are expressed in
constant 2024 U.S. dollars.

## Research Objectives

- Examine historical flood insurance losses and extreme-loss patterns.
- Measure insurance exposure and exposure-adjusted loss costs.
- Identify geographic clusters of flood insurance risk.
- Investigate relationships between climate hazards, insurance
  participation, and socioeconomic vulnerability.
- Develop predictive models for insurance loss occurrence and severity.
- Interpret machine learning predictions using explainable AI.
- Evaluate catastrophe exposure, portfolio diversification,
  financial tail risk, and hypothetical reinsurance protection.

## Research Pipeline

| Notebook | Research Component |
|---|---|
| 01 | Data Quality and Preprocessing |
| 02 | Exploratory and Statistical Analysis |
| 03 | Climate and Geospatial Analysis |
| 04 | Predictive Modeling and Explainable Machine Learning |
| 05 | Financial Risk and Catastrophe Exposure |

### Notebook 01 — Data Quality and Preprocessing

- Missing-value assessment and duplicate detection
- Gross and net insurance payment validation
- Temporal and geographic standardization
- Analytical cohort construction

### Notebook 02 — Exploratory and Statistical Analysis

- Inflation-adjusted insurance losses
- Temporal and seasonal loss patterns
- Lorenz curves and Gini coefficients
- Empirical exceedance probabilities
- Nonparametric statistical tests
- Extreme-loss sensitivity analysis

### Notebook 03 — Climate and Geospatial Analysis

- Multi-source county-year data integration
- Policy-year exposure reconstruction
- Socioeconomic vulnerability indicators
- Geographic risk visualization
- Global Moran's I and local spatial autocorrelation
- Local Indicators of Spatial Association (LISA)
- Multiple-testing correction

### Notebook 04 — Predictive Modeling and Explainability

- Logistic Regression, Random Forest, and XGBoost
- Chronological train-validation-test splitting
- Expanding-window cross-validation
- Feature ablation and data leakage prevention
- Two-part insurance loss-cost modeling
- Gamma and Tweedie regression approaches
- SHAP and grouped permutation importance
- Financial calibration and out-of-time evaluation

### Notebook 05 — Financial Risk and Catastrophe Exposure

- Historical Value at Risk (VaR)
- Expected Shortfall (ES)
- Bootstrap uncertainty estimation
- Catastrophe stress testing
- Hypothetical funding adequacy
- Excess-of-loss reinsurance scenarios
- Geographic portfolio diversification
- Euler portfolio risk decomposition
- Financial model risk and socioeconomic vulnerability

## Advanced Methodological Contributions

The project extends conventional insurance risk analysis through
the following methods:

1. Local Moran's I with Benjamini–Yekutieli false discovery
   rate correction for identifying statistically significant
   spatial risk clusters.
2. Grouped SHAP and grouped permutation importance for
   interpreting related sets of predictive variables.
3. Euler decomposition for measuring geographic contributions
   to portfolio volatility.
4. Two-part Gamma and direct Tweedie loss-cost modeling.
5. Bootstrap and leave-one-year-out tail-risk sensitivity analysis.
6. Leakage-aware temporal validation and feature ablation.
7. Multi-source exposure reconstruction and county-year
   panel integration.
8. Income-relative financial vulnerability and prediction-based
   model risk assessment.

## Selected Research Findings

- The validated analytical dataset contains 960,544 NFIP
  claims covering 2010–2024.
- The integrated research panel contains 45,042 county-year
  observations.
- Corrected local spatial analysis identifies 97 significant
  High-High insurance loss-cost hotspots.
- The selected Random Forest classifier achieves an
  out-of-time ROC-AUC of approximately 0.790.
- Historical geographic diversification produces an estimated
  volatility reduction of approximately 56.1% relative to
  a perfectly correlated portfolio benchmark.
- Predictive discrimination does not necessarily translate
  into reliable catastrophe-loss estimates. The financial
  prediction models substantially underestimate aggregate
  held-out losses, highlighting the importance of explicit
  tail-risk and uncertainty analysis.

## Data Sources

| Source | Dataset |
|---|---|
| [FEMA OpenFEMA](https://www.fema.gov/about/openfema/data-sets) | NFIP Redacted Claims V3 |
| [FEMA OpenFEMA](https://www.fema.gov/about/openfema/data-sets) | NFIP Redacted Policies V3 |
| [NOAA Storm Events](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/) | Historical severe weather events |
| [U.S. Census Bureau](https://api.census.gov/data.html) | ACS five-year socioeconomic estimates |
| [Federal Reserve Economic Data](https://fred.stlouisfed.org/series/CPIAUCNS) | Consumer Price Index |
| [U.S. Census Bureau Geography](https://www2.census.gov/geo/tiger/GENZ2024/shp/cb_2024_us_county_500k.zip) | County cartographic boundaries |

## Technologies and Libraries

- Python
- Google Colab
- Jupyter Notebook
- Pandas and NumPy
- SciPy
- Scikit-learn
- XGBoost
- SHAP
- GeoPandas
- PySAL
- Matplotlib and Seaborn
- Apache Parquet

## Repository Structure

    NFIP-Climate-Risk-Analysis/
    ├── notebooks/
    ├── figures/
    ├── Research Paper
    ├── Data Sources and Reproducibility Guide
    ├── .gitignore
    └── README.md

## Reproducibility

1. Obtain the original datasets using the accompanying Data
   Sources and Reproducibility Guide.
2. Create the NFIP_Climate_Risk_Project directory in Google Drive
   and organize the datasets according to the project structure.
3. Open the notebooks in Google Colab.
4. Mount Google Drive and install the required dependencies.
5. Run Notebooks 01 through 05 sequentially.
6. Review the generated figures, processed datasets, and results.

The large raw and processed datasets are not stored in this
GitHub repository. Dataset access and project organization
instructions are provided in the accompanying reproducibility guide.

Exact reproduction depends on the original dataset snapshots,
runtime resources, and compatible library versions.

## Research Limitations

The analysis measures recorded NFIP insured losses rather than
total economic flood damage. Socioeconomic vulnerability measures
are county-level proxies, and spatial associations do not establish
causal relationships.

Historical catastrophe risk estimates are based on a limited
annual observation period. Financial stress tests, reinsurance
arrangements, and portfolio allocation scenarios are illustrative
rather than official NFIP financial requirements.

## Research Paper

The accompanying research paper presents the complete methodology,
mathematical formulations, empirical findings, visualizations,
limitations, and implications for insurance and financial risk
management.

## Acknowledgments

Completed as a research project for IEOR 4572: Data Science
Applications in Insurance and Banking at Columbia University.
