# HR Attrition & Workforce Analytics – Data Cleaning Explanation

## 1. Row and column counts

| Workbook | Sheet | Rows (excl. header) | Columns | Excel table | Filters | Frozen header |
|---|---|---|---|---|---|---|
| `HR_Attrition_Raw_Unclean.xlsx` | `HR_Attrition_Master` | **102,500** | **35** | `tbl_HR_Attrition` (A1:AI102,501) | Yes | Yes |
| `HR_Attrition_Clean.xlsx` | `HR_Attrition_Master` | **100,000** | **35** | `tbl_HR_Attrition` (A1:AI100,001) | Yes | Yes |

The raw file has 2,500 more rows than the clean file because it contains 2,500 duplicate records (1,000 exact copies and 1,500 near-copies with different formatting or errors). Both files have the same 35 columns, in the order you specified.

## 2. How the data was built

- **Clean data**: 100,000 fictional employees across 10 Indian-style departments and 50 job roles. Joining dates run from 15 Jan 2021 to 31 Dec 2025 and the snapshot date is 31 Dec 2025. Salary is annual CTC in INR, ranging from ₹193,000 to ₹5,241,000 (median ₹606,000).
- **Attrition patterns**: overall attrition is 22.0%. It is driven by realistic factors such as overtime, low job satisfaction or work-life balance, poor manager rating, long commute, frequent travel, below-expected pay and no promotion.
- **Raw data**: the same employees with realistic errors injected, plus duplicates. The clean file is the output of running the cleaning pipeline below on the raw file. Re-running the pipeline on the saved raw workbook reproduces the clean workbook exactly.

### Column definitions worth knowing
- **Age**: age on `Exit_Date`, or on 31 Dec 2025 for active employees.
- **Years_At_Company**: years from `Joining_Date` to `Exit_Date` (or 31 Dec 2025), 1 decimal. **Experience_Years** is total career experience and is always at least `Years_At_Company`.
- **Hiring_Date / Time_To_Hire_Days**: `Hiring_Date` is when the hiring process started, so `Time_To_Hire_Days = Joining_Date − Hiring_Date`.
- **Year**: calendar year of `Joining_Date`. Use `Exit_Date` for exits per year.
- **Scales**: Performance_Rating and Manager_Rating are 1–5. Job_Satisfaction, Work_Life_Balance and Environment_Satisfaction are 1–4.
- **Salary_Hike_Percentage and Attendance_Percentage** are stored as numbers such as 12.5 and 94.2, not as fractions.
- **Employment_Status** values are Active, Resigned, Terminated and Retired. Only 5 retirees exist because the workforce is young.

## 3. Data-quality problems in the raw file

| Problem | What was injected |
|---|---|
| Missing values | About 1% blanks per column (Attendance about 1.5%), shown as empty cells or as text such as `NA`, `N/A`, `null`, `-`, `?`. Also missing Exit_Date or Exit_Reason on some exited employees. |
| Duplicate records | 2,500 repeated Employee_IDs (1,000 exact, 1,500 near-copies). |
| Inconsistent department and role names | 18% of departments (e.g. `IT`, `I.T.`, `Info Tech`, `HR`, `R&D`) and 20% of roles (e.g. `Sr. Software Engg`, `HRBP`, `BDE`). 285 distinct department labels and 864 distinct role labels existed for 10 departments and 50 roles. |
| Inconsistent date formats | Joining, Exit and Hiring dates mixed real Excel dates with text in `2023-04-15`, `15/04/2023`, `15-04-2023`, `15-Apr-2023`, `Apr 15, 2023`. Some invalid text dates such as `31/02/2023`. |
| Incorrect capitalization | `male`, `FEMALE`, `ravi kumar`, `ACTIVE`, `yes`, `NON-TRAVEL`. |
| Invalid salary, age, attendance, ratings | Salary of 0, negative or 99,999,999. Age of 0, 5 or 999. Attendance of 105–250% or negative. Ratings of 0, 6 or 99. Also negative hours, leaves and tenure. |
| Extra spaces | Leading, trailing and double spaces in IDs, names, departments, roles and categories (21,618 cells). |
| Incorrect category values | `Maybe` for Overtime, `Unknown` for Gender or Education, `Sometimes` for Travel, `Social Media` as a source. |
| Numbers stored as text | `6,50,000`, `INR 650000`, `₹650000`, `94.5%`. |
| Logical conflicts | Status, Attrition and Exit_Date disagreeing. Exit dates before joining or in the future. Wrong Year values. |

## 4. Cleaning steps applied (in order)

