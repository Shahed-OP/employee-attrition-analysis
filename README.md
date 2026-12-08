# Employee Workforce & Attrition Analysis

Analysis of `Employee_csv.csv` (4,653 employee records, 9 columns) to understand workforce composition, attrition patterns and factors associated with turnover, with recommendations for HR.

> **Note:** All findings are associations, not causes. The dataset has no pay amounts, performance ratings, manager, engagement scores or exit reasons, so it cannot explain *why* people left.

## Deliverables

| File | What it is |
|---|---|
| `Employee_Attrition_Report.pdf` | Final 11-page report: executive summary, EDA, statistics, charts, recommendations, limitations |
| `Employee_Attrition_Analysis.ipynb` | Complete Python notebook (Pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn). Runs in Google Colab; saved without outputs |
| `hr_attrition_dashboard.html` | Interactive web dashboard (filters by city, gender, education, tier, joining year, bench history; 2018-cohort toggle). Also published as an artifact |
| `PowerBI_Dashboard_Guide.md` | Step-by-step Power BI build guide: DAX measures, page layouts, slicers |
| `Employee_cleaned.csv` | Cleaned dataset with added labels and groupings |
| `powerbi_employee_data.csv` | Same cleaned data, for loading into Power BI |
| `attrition_summary_tables.xlsx` | Attrition tables per factor, city x gender, significance tests, odds ratios |
| `charts/` | Eight PNG figures used in the report (`fig01` to `fig08`) |

## How to run the notebook (Google Colab)
1. Upload `Employee_Attrition_Analysis.ipynb` to Colab.
2. Upload `Employee_csv.csv` to the Colab session.
3. In the second code cell set `PATH = 'Employee_csv.csv'` and `OUT = '.'`.
4. Run all cells. It regenerates the charts, cleaned data and summary tables.

## Method summary
- **Data checks:** types, missing values, duplicates, category validity, ranges. No missing or invalid values found.
- **Preparation:** added `Status`, `AgeGroup` (22-25, 26-30, 31-35, 36-41), `ExpGroup` (0-1, 2-3, 4-5, 6-7 yrs), `PayTier` labels and an `IsDuplicateRow` flag. No rows were deleted or imputed.
- **Analysis:** attrition rate by each factor; chi-square tests with Cramer's V (effect size); point-biserial correlation for age and experience; segment heatmaps (city x gender, tier x gender, education x gender); left-vs-stayed profile; logistic regression (odds ratios, bootstrap 95% intervals, 2012-2017 joiners only); sensitivity check on de-duplicated data.

## Key results
- **Overall:** 1,600 left, 3,053 stayed, attrition **34.4%** (28.9% excluding the 2018 cohort).
- **Pune women:** 82.4% attrition (n=596) vs 22.0% for Pune men; 12.8% of staff but 30.7% of all leavers.
- **Payment Tier 2:** 59.9% (Tier 1: 36.6%, Tier 3: 27.5%); odds ratio about 4.7 after adjustment.
- **Gender:** women 47.1% vs men 25.8%; the gap persists after adjusting for tier (odds ratio about 2.6).
- **Education:** Masters 48.8%, Bachelors 31.4%, PhD 25.1%.
- **Ever benched:** 45.4% vs 33.1%; modest and borderline after adjustment.
- **Joining year:** 2015 (40.7%) and 2013 (33.5%) are the higher-risk cohorts apart from 2018.
- **Age and experience:** weak associations (22-25 year olds 40.4%; 2-3 years of experience 37.3%).

## Data caveats
- **2018 joining cohort:** 362 of 367 (98.6%) left, in every segment. Likely a contract-type or extract artefact; confirm with the data owner before acting on it.
- **Duplicates:** 1,889 rows (40.6%) are exact duplicates, and there is no employee ID, so they could not be confirmed as repeat entries. All rows were kept. On de-duplicated data (2,764 rows) overall attrition is 39.4%, but the ranking of high-risk groups is unchanged.
- **Payment tier:** no data dictionary was provided, so the direction of the tiers (which is the top band) was not assumed.
- **Small groups:** PhD (179), Tier 1 (243) and 6-7 years experience (17) are small; treat their rates as indicative.
- **Snapshot data:** no dates, so annual attrition rates or time-to-exit cannot be calculated.

## Power BI
A `.pbix` file can only be authored in Power BI Desktop (Windows), so it is not included. Follow `PowerBI_Dashboard_Guide.md` using `powerbi_employee_data.csv`. The HTML dashboard shows the same views in the meantime.

## Suggested next steps
1. Confirm the meaning of the 2018 cohort and the duplicate rows with the data owner.
2. Run stay and exit interviews at the Pune site, starting with women.
3. Review Tier 2 pay and progression, and tier assignment by gender.
4. Collect employee ID, exit date and reason, pay, performance, manager and engagement data to test the causes behind these patterns.
