# Power BI build guide – HR Attrition Dashboard

Power BI Desktop (.pbix) can only be authored in Power BI Desktop on Windows, so this guide plus a ready data file is provided. The same views already exist as an interactive web dashboard (hr_attrition_dashboard.html).

## 1. Load
Get Data > Text/CSV > `powerbi_employee_data.csv`. Check types: JoiningYear, PaymentTier, Age, ExperienceInCurrentDomain, LeaveOrNot = Whole number; IsDuplicateRow = True/False. Sort `AgeGroup`, `ExpGroup`, `PayTier` by their natural order (Column tools > Sort by column, or add helper index columns).

## 2. Measures (Modeling > New measure)
```
Employees      = COUNTROWS ( 'powerbi_employee_data' )
Left           = CALCULATE ( [Employees], 'powerbi_employee_data'[LeaveOrNot] = 1 )
Stayed         = [Employees] - [Left]
Attrition %    = DIVIDE ( [Left], [Employees] )
Overall Rate   = CALCULATE ( [Attrition %], ALL ( 'powerbi_employee_data' ) )
Gap vs Overall = [Attrition %] - [Overall Rate]
Attrition % excl 2018 = CALCULATE ( [Attrition %], 'powerbi_employee_data'[JoiningYear] <> 2018 )
```
Optional conditional colour for bars: Format > Colors > fx > Rules, based on `Gap vs Overall` (> 0.05 = red #D1495B, else grey #8D99AE).

## 3. Pages
1. **Overview** – cards: Employees, Left, Stayed, Attrition %. Donut (Status), column charts of Employees by Gender, Education, City, PayTier; histogram of Age.
2. **Attrition drivers** – clustered columns of `Attrition %` by Gender, Education, City, PayTier, AgeGroup, ExpGroup, EverBenched; add a constant line at `Overall Rate`.
3. **Joining year** – column (Employees, stacked Left/Stayed) + line (`Attrition %`) by JoiningYear; add a card for `Attrition % excl 2018`.
4. **Segments** – Matrix: rows City, columns Gender, values `Attrition %` and `Employees`, with background colour scale; second matrix PayTier x Gender.
5. **Detail** – table of City, Gender, PayTier, Employees, Left, `Attrition %`, sorted by rate.

Slicers on every page (Sync slicers): City, Gender, Education, PayTier, JoiningYear, EverBenched, plus a slicer on `IsDuplicateRow` so users can test the de-duplicated view.

## 4. Notes
- Keep the 2018-cohort caveat and the "associations, not causes" note as a text box on page 1.
- Publish to the Power BI Service and schedule refresh once real HR data (with employee ID and exit dates) replaces this extract.