1. **Blanks and whitespace.** Placeholder text (`NA`, `N/A`, `null`, `-`, `?`, `Not Available`, `None`) was turned into true blanks. Leading, trailing and repeated spaces were removed. 30,669 blank or placeholder cells were identified in non-exit columns before cleaning.
2. **IDs and names.** Employee_ID was trimmed and upper-cased (so `emp100245 ` becomes `EMP100245`). Names were converted to Title Case (8,387 names re-cased).
3. **Category standardization.** Each categorical column was mapped to one canonical list using lookup tables (abbreviation expansion such as `Sr.` to Senior and `Engg` to Engineer, case and punctuation normalization, plus fuzzy matching for typos like `Oprations`). 113,295 category values were changed. Unknown or invalid labels (e.g. `Maybe`, `Unknown`) became blank and were handled in step 9. Results: 10 departments and 50 job roles.
4. **Dates.** All three date columns were parsed from every format into true Excel dates shown as `yyyy-mm-dd`. 291 Hiring_Date values were unparseable text (e.g. `00/00/0000`) and were rebuilt in step 8.
5. **Numbers stored as text.** Currency symbols, `INR`, commas and `%` were stripped and values converted to numbers (926 salary, 876 hike and 762 attendance cells).
6. **Validation.** Values outside valid ranges were set to blank and then imputed: 6,368 values in total. Ranges: Age 18–65, Salary ₹1.5 lakh–₹80 lakh, Attendance 40–100, Performance and Manager rating 1–5, other satisfaction scores 1–4, Work hours 30–80, Leaves 0–60, Training hours 0–200, Distance 1–100 km, Time to hire 1–180 days, Year 2021–2025.
7. **Duplicates and Employee_ID uniqueness.** After normalization, duplicates were detected on Employee_ID. For each ID the most complete record was kept and the others dropped. **2,500 rows were removed**, leaving 100,000 unique Employee_IDs.
8. **Department, role and date logic.** 1,246 missing departments were filled from the job role. 1,011 missing roles were filled with the most common role in the department. In 2 rows both were missing and the role with the closest typical salary was used. Hiring_Date was rebuilt from Time_To_Hire_Days where unusable (1,252 rows), and Time_To_Hire_Days was recalculated as `Joining_Date − Hiring_Date`.
9. **Employment_Status / Exit_Date / Attrition consistency.** Each employee has three signals: Exit_Date present, a status that is not Active, and Attrition = Yes. Two or more signals mean the employee has left. 1,643 conflicts were resolved this way. Then:
   - Active employees get a blank Exit_Date, Attrition = No and Exit_Reason = `Not Applicable`.
   - Exited employees get Attrition = Yes and a valid Exit_Date between joining and 31 Dec 2025.
   - 346 missing, pre-joining or future exit dates were rebuilt from Joining_Date plus Years_At_Company.
   - Status was corrected where it contradicted the evidence (2,087 rows), using the exit reason to choose Resigned, Terminated or Retired.
   - 639 missing exit reasons were filled (`Retirement` for retirees, otherwise `Not Specified`).
10. **Derived fields recomputed.** Years_At_Company and Year were recalculated from the dates, so they cannot contradict them. Experience_Years was forced to be at least Years_At_Company, and Age at least 18 + Experience_Years.
11. **Missing numeric values.** Filled with group medians:
    - Salary by job role and experience band
    - Hike % by performance rating
    - Bonus from the typical bonus-to-salary ratio for the performance rating
    - Experience by job role
    - Age from education start age plus experience
    - Ratings, hours, attendance, leaves and training by department
    - Distance by overall median
12. **Missing categorical values.** Gender and Marital_Status became `Not Specified` (2,403 cells) rather than being guessed. Education was filled with the job role's most common value. Overtime was inferred from weekly hours (over 45 means Yes). Promotion defaults to No, Business_Travel to Travel_Rarely and Recruitment_Source to `Other`.
13. **Final checks.** Automated tests on the clean file passed: unique IDs, no blanks except Exit_Date for active employees, all values in range, Status/Exit_Date/Attrition/Exit_Reason aligned, exit after joining and not after 31 Dec 2025, hiring before joining, and every role under its correct department.

## 5. Things to be aware of
- Values filled by imputation are statistical estimates, not original facts. About 1–2% of cells per column were imputed, so treat them as approximate in any analysis.
- Exit_Date is intentionally blank for the 78,000 active employees. Blank means not applicable, not missing.
- All data is synthetic. Names are fictional and any resemblance to real people is coincidental.
