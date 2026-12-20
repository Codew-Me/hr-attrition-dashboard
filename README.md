# HR Employee Attrition Dashboard

## Question
Which employees are most likely to leave the company, and what can HR do to keep them?

## Dataset
[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) â€“ fictional data created by IBM data scientists, with 1,470 employees and 35 columns (department, job role, age, income, overtime, satisfaction scores and whether the employee left).

## Tools
Power BI (dashboard, DAX measures, what-if parameter), Python/Pandas (data preparation)

## Project Files
| File | What it contains |
|---|---|
| `dashboard/hr_attrition_dashboard.pbix` | Power BI dashboard with a what-if overtime slider |
| `hr_data_preparation.ipynb` | Cleans the data, adds grouping columns and checks the main patterns |
| `data/ibm_hr_attrition.csv` | Original dataset |
| `data/hr_attrition_clean.csv` | Cleaned dataset used by Power BI |

## Data Preparation
- No missing values or duplicate rows.
- Removed 3 columns that have the same value for every employee (EmployeeCount, Over18, StandardHours).
- Added an AttritionFlag column (1 = left, 0 = stayed) so the attrition rate can be calculated as an average.
- Grouped age, monthly income and years at the company into bands, and replaced survey scores 1â€“4 with labels (Low, Medium, High, Very High).
- Added order columns so the bands appear in the right order in Power BI.

## Power BI Dashboard
![Power BI dashboard](images/powerbi_dashboard.png)

- **KPI cards:** employees, employees who left, attrition rate, leavers saved and expected attrition rate, built with DAX measures (`COUNTROWS`, `SUM`, `DIVIDE`, `CALCULATE`).
- **Charts:** attrition rate by job role and by overtime.
- **What-if slider:** choose what % of overtime staff stop working overtime. The cards show how many leavers could be avoided and the new attrition rate. For example, cutting overtime for 25% of overtime staff gives about 21 fewer leavers and an attrition rate of 14.7% instead of 16.1%.

```
Leavers Saved = overtime staff Ã— % moved off overtime Ã— (overtime attrition rate âˆ’ non-overtime attrition rate)
Expected Attrition Rate = (Employees Left âˆ’ Leavers Saved) / Employees
```

## Key Findings
1. **16.1% of employees left (237 of 1,470).**
2. **Overtime is the strongest warning sign:** 30.5% of employees who work overtime left, compared with 10.4% of those who do not.
3. **Sales Representatives have the highest attrition (39.8%)**, followed by Laboratory Technicians (23.9%). Research Directors (2.5%) and Managers (4.9%) rarely leave.
4. **Young and new employees leave most:** 35.8% of employees aged 18â€“25 left, and 29.8% of employees in their first 2 years at the company.
5. **Low pay is linked to leaving:** 28.6% of employees earning under 3,000 a month left, compared with 8.9% of those earning 10,000 or more. Employees who left earned a median of 3,202 a month, compared with 5,204 for those who stayed.
6. **Frequent business travel (24.9%) and poor work-life balance (31.2%) also go with higher attrition.**
7. **Single employees leave more often (25.5%)** than married (12.5%) or divorced (10.1%) employees.

![Attrition by overtime](images/attrition_by_overtime.png)
![Attrition by age group](images/attrition_by_age.png)

## Recommendations
- Monitor and limit overtime, especially in sales and laboratory roles.
- Review pay for entry-level roles, where most leavers are found.
- Strengthen onboarding and mentoring in the first 2 years.
- Offer career paths for young employees and Sales Representatives.
- Reduce frequent travel where possible, or balance it with extra time off.

## Limitations
- The data is fictional, created by IBM for practice, so it shows patterns rather than real company results.
- The what-if slider assumes that staff taken off overtime would then leave at the same rate as staff without overtime. This is an estimate, not a proven effect.
- These are links, not proven causes. For example, young employees are also more likely to be in lower-paid, entry-level roles.
