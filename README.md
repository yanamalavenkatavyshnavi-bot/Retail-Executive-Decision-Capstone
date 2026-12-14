# Retail Sales Executive Decision Capstone

## Overview
Executive decision report and reproducible Pandas analysis based on the supplied retail sales dataset.

## Files
- `Executive_Decision_Report.pdf` — 12-slide leadership report.
- `Executive_Analysis.ipynb` — notebook with cleaning, KPIs, group analysis and charts.
- `raw_retail_sales.csv` — source dataset.
- `clean_dataset.csv` — prepared dataset.
- `charts/` — figures used in the report.

## Run the notebook
Keep the notebook and both CSV files in the same folder. Install dependencies with:
`pip install pandas numpy matplotlib jupyter`
Open Jupyter Notebook and run `Executive_Analysis.ipynb` from top to bottom.

## Data preparation
Dates and numeric columns are converted; exact duplicates are removed; selected missing categories are labeled `Unknown`; missing numeric values are median-imputed; invalid dates are excluded; category text is standardized; Year, Month, Profit_Margin and Revenue features are added.

## Assumptions and limitations
- The source does not explicitly define currency. Any ₹ display is an assumption and must be confirmed.
- Profit and cost definitions are used as supplied and should be checked with Finance.
- ROI is an illustrative scenario using explicit assumptions, not observed results or a guaranteed forecast.
- Imputation can influence totals. Validate source records before audited or statutory use.
