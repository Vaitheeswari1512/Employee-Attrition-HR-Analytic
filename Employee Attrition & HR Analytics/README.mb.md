# Employee Attrition & HR Analytics

End-to-end analysis of why employees leave a company, using **Excel, MySQL, Python and Power BI**.

**Author:** Vaitheeswari S

## Business Question
Why are employees resigning, who is most at risk, and what can the company do to reduce attrition?

## Dataset
IBM HR Analytics Employee Attrition & Performance (Kaggle, fictional dataset created by IBM data scientists).
1,470 employees, 35 columns (age, department, job role, income, overtime, satisfaction, tenure, attrition and more).

## Tools Used
| Tool | Purpose |
|---|---|
| Excel | Quick overview, helper columns (AgeGroup, IncomeBand, AttritionFlag), pivot tables and charts |
| Python (Pandas, Matplotlib, Seaborn) | Data cleaning, then EDA: distributions, correlation, outliers, patterns |
| MySQL | Business queries: attrition by department, overtime, job role, promotion gap, satisfaction |
| Power BI | Interactive dashboard with KPI cards, slicers and DAX measures |

## Project Workflow
The project follows the same order a data analyst works in a real job: quick look in Excel, clean the data in Python, load it into SQL for business questions, explore deeper in Python, and finish with a Power BI dashboard.

`Excel (overview)  ->  Python (cleaning)  ->  MySQL (analysis)  ->  Python (EDA)  ->  Power BI (dashboard)`

### Step 1: Excel (quick overview)
**Goal:** understand the data and get first answers quickly.
- Opened the raw CSV (1,470 rows, 35 columns) and checked every column, nulls and duplicates (none found).
- Deleted columns that add no information: `EmployeeCount`, `StandardHours`, `Over18` (same value in every row) and `EmployeeNumber` (only an ID).
- Added helper columns with formulas: `AgeGroup` (Under 30, 30-39, 40-49, 50+), `IncomeBand` (Low, Medium, High) and `AttritionFlag` (Yes = 1, No = 0). The flag makes attrition rate easy to calculate: the average of the flag is the attrition rate.
- Built 5 pivot tables with charts: Department, OverTime, AgeGroup, IncomeBand and JobRole.
- Wrote the main findings in an `Insights` sheet.
- **Output:** `excel/hr_attrition_analysis.xlsx`.
- **Main result:** overall attrition 16.1%; OverTime 30.5% vs 10.4%; Under 30 27.9%; Low income 28.6%; Sales Representative 39.8%.

### Step 2: Python (data cleaning)
**Goal:** prepare one clean file that every later step uses.
- Loaded the raw CSV with Pandas and verified the shape, nulls and duplicates (1,470 x 35, 0 nulls, 0 duplicates).
- Dropped the same 4 useless columns as in Excel.
- Created `AttritionFlag` (1/0), `AgeGroup` (bins 0-29, 30-39, 40-49, 50+) and `IncomeBand` (Low below 3,000, Medium 3,000-6,999, High 7,000 and above) using `pd.cut`.
- Kept the original `Attrition` (Yes/No) column because the SQL queries use it.
- Verified the result: 34 columns, attrition mean 0.1612, age groups 622 / 349 / 326 / 173, income bands 640 / 435 / 395.
- **Output:** `data/hr_attrition_cleaned.csv`, `python/01_data_cleaning.ipynb`.
- **Why clean before SQL:** all queries then run on the same prepared data, and bands do not need to be rebuilt with `CASE WHEN` in every query.

### Step 3: MySQL (business analysis)
**Goal:** answer specific business questions with SQL.
- Created the database `hr_analytics` and table `hr_attrition` (34 columns). `hr_attrition_load.sql` contains `CREATE TABLE` and `INSERT INTO ... VALUES` for all 1,470 rows, so one script rebuilds the table.
- Wrote 8 queries in `hr_attrition_load.sql` using `GROUP BY`, `CASE WHEN`, `SUM`, `AVG`, `ROUND` and `WHERE`:

| Query | Question | Key result |
|---|---|---|
| Q1 | Overall attrition rate | 1,470 employees, 237 left, 16.12% |
| Q2 | Left vs stayed average profile | Income 4,787 vs 6,833; age 33.6 vs 37.6; tenure 5.1 vs 7.4 years |
| Q3 | Department + OverTime | Sales with OverTime 37.50% (highest), R&D without OverTime 8.55% (lowest) |
| Q4 | High-risk group (Under 30, Low income, OverTime) | 54 employees, 37 left, 68.52% |
| Q5 | Years since last promotion | 0 yrs 18.93%, 1-2 yrs 14.73%, 3-5 yrs 10.13%, 6+ yrs 16.28% (no clear link) |
| Q6 | Top job roles by attrition | Sales Representative 39.76%, Laboratory Technician 23.94%, Human Resources 23.08% |
| Q7 | Job satisfaction vs attrition | Rating 1: 22.84%, rating 4: 11.33% |
| Q8 | Work-life balance vs attrition | Rating 1: 31.25%, others about 14% to 18% |

- **Output:** `sql/hr_attrition_load.sql`

### Step 4: Python (exploratory data analysis)
**Goal:** find patterns that percentages alone do not show.
- Six-step EDA in `python/02_eda_charts.ipynb`: structure, quality, distributions, factor vs attrition, correlation, patterns and outliers.
- Full details and results are in the next section, **EDA Process (Python)**.
- **Output:** `python/02_eda_charts.ipynb` and the chart PNG files.

