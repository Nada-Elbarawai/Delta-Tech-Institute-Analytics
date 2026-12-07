# Delta Tech Institute – Educational Data Analytics

## Project Overview

Delta Tech Institute is an educational data analytics project focused on analyzing student enrollment, academic performance, attendance, and financial activity across multiple academic terms.

The project uses Microsoft Power BI to integrate student profiles, course information, and term-based enrollment records into an interactive analytical report. It transforms educational and financial data into meaningful insights to support academic monitoring, administrative evaluation, and data-driven decision-making.

## Business Objectives

- Monitor student enrollment trends across academic terms.
- Analyze student distribution by governorate, program, and gender.
- Evaluate academic performance through scores, grades, pass rates, and attendance.
- Compare academic outcomes across programs, instructors, and terms.
- Analyze tuition fees, collected payments, outstanding balances, and collection performance.
- Integrate and validate newly added academic-term data through Power BI refresh.

## Dataset Overview

The project consists of student and course reference datasets, together with enrollment records collected across five academic terms.

| Dataset | Description |
|---|---|
| Students | Student profiles, gender, governorate, program, intake term, and scholarship percentage |
| Courses | Course information, programs, credit hours, levels, and instructors |
| Enrollments | Student enrollment records, attendance, academic scores, status, and financial information |

**Academic Terms:** 2024_Spring, 2024_Fall, 2025_Spring, 2025_Fall, and 2026_Spring.

**Currency:** Egyptian Pound (EGP)

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Cleaning & Transformation
- Data Modeling
- Folder Connector
- KPI Development
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Intelligence

## Project Workflow

1. **Data Understanding:** Explored student, course, and enrollment datasets and reviewed their structure and analytical purpose.
2. **Data Quality Assessment:** Reviewed duplicate enrollment IDs, inconsistent status values, course codes, attendance formats, and null values.
3. **Data Cleaning & Preparation:** Removed exact duplicate Enrollment ID records, standardized status values, applied Trim and Uppercase to course codes, converted Spring 2025 attendance values, and standardized gender labels.
4. **Data Integration:** Used the Folder Connector to combine academic-term enrollment files into one consolidated dataset while retaining the source file name for term analysis.
5. **Data Modeling:** Structured the model around a consolidated Enrollments fact table, supported by Students and Courses dimension tables.
6. **KPI Development:** Developed analytical measures to monitor student activity, academic outcomes, and financial performance.
7. **Exploratory Data Analysis:** Investigated enrollment trends, academic performance, attendance, instructor comparisons, and financial indicators.
8. **Dashboard Development:** Built interactive Power BI report pages to communicate findings and support management monitoring.
9. **Data Refresh Validation:** Added the 2026_Spring enrollment file and refreshed the model to incorporate the new academic term.

## Key Performance Indicators (KPIs)

- Total Students
- Total Enrollments
- Withdrawal Rate
- Overall Pass Rate
- Average Score
- A Grade Share
- Attendance & Academic Performance
- Net Fees
- Collected Amount
- Outstanding Amount
- Collection Rate
- Collection Growth

## Dashboard Preview

### 1. Executive Overview

![Executive Overview](Dashboard_Visuals/OverView.png)

### 2. Academic Performance Overview

![Academic Performance Overview](Dashboard_Visuals/Academic%20Performance%20Overview.png)

### 3. Academic Performance Analysis

![Academic Performance Analysis](Dashboard_Visuals/Academic%20Performance%20Analysis.png)

### 4. Financial Analysis

![Financial Analysis](Dashboard_Visuals/Financial.png)

### 5. 2026 Spring – New Term Overview

![2026 Spring New Term Overview](Dashboard_Visuals/2026%20Spring%20%E2%80%93%20New%20Term%20Overview.png)

## Key Business Insights

- **Attendance & Academic Performance:** Students with 90%+ attendance achieved an average score 13.32 points higher than students with attendance below 70%.
- **Program Performance:** Software Engineering – 2026_Spring recorded the lowest pass rate in the Program × Term analysis, at 53.85%.
- **Instructor Performance:** Dr. Sherif Lotfy recorded the highest displayed instructor pass rate at 91.92%, while Mr. Walid Farouk recorded the lowest at 45.30%.
- **Gender Analysis:** Female students recorded a 74.10% pass rate compared with 72.96% for male students, a difference of 1.14 percentage points.
- **Financial Performance:** The reported overall collection rate was 90.08%.
- **Fall-Term Collection Comparison:** Collected fees were approximately EGP 17 million in 2024_Fall and EGP 8 million in 2025_Fall.
- **Collection Growth:** The calculated change in collected fees between 2024_Fall and 2025_Fall was -52.38%.

## 2026_Spring – New Term Integration

A new academic-term enrollment file was added to the Terms folder and incorporated into the Power BI model through the Folder Connector refresh process.

After refreshing the model and selecting 2026_Spring with Program set to All, the report displayed:

| KPI | Result |
|---|---:|
| Total Students | 420 |
| Total Enrollments | 840 |

These results establish a baseline for monitoring student and enrollment activity in the new academic term.

## Business Recommendations

- **Improve Academic Follow-up:** Monitor attendance and identify students with attendance below 70% for timely academic support.
- **Review Program Performance:** Investigate the Software Engineering – 2026_Spring pass rate and identify potential academic support needs.
- **Evaluate Instructor Performance:** Review class-level context, identify development needs, and share effective teaching practices where appropriate.
- **Monitor Academic Outcomes:** Continue tracking pass rates across programs, terms, and student groups.
- **Improve Fee Collection:** Investigate the decline in collected fees between 2024_Fall and 2025_Fall by reviewing enrollment volume, fee amounts, payment timing, and collection follow-up.
- **Track New-Term Performance:** Use the 2026_Spring student and enrollment totals as a baseline for future monitoring.

## Project Resources & Downloads

Access the project files and supporting materials:

| Resource | Description | Link |
|---|---|---|
| Power BI Dashboard | Interactive educational analytics dashboard | [View / Download Dashboard](Dashboard.pbix) |
| Project Documentation | Detailed project workflow, data preparation, data modeling, and analysis methodology | [View Project Documentation](Project%20Documentation.docx) |
| Business Insights & Recommendations | Key findings, business implications, and recommended actions | [View Business Insights](Business_Insights.docx) |
| Dataset | Source datasets used for student, course, and enrollment analysis | [Download Dataset](Dataset.rar) |
| Dashboard Visuals | Screenshots of all dashboard pages | [View Dashboard Screenshots](Dashboard_Visuals/) |

## Conclusion

This project demonstrates how educational data can be transformed into actionable insights through data integration, preparation, modeling, KPI development, and interactive Power BI reporting.

By combining student, academic, and financial information into a consolidated analytical view, the project supports educational performance monitoring, financial follow-up, and data-driven decision-making at Delta Tech Institute.
