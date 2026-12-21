# HR Analytics Dashboard: Employee Attrition (Power BI)

An interactive **Power BI dashboard** that shows who leaves a company and why. It covers **1,411 employees**, of whom **226 left (16.0% attrition)**, and breaks attrition down by department, salary, age, gender, job role, job satisfaction and experience.

![HR Analytics Dashboard](assets/dashboard.png)

## Key metrics

| Metric | Value |
|---|---|
| Total employees | 1,411 |
| Active employees | 1,185 |
| Attrition count | 226 |
| Attrition rate | 16.0% |
| Average age | 36.99 |
| Average years at the company | 7.06 (shown on the dashboard as "Avg Experience") |

## What the dashboard shows

| Visual | Question it answers |
|---|---|
| Department slicer and age-group slicer | Filter every chart by department or age group |
| Donut: attrition by department | Research & Development 127 (56.2%), Sales 87 (38.5%), Human Resources 12 (5.3%) of all leavers |
| Bar: attrition by salary slab | Leavers against stayers in four salary bands (up to 5k, 5k-10k, 10k-15k, 15k+) |
| Matrix: job role by job satisfaction | Which roles and satisfaction levels lose the most people |
| Column chart: age-group distribution | 26-35 is the largest group (586 employees) |
| Pie: attrition by gender | Male 144 (63.7%), Female 82 (36.3%) of leavers |
| Area chart: attrition trend by experience | Leavers cluster in the first years of a career (39 leavers at 1 year) |
| Funnel: department-wise employee count | Research & Development 918, Sales 431, Human Resources 62 |

## Data

`Sample Data Dashboard HR Attrition.xlsx` holds 1,475 rows and 38 columns (the well-known IBM HR attrition fields), including `EmpID`, `Age`, `AgeGroup`, `Attrition`, `Department`, `JobRole`, `MonthlyIncome`, `SalarySlab`, `OverTime`, `JobSatisfaction`, `TotalWorkingYears` and `YearsAtCompany`.

## Data preparation (Power Query)

The steps are documented with screenshots in `HR Analytics.docx`:

1. **Check duplicates** with Group By on `EmpID`: 10 employee IDs appear twice.
2. **Fix inconsistent spelling** in `BusinessTravel` (`Travel_Rarely` and `TravelRarely`) by replacing values.
3. **Detect data types** so numbers and text are typed correctly.
4. **Add a custom column** `AttritionCount` (1 if `Attrition` is Yes, otherwise 0) for counting leavers.

I also reproduced the dashboard totals from the workbook: removing the 57 rows that have a missing `YearsWithCurrManager` and then the 7 fully duplicated rows leaves exactly **1,411 rows, 226 leavers**, matching the dashboard. This null-row removal is not mentioned in the document.

## Insights (my extra analysis on the same 1,411 rows)

| Segment | Attrition rate |
|---|---|
| Company average | 16.0% |
| Sales Representatives | **37.5%** |
| Age 18-25 | **35.7%** |
| 0-1 years at the company | **35.2%** |
| Works overtime | **30.5%** (against 10.2% without overtime) |
| Single | 25.7% (married 12.3%) |
| Salary up to 5k | 21.7% (15k+ only 3.8%) |
| Job satisfaction 1 (lowest) | 22.3% (satisfaction 4: 11.2%) |
| Sales department | 20.2% (Research & Development 13.8%) |

![Attrition drivers](assets/attrition_drivers.png)

Overtime, low pay and being new are the strongest warning signs. Single employees who work overtime leave at **49.2%**.

## Known issues and suggestions

- **Three employees are counted twice.** Employee IDs RM1465, RM1466 and RM1467 still appear twice, because the duplicate rows differ in the `YearsWithCurrManager` field and so were not removed as exact duplicates. They also share the same `EmployeeNumber`. Unique employees are 1,408 and active employees 1,182 (the dashboard shows 1,185).
- **"Avg Experience" is mislabelled.** The card averages `YearsAtCompany` (7.06, tenure at this company). Average total experience (`TotalWorkingYears`) is 11.34 years.
- **57 employees were dropped for a blank field** (`YearsWithCurrManager`). 8 of them had left. Filling the blank value would keep them.
- **Spelling fix goes the wrong way.** The replacement changes the 1,040 correct `Travel_Rarely` values to match the 8 typos (`TravelRarely`). Replacing the typos with `Travel_Rarely` is the cleaner fix.
- **Age groups are not in age order** on the column chart (26-35, 36-45, 46-55, 18-25, 55+) because it sorts by count.
- **Card text is clipped.** Titles and values on the KPI cards are partly hidden behind their icons.
- **Constant columns** (`EmployeeCount`, `Over18`, `StandardHours`) carry no information.

## Files

| File | Purpose |
|---|---|
| `HR Attrition_Analytics.pbix` | Power BI report |
| `Sample Data Dashboard HR Attrition.xlsx` | Source data |
| `HR Analytics.docx` | Data preparation steps |
| `assets/dashboard.png` | Dashboard screenshot (a renamed copy of the screenshot in this repository) |
| `Project_Report.pdf` | Project report |

## How to use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `HR Attrition_Analytics.pbix`. If asked, point the data source to the Excel file.
3. Use the department and age-group slicers to explore.

## License

MIT
