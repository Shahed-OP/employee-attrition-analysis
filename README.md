Employee Workforce & Attrition Analysis
![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)
Live dashboard: https://shahed-op.github.io/employee-attrition-analysis/dashboard/hr_attrition_dashboard.html
Author: Shahed M Noor
Analysis of `Employee_csv.csv` (4,653 employee records, 9 columns) to understand workforce composition, attrition patterns and factors associated with turnover, with recommendations for HR.
> **Note:** All findings are associations, not causes. The dataset has no pay amounts, performance ratings, manager, engagement scores or exit reasons, so it cannot explain *why* people left.
Key charts
![Attrition by factor](charts/fig03_attrition_by_factor.png)
![Attrition by city, tier and education, split by gender](charts/fig06_segment_heatmaps.png)
Project files
File	What it is
`reports/Employee_Attrition_Report.pdf`	Final 11-page report: executive summary, EDA, statistics, charts, recommendations, limitations
`notebooks/Employee_Attrition_Analysis.ipynb`	Python notebook (Pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn). Runs in Google Colab
`dashboard/hr_attrition_dashboard.html`	Interactive dashboard with filters by city, gender, education, tier, joining year and bench history
`dashboard/PowerBI_Dashboard_Guide.md`	Power BI build guide: DAX measures, page layouts, slicers
`dashboard/powerbi_employee_data.csv`	Cleaned data for loading into Power BI
`data/Employee_csv.csv`	Original dataset
`data/Employee_cleaned.csv`	Cleaned dataset with added labels and groupings
`outputs/attrition_summary_tables.xlsx`	Attrition tables per factor, city x gender, significance tests, odds ratios
`charts/`	Eight PNG figures used in the report (`fig01` to `fig08`)
How to run the notebook (Google Colab)
Click the Open in Colab button at the top of this page.
Load the data from this repository:
```python
   import pandas as pd
   df = pd.read_csv("https://raw.githubusercontent.com/Shahed-OP/employee-attrition-analysis/main/data/Employee_csv.csv")
   ```
Run all cells (Runtime, then Run all).
Method summary
Data checks: types, missing values, duplicates, category validity, ranges. No missing or invalid values found.
Preparation: added `Status`, `AgeGroup`, `ExpGroup`, `PayTier` labels and an `IsDuplicateRow` flag. No rows were deleted or imputed.
Analysis: attrition rate by each factor; chi-square tests with Cramer's V; point-biserial correlation for age and experience; segment heatmaps; left-vs-stayed profile; logistic regression (odds ratios, bootstrap 95% intervals, 2012-2017 joiners only); sensitivity check on de-duplicated data.
Key results
Overall: 1,600 left, 3,053 stayed, attrition 34.4% (28.9% excluding the 2018 cohort).
Pune women: 82.4% attrition (n=596) vs 22.0% for Pune men; 12.8% of staff but 30.7% of all leavers.
Payment Tier 2: 59.9% (Tier 1: 36.6%, Tier 3: 27.5%); odds ratio about 4.7 after adjustment.
Gender: women 47.1% vs men 25.8%; the gap persists after adjusting for tier (odds ratio about 2.6).
Education: Masters 48.8%, Bachelors 31.4%, PhD 25.1%.
Ever benched: 45.4% vs 33.1%; modest and borderline after adjustment.
Joining year: 2015 (40.7%) and 2013 (33.5%) are the higher-risk cohorts apart from 2018.
Age and experience: weak associations (22-25 year olds 40.4%; 2-3 years of experience 37.3%).
Data caveats
2018 joining cohort: 362 of 367 (98.6%) left, in every segment. Likely a contract-type or extract artefact; confirm with the data owner before acting on it.
Duplicates: 1,889 rows (40.6%) are exact duplicates, and there is no employee ID, so they could not be confirmed as repeat entries. All rows were kept. On de-duplicated data (2,764 rows) overall attrition is 39.4%, but the ranking of high-risk groups is unchanged.
Payment tier: no data dictionary was provided, so the direction of the tiers (which is the top band) was not assumed.
Small groups: PhD (179), Tier 1 (243) and 6-7 years experience (17) are small; treat their rates as indicative.
Snapshot data: no dates, so annual attrition rates or time-to-exit cannot be calculated.
Power BI
A `.pbix` file can only be authored in Power BI Desktop (Windows), so it is not included. Follow `dashboard/PowerBI_Dashboard_Guide.md` using `dashboard/powerbi_employee_data.csv`. The HTML dashboard shows the same views.
Suggested next steps
Confirm the meaning of the 2018 cohort and the duplicate rows with the data owner.
Run stay and exit interviews at the Pune site, starting with women.
Review Tier 2 pay and progression, and tier assignment by gender.
Collect employee ID, exit date and reason, pay, performance, manager and engagement data to test the causes behind these patterns.
