# HR Employee Attrition & Workforce Analytics

**An Excel-based HR analytics project | Data Analyst portfolio project | 2026**

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-1F3864) ![Records](https://img.shields.io/badge/Records-100%2C000-2F5597) ![Columns](https://img.shields.io/badge/Columns-35-9DC3E6) ![Data](https://img.shields.io/badge/Data-Synthetic-lightgrey)

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Objectives](#2-business-objectives)
3. [Tools & Technologies](#3-tools--technologies)
4. [Dataset Information](#4-dataset-information)
5. [Data Cleaning & Preparation](#5-data-cleaning--preparation)
6. [Excel Data Analysis](#6-excel-data-analysis)
7. [Key Performance Indicators (KPIs)](#7-key-performance-indicators-kpis)
8. [HR Analytics Dashboard](#8-hr-analytics-dashboard)
9. [Business Questions & Recommendations](#9-business-questions--recommendations)
10. [Project Folder Structure](#10-project-folder-structure)
11. [Skills Demonstrated](#11-skills-demonstrated)
12. [Project Outcome](#12-project-outcome)
13. [Disclaimer](#13-disclaimer)

## 1. Project Overview

This project analyzes a fictional Indian company workforce to understand employee attrition, workforce trends, salary distribution, performance, recruitment effectiveness and retention.

Microsoft Excel is used to clean, analyze and visualize 100,000 employee records with formulas, PivotTables, PivotCharts and an interactive HR Analytics Dashboard. The goal is to turn raw employee data into insights that support HR decisions and workforce planning.

## 2. Business Objectives

- Analyze employee attrition patterns and workforce trends.
- Identify departments with higher employee exits.
- Understand employee demographics and job-role distribution.
- Analyze salary distribution across departments and roles.
- Evaluate employee performance and job satisfaction.
- Understand recruitment sources and their link to retention.
- Identify areas where employee retention can improve.
- Build an interactive HR Analytics Dashboard.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data analysis and reporting |
| Excel Formulas | Data cleaning rules, KPI calculations and analysis |
| Power Query | Data cleaning and transformation |
| PivotTables | Workforce analysis |
| PivotCharts | Data visualization |
| Excel Dashboard | Interactive reporting |
| GitHub | Project documentation and portfolio |

## 4. Dataset Information

The project uses a customized, fictional HR dataset inspired by IBM HR Analytics. Employee names are fictional Indian names and salaries are annual amounts in Indian rupees (INR).

| Item | Raw dataset | Clean dataset |
|---|---|---|
| File | `HR_Attrition_Raw_Unclean.xlsx` | `HR_Attrition_Clean.xlsx` |
| Worksheet | `HR_Attrition_Master` | `HR_Attrition_Master` |
| Rows (excluding header) | 102,500 | 100,000 |
| Columns | 35 | 35 |
| Description | Original data with data-quality issues, including 2,500 duplicate records | Cleaned, standardized and validated dataset |

Both workbooks use an Excel table with filters and a frozen header row.

### Dataset Snapshot (Clean Dataset)

| Item | Value |
|---|---|
| Employee records | 100,000 (all Employee_IDs unique) |
| Joining dates | 15 Jan 2021 to 31 Dec 2025 |
| Data snapshot date | 31 Dec 2025 |
| Departments | 10 |
| Job roles | 50 |
| Active employees | 78,000 |
| Employees who left | 22,000 (Resigned 19,275, Terminated 2,720, Retired 5) |
| Overall attrition rate | 22.0% |
| Salary range | ₹1.93 lakh to ₹52.41 lakh per year (median about ₹6.06 lakh) |

### Data Dictionary

| # | Column | Description |
|---|---|---|
| 1 | Employee_ID | Unique employee ID in the format EMP + 6 digits |
| 2 | Employee_Name | Fictional employee name (Title Case) |
| 3 | Gender | Male, Female, Other or Not Specified |
| 4 | Age | Age in years at exit date, or at 31 Dec 2025 for active employees |
| 5 | Marital_Status | Single, Married, Divorced or Not Specified |
| 6 | Department | One of 10 departments |
| 7 | Job_Role | One of 50 job roles, each belonging to one department |
| 8 | Education | High School, Diploma, Bachelor's Degree, Master's Degree, MBA or PhD |
| 9 | Joining_Date | Date the employee joined (true Excel date, yyyy-mm-dd) |
| 10 | Exit_Date | Date the employee left; blank for active employees |
| 11 | Employment_Status | Active, Resigned, Terminated or Retired |
| 12 | Years_At_Company | Years from joining to exit date (or to 31 Dec 2025) |
| 13 | Experience_Years | Total career experience in years (never below Years_At_Company) |
| 14 | Salary | Annual salary in INR |
| 15 | Salary_Hike_Percentage | Last salary hike, in percent |
| 16 | Bonus | Annual bonus in INR |
| 17 | Overtime | Yes or No |
| 18 | Work_Hours_Per_Week | Average weekly working hours |
| 19 | Attendance_Percentage | Attendance in percent (0–100) |
| 20 | Leaves_Taken | Number of leave days taken |
| 21 | Performance_Rating | Rating from 1 (low) to 5 (high) |
| 22 | Job_Satisfaction | Score from 1 (low) to 4 (high) |
| 23 | Work_Life_Balance | Score from 1 (low) to 4 (high) |
| 24 | Environment_Satisfaction | Score from 1 (low) to 4 (high) |
| 25 | Training_Hours | Training hours completed |
| 26 | Promotion_Last_5_Years | Yes or No |
| 27 | Manager_Rating | Rating from 1 (low) to 5 (high) |
| 28 | Recruitment_Source | LinkedIn, Naukri, Employee Referral, Campus Hiring, Company Website, Recruitment Agency, Walk-in, Indeed or Other |
| 29 | Hiring_Date | Date the hiring process started (always before Joining_Date) |
| 30 | Time_To_Hire_Days | Days from Hiring_Date to Joining_Date |
| 31 | Business_Travel | Non-Travel, Travel_Rarely or Travel_Frequently |
| 32 | Distance_From_Home_KM | Distance from home to office in km |
| 33 | Attrition | Yes if the employee left, otherwise No |
| 34 | Exit_Reason | Reason for leaving; "Not Applicable" for active employees |
| 35 | Year | Calendar year of Joining_Date (2021–2025) |

### Notes for Analysts

- **Year is the joining year**, not the exit year. For exits per year, use the year of `Exit_Date`.
- **Exit_Date is blank for the 78,000 active employees** on purpose. Blank means not applicable, not missing.
- **Retired employees count as exits** in Attrition. There are only 5 because the workforce is young.
- **Filled values are estimates.** About 1% of cells per column were missing in the raw data and were filled with medians or defaults, so treat them as approximate.
- Because the data covers 2021–2025, no employee has more than 5 years at the company.

## 5. Data Cleaning & Preparation

The raw dataset was compared with the clean dataset and every step was documented in `HR_Attrition_Clean_with_Cleaning_Log.xlsx` (sheets `Cleaning_Log` and `Cleaning_Summary`). Counts below are measured from the two files.

| Cleaning activity | Found in raw data | After cleaning |
|---|---|---|
| Duplicate employee records | 2,500 (1,001 exact copies, 1,499 near-copies) | 0 duplicates, 100,000 unique IDs |
| Employee ID format | 1,430 IDs not in EMP + 6-digit format | 0 |
| Extra spaces | 22,250 cells in 12 columns | 0 |
| Name capitalization | 8,387 names | 0 |
| Category and spelling variants | 104,288 non-standard values (for example 285 Department labels and 864 Job_Role labels) | 10 departments, 50 job roles |
| Yes/No values | 22,847 non-standard values | Only Yes and No |
| Invalid category labels | 2,102 (for example `Unknown`, `Maybe`) | 0 |
| Missing values | 30,669 cells in 30 columns | 0 (Exit_Date blank only for active employees) |
| Out-of-range numbers | 5,568 | 0 |
| Numbers stored as text | 2,564 (for example `INR 650000`, `94.5%`) | 0 |
| Date formats | 113,428 text dates in 5 formats, plus 291 invalid dates | All true Excel dates (yyyy-mm-dd) |
| Status, Exit_Date and Attrition conflicts | 1,436 rows | 0 |
| Exit reason inconsistencies | 74,374 active-employee cells blank or placeholder; 665 leavers without a reason | 0 |
| Invalid or missing Year | 608 | 0 |

Final result: **21 of 21 data-quality checks passed** on the clean dataset.

## 6. Excel Data Analysis

The project uses Excel formulas and PivotTables to analyze workforce information.

### Key Analysis Areas

1. Department-wise employee attrition
2. Job-role-wise attrition
3. Gender-wise workforce distribution
4. Age-group analysis
5. Employee satisfaction analysis
6. Department-wise salary analysis
7. Performance rating analysis
8. Recruitment source analysis
9. Year-wise workforce analysis
10. Training and performance analysis
11. Promotion analysis
12. Working-hour analysis

## 7. Key Performance Indicators (KPIs)

| KPI | Definition | Example Excel formula |
|---|---|---|
| Total Employees | All employee records | `=COUNTA(tbl_HR_Attrition[Employee_ID])` |
| Active Employees | Employment_Status = Active | `=COUNTIF(tbl_HR_Attrition[Employment_Status],"Active")` |
| Employees Exited | Attrition = Yes | `=COUNTIF(tbl_HR_Attrition[Attrition],"Yes")` |
| Attrition Rate | Employees exited ÷ total employees | `=Exited/Total` |
| Average Salary | Average annual salary (INR) | `=AVERAGE(tbl_HR_Attrition[Salary])` |
| Job Satisfaction | Average score (scale 1–4) | `=AVERAGE(tbl_HR_Attrition[Job_Satisfaction])` |
| Performance Rating | Average rating (scale 1–5) | `=AVERAGE(tbl_HR_Attrition[Performance_Rating])` |
| Average Experience | Average experience in years | `=AVERAGE(tbl_HR_Attrition[Experience_Years])` |

`tbl_HR_Attrition` is the Excel table name in the dataset workbooks. Adjust it if you use a different table name in your analysis file.

## 8. HR Analytics Dashboard

The interactive Excel dashboard gives a visual overview of employee attrition and workforce performance.

### Dashboard Features

- KPI cards for workforce monitoring
- Department-wise analysis
- Year-wise workforce trends
- Gender-wise employee distribution
- Education-level analysis
- Employee satisfaction and rating analysis
- Working-hour distribution
- Attrition reason analysis
- Interactive filtering with slicers

### Dashboard Preview

![HR Employee Attrition Dashboard](04_Dashboard/HR_Dashboard_Screenshot.png)

## 9. Business Questions & Recommendations

The analysis is built to answer these questions:

- Which departments and job roles have the most employee exits?
- How are job satisfaction, work-life balance and overtime related to attrition?
- How does salary compare across departments and roles, and between those who stay and those who leave?
- What are the most common recorded exit reasons?
- Which recruitment sources bring employees who stay longer?
- How do experience, training and performance relate to retention?

### HR Recommendations

- Improve career development opportunities.
- Review compensation competitiveness.
- Strengthen employee engagement initiatives.
- Monitor employee satisfaction regularly.
- Evaluate workload and work-life balance.
- Improve manager-employee communication.
- Develop department-level retention strategies.

## 10. Project Folder Structure

```text
HR-Employee-Attrition-Analytics/
│
├── README.md
│
├── 01_Datasets/
│   ├── HR_Attrition_Raw_Unclean.xlsx
│   └── HR_Attrition_Clean.xlsx
│
├── 02_Data_Cleaning/
│   ├── Data_Cleaning_Process.md
│   └── HR_Attrition_Clean_with_Cleaning_Log.xlsx
│
├── 03_Analysis/
│   └── HR_Attrition_Analysis_Working.xlsx
│
├── 04_Dashboard/
│   ├── HR_Attrition_Dashboard.xlsx
│   └── HR_Dashboard_Screenshot.png
│
└── 05_Business_Insights/
    ├── Professional_HR_Insights.xlsx
    └── Business_Insights.md
```

## 11. Skills Demonstrated

- **Data preparation:** data cleaning, data validation, Power Query
- **Excel:** formulas, PivotTables, PivotCharts, dashboard development
- **Analytics:** HR analytics, KPI development, workforce analytics
- **Communication:** data visualization, business analysis, business insights

## 12. Project Outcome

This project shows how Microsoft Excel can turn raw HR data into structured workforce analysis and clear business reporting.

It demonstrates practical Data Analyst skills: data preparation, documented data cleaning, analytical thinking, KPI development, dashboard creation and business insight generation.

## 13. Disclaimer

This project uses fictional, synthetic employee data for educational and portfolio purposes. It contains no real employee records and is not the official IBM HR Analytics dataset.

---

**Project:** HR Employee Attrition & Workforce Analytics  
**Role:** Data Analyst  
**Primary Tool:** Microsoft Excel  
**Project Year:** 2026
