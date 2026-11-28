# HR Analytics Dashboard (Excel)

## Overview
An Excel dashboard that analyzes employee attrition (employees leaving the company). It summarizes the workforce, shows who is leaving, and highlights the factors linked to attrition so HR teams can act on them.

## Tools Used
- **Microsoft Excel**
  - PivotTables and PivotCharts
  - Slicers (Department, Business Travel, Gender)
  - `GETPIVOTDATA` formulas for the KPI cards
  - Helper columns: `attrition if yes` (1/0 flag) and `Annual income` (monthly income x 12)

## Dataset
The public **IBM HR Analytics Employee Attrition** dataset: **1,470 employees** and 35 columns, including age, department, job role, monthly income, overtime, business travel, marital status and job satisfaction. There were no missing values or duplicate rows.

## Workbook Structure
| Sheet | Contents |
|---|---|
| Data | Employee dataset with the added helper columns |
| KPIs | Headline numbers calculated from PivotTables |
| PivotTables | Pivot summaries behind the charts |
| Dashboard | Charts and slicers for interactive analysis |

## KPIs
| KPI | Value |
|---|---|
| Total employees | 1,470 |
| Employees who left | 237 |
| Active employees | 1,233 |
| **Attrition rate** | **16.1%** |
| Average age | 36.9 years |
| Average monthly income | 6,503 |
| Average job satisfaction | 2.73 (scale 1-4) |

## Key Insights
- **Overall attrition is 16.1%**: 237 of 1,470 employees left.
- **Sales has the highest attrition** by department (20.6%), compared with 13.8% in Research & Development.
- **Sales Representatives** have the highest attrition by job role (39.8%), while managers and directors are among the lowest (below 5%).
- **Overtime matters a lot**: 30.5% of employees working overtime left, versus 10.4% of those who did not.
- **Frequent travellers** left at 24.9%, compared with 8.0% for those who do not travel.
- **Single employees** left at 25.5%, versus 12.5% for married and 10.1% for divorced employees.
- **Younger employees (up to 25)** have the highest attrition at 35.8%.
- **Pay gap:** employees who left earned about 4,787 per month on average, versus about 6,833 for those who stayed.
- Males account for 150 of the 237 leavers (63%), but their attrition rate is only slightly higher than females (17.0% vs 14.8%).

## Recommendations
- Review overtime workloads, especially in Sales.
- Improve career growth and pay for junior and entry-level roles.
- Offer flexible or reduced travel options for employees who travel frequently.

## Screenshot
![Dashboard](screenshots/dashboard.png)

## Files
- `HR_Analysis.xlsx`: Excel workbook with data, pivots and dashboard
- `screenshots/dashboard.png`: dashboard preview

## Author
**Mohammed Affan** | B.E. CSE (Data Science), VVIT, Bengaluru
[LinkedIn](https://www.linkedin.com/in/mohammed-affan-12aa76363/) | [GitHub](https://github.com/Mohammed-Affan07)
