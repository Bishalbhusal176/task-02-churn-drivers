# Task 02: Explore Churn Drivers

Simulated customer churn EDA project using synthetic practice data. No real customer records, credentials, or API keys are included.

## Inputs & Workflow
- **Raw inputs (synthetic):** `data/raw/practice-data.csv` (160 records, 6 fields) and `data/raw/data-dictionary.csv`
- **Notebook:** `notebooks/churn_eda.ipynb`
- **Processed outputs:** `data/processed/practice_data_working.csv`, `data/processed/churn_by_tenure.csv`, `data/processed/churn_by_tickets.csv`
- **Plots:** `outputs/plots/churn_by_tenure.png`, `outputs/plots/churn_by_tickets.png`, `outputs/plots/churn_heatmap_tenure_tickets.png`
- **Validation log:** `validation-template-completed.csv`

## Tools & Setup
- Python 3 with `pandas`, `matplotlib`, `seaborn`, and Jupyter / Google Colab
- Place the raw CSVs in `data/raw/`, open `notebooks/churn_eda.ipynb`, and run all cells top-to-bottom.

## Key Findings
- Compare overall baseline churn against grouped `tenure_months` and `tickets` (verify exact percentages against your executed notebook output).

## Assumptions & Limitations
- All records are fictional/synthetic practice data.
- Missing values are not silently imputed.
- `customer_id` is preserved as text; note any repeated IDs or small subgroup counts as exploratory limitations.

## Validation Summary
- Record `T01` (normal input), `T02` (missing/empty input), and `T03` (constraint violation) with expected vs. observed results and evidence matching `validation-template-completed.csv`.
