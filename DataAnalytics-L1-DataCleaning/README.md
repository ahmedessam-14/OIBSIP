# Data Cleaning: Dirty Cafe Sales Dataset

**Oasis Infobyte · Data Analytics Internship · Level 1 · Task 3: Cleaning Data**
**Author:** Ahmed Essam

## Objective
Transform a deliberately messy dataset into a clean, analysis-ready dataset and document every decision.

## Dataset
Dirty Cafe Sales dataset (Kaggle): 10,000 transactions and 8 columns. It contains real nulls, hidden "ERROR" / "UNKNOWN" placeholders, and numeric and date columns stored as text.

## Tech Stack
Python, pandas, numpy, Jupyter Notebook

## Cleaning Pipeline
1. Data quality report (nulls, hidden placeholders, duplicates, data types, value ranges)
2. Missing data handling, justified per column
3. Duplicate removal
4. Standardisation (text, IDs, dates)
5. Outlier detection (IQR and Z-score)
6. Data type correction
7. Before vs after summary
8. Save the cleaned dataset

## Results
| Metric | Before | After |
|---|---|---|
| Rows | 10,000 | 9,514 |
| Null cells | 6,826 | 0 |
| Placeholder cells (ERROR/UNKNOWN) | 3,256 | 0 |
| Total missing cells | 10,082 | 0 |
| Duplicate rows | 0 | 0 |
| Dtype accuracy | 50% | 100% |

## Key Decisions
- Hidden placeholders were converted to real missing values, which showed that the true amount of missing data was 10,082 cells, not the 6,826 pandas reports.
- Missing prices, quantities and totals were recovered with business rules (Total = Quantity x Price, one fixed price per item) instead of statistical imputation, with 0 consistency violations.
- Payment Method and Location use an explicit "Unknown" category instead of invented values.
- 486 rows were removed: 460 without a usable date and 26 with two or more unrecoverable core fields.
- No duplicate transactions were found; 235 rows that match apart from the ID were kept as coincidental matches.
- 259 values flagged by the IQR rule were retained because they are valid orders (5 x 5 = 25).

## Screenshots
![Before vs after](screenshots/before_after_summary.png)
![Outlier boxplots](screenshots/outlier_boxplots.png)
![Missing data recovery](screenshots/missing_data_recovery.png)

## How to Run
1. Install the requirements: `pip install pandas numpy matplotlib notebook`
2. Keep `messy_data.csv` next to the notebook.
3. Run `jupyter notebook`, open `Data_Cleaning.ipynb` and choose Restart & Run All. The cleaned file is saved as `cleaned_data.csv`.

## Files
- `Data_Cleaning.ipynb`: the full cleaning workflow
- `messy_data.csv`: raw dataset
- `cleaned_data.csv`: cleaned output
- `screenshots/`: key outputs

## Demo Video
[Watch the demo on LinkedIn](https://lnkd.in/p/eZ9_iSgq)
