# HR Analytics Dashboard

A Power BI dashboard that shows who leaves a company and where attrition is concentrated. It is built on an employee dataset of 1,480 rows across three departments.

## Dashboard

A department slicer at the top filters every card and chart. Below are the three department views.

### Research & Development

![Research & Development view](images/dashboard_rd.png)

### Sales

![Sales view](images/dashboard_sales.png)

### Human Resources

![Human Resources view](images/dashboard_hr.png)

## Questions the dashboard answers

- What is the attrition count and rate, overall and per department?
- Which age groups, salary bands, education fields, job roles and genders have the most leavers?
- How do leavers in each job role rate their job satisfaction (1 to 4)?
- After how many years at the company do people leave?

## Data

| Sheet | Rows | Content |
|---|---|---|
| `HR_Data` | 1,480 | One row per employee, 38 columns (age, income, travel, overtime, satisfaction scores, tenure, attrition and more) |
| `Education` | 6 | Education field lookup |
| `Jobs` | 9 | Job role lookup |
| `Departments` | 3 | Department lookup |

File: [`data/HR_Data.xlsx`](data/HR_Data.xlsx)

### Data preparation

- Gender was stored with literal quote marks on 451 rows (`"Female"`). The quotes were removed so Gender has two values.
- Age group (`AgeGroup`) and salary band (`SalarySlab`) are columns in the data and are used as chart categories.
- Education, job role and department are stored as ID codes in `HR_Data` and are translated through the three lookup sheets.
- Blank cells (for example `StockOptionLevel` 636, `YearsSinceLastPromotion` 586, `YearsAtCompany` 44) were left blank.

### Known data issue

The file contains 7 fully identical rows and 3 further `EmpID`s that appear twice. They were not removed, so the dashboard counts 1,480 rows where the data holds 1,470 unique employees. Removing them changes attrition from 238 to 237 and leaves the rate at 16%.

## Data model

`HR_Data` is the main table. `Education`, `Jobs` and `Departments` are lookup tables joined to it through their ID columns, so charts show names instead of codes.

Fields created in Power BI:

- `Attrition_Count`: counts employees who left
- `Attrition_Rate`: attrition divided by employee count

## Dashboard contents

**KPI cards:** Employee Count, Attrition, Attrition Rate, Avg Age, Avg Salary (monthly), Avg Years at company

**Slicer:** Department

| Chart | Type | Shows |
|---|---|---|
| Attrition by Gender | Treemap | Leavers by gender |
| Attrition by Education | Donut | Share of leavers by education field |
| Attrition by Age Group | Column | Leavers per age group |
| Job role by job satisfaction | Matrix | Leavers per role, split by satisfaction score 1 to 4 |
| Attrition by Salary | Bar | Leavers per monthly salary band |
| Attrition by Years at Company | Area | Leavers by tenure in years |
| Attrition by Job Role | Bar | Leavers per job role |

## Key findings

**All departments (1,480 rows)**

- 238 employees left, an attrition rate of 16%. Average age is 37, average monthly salary 6.5K, average tenure 7 years.
- Age: 26-35 has the most leavers (116). The 18-25 group has the highest rate: 35.8% (44 of 123).
- Salary: 163 of the 238 leavers (68%) earn up to 5K per month. The rate is 21.6% in that band and 3.8% above 15K.
- Job role: Sales Representatives have the highest rate (39.3%, 33 of 84). Laboratory Technicians follow at 23.8%.
- Job satisfaction: employees who rate it 1 leave at 22.9%, against 11.3% at rating 4.
- Tenure: the most common year of leaving is year 1 (59 leavers).

Rates were calculated from the dataset. The dashboard itself shows counts.

**By department (from the slicer)**

| Department | Employees | Leavers | Rate | Avg salary |
|---|---|---|---|---|
| Research & Development | 967 | 133 | 14% | 6.28K |
| Sales | 450 | 93 | 21% | 6.97K |
| Human Resources | 63 | 12 | 19% | 6.65K |

- Research & Development: 110 of 133 leavers earn up to 5K. Research Scientists account for 56 leavers. Life Sciences (44%) and Medical (35%) are the largest education groups among leavers, and 38 leave in year 1.
- Sales: leavers are spread more evenly across salary bands (43 up to 5K, 36 in 5K-10K). Marketing is the largest education group among leavers (39%).
- Human Resources: only 12 leavers, 10 of them in the lowest salary band. With 63 employees, this rate is based on a small group.

These are associations in a single snapshot, not causes. Salary, age and job role overlap, so no single factor can be isolated from this data.

## Limitations

- The data has no dates, so attrition cannot be shown over time.
- Small groups, such as the Human Resources department, give unstable rates.
- `YearsAtCompany` is blank for 44 employees, who do not appear in the tenure chart.

## How to open

1. Install Power BI Desktop (Windows).
2. Open [`HR_Analytic_Dashboard.pbix`](HR_Analytic_Dashboard.pbix).
3. If Power BI asks for the data source, select `data/HR_Data.xlsx`.

## Tools

Power BI Desktop (Power Query, DAX, report design), Excel

## Author

Spondon Sarker, [GitHub](https://github.com/Spondon094)