### Step 5: Power BI (dashboard)
**Goal:** present the findings in one interactive page for non-technical users.
- Loaded `hr_attrition_cleaned.csv` in Power Query and renamed the table `HR`.
- Created sort columns so that `AgeGroup` (Under 30 first) and `IncomeBand` (Low, Medium, High) appear in a logical order on charts.
- Created DAX measures: `Total Employees`, `Attrition Count`, `Attrition Rate`, `Avg Income (Left)` and `Avg Income (Stayed)`.
- Built KPI cards, slicers (Gender, Department, EducationField, OverTime) and charts such as attrition rate by OverTime, Age Group, Income Band, Job Role and Business Travel, a Department x OverTime matrix, headcount by Department, and average income by Job Level for employees who left vs stayed.
- Checked every chart against the Excel and SQL numbers so all three tools agree.
- **Output:** `powerbi/HR_Dashboard.pbix`, `powerbi/Dashboard_screenshot.png`.

### Why this order
Excel gives a fast first view, Python cleaning creates one trusted dataset, SQL answers the business questions, Python EDA explains the patterns, and Power BI communicates the result. Each tool is used for what it does best, and numbers were cross-checked between tools.

## EDA Process (Python)
Exploratory Data Analysis was done in `python/02_eda_charts.ipynb` in 6 steps.

| Step | What was checked | Result |
|---|---|---|
| 1. Data structure | Rows, columns, data types | 1,470 rows, 34 columns (24 numeric, 10 text) |
| 2. Quality check | Nulls, duplicates, value ranges, class balance | 0 nulls, 0 duplicates. Age 18 to 60, income 1,009 to 19,999. Attrition: 1,233 No vs 237 Yes (imbalanced) |
| 3. Distribution | Histograms, skewness, category split | Income and tenure are right-skewed (skew 1.37 and 1.76), so median is used (income median 4,919 vs mean 6,503). OverTime: 28.3% Yes. HR is only 4.3% of employees |
| 4. Factor vs Attrition | Left vs stayed medians, attrition % by category | Left: younger (32 vs 36), lower income (3,202 vs 5,204), less experience (7 vs 10 years). Single 25.5%, frequent travel 24.9%, Job Level 1 26.3% |
| 5. Correlation | Correlation of numeric columns with attrition | Weak (strongest: TotalWorkingYears -0.17, JobLevel -0.17, YearsInCurrentRole -0.16, MonthlyIncome -0.16). No single factor explains attrition |
| 6. Patterns and outliers | Department x OverTime heatmap, IQR outliers | OverTime raises attrition in every department (Sales 37.5%). High earners (114 outliers) show only 4.4% attrition |

**Charts produced:** distributions, income/age/tenure boxplots, attrition % by category, correlation bar chart, correlation heatmap, Department x OverTime heatmap.

**Key EDA takeaways**
- Data is clean and imbalanced, so attrition rate (%) is used instead of accuracy.
- Income and job level move together (correlation 0.95), so income alone should not be called the cause.
- Combinations of factors (young, low income, overtime) matter more than any single one.

## Key Findings
- Overall attrition rate: **16.1%** (237 of 1,470 employees).
- **OverTime:** 30.5% attrition vs 10.4% without overtime (about 3x higher).
- **Sales + OverTime** has the highest department-level rate at **37.5%**.
- **Age:** employees under 30 leave the most (27.9%); ages 40-49 the least (9.7%).
- **Job role:** Sales Representative has the highest attrition (39.8%).
- **Job level:** Level 1 employees show 26.3% attrition vs 4.7% at Level 4.
- **Marital status and travel:** Single employees 25.5%, frequent travellers 24.9%.
- **High-risk group:** Under 30 + Low income + OverTime = 54 employees, **68.5%** attrition.
- Employees who left have a median income of 3,202 vs 5,204 for those who stayed, but within the same job level their average income is similar. Junior roles drive attrition, not pay alone.
- Promotion gap did not show a clear link with attrition.

## Recommendations
1. Reduce overtime load, especially in Sales.
2. Introduce mentoring and clear career paths for junior (Level 1) and under-30 employees.
3. Review early-career pay and incentives for Sales Representatives.
4. Monitor the high-risk group (young, low income, overtime) with regular check-ins.

## Limitations
- Findings show patterns in the data (correlation), not proof of cause.
- Some groups are small (for example HR has 63 employees, Sales Representative has 83), so their rates should be read carefully.
- The dataset is fictional and the classes are imbalanced (16% left).

## Folder Structure
```
HR-Attrition-Analysis/
├── data/      Raw_data.csv, hr_attrition_cleaned.csv
├── excel/     hr_attrition_analysis.xlsx
├── sql/       hr_attrition_load.sql
├── python/    01_data_cleaning.ipynb, 02_eda_charts.ipynb, chart PNGs
├── powerbi/   HR_Dashboard.pbix, Dashboard_screenshot.png
└── README.md
```

## Dashboard
![Dashboard](powerbi/Dashboard_screenshot.png)

## How to Run
1. Run `python/01_data_cleaning.ipynb` to create the cleaned CSV.
2. In MySQL Workbench, run `sql/hr_attrition_load.sql`.
3. Run `python/02_eda_charts.ipynb` for the EDA charts.
4. Open `powerbi/HR_Dashboard.pbix` in Power BI Desktop.
