# PEOPLE 360° — HR & Workforce Intelligence Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-185943?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-123D34?style=flat-square)
![HR Analytics](https://img.shields.io/badge/Domain-HR%20Analytics-4C8D73?style=flat-square)

## Project Overview

**PEOPLE 360°** is a three-page interactive Power BI report designed to explore workforce composition, employee attrition, compensation, recruitment, performance, and training within a single analytics environment.

The project brings together 11 source tables and more than one million records. It combines Power Query transformations, relational data modelling, DAX measures, and a consistent forest-green visual theme to present HR metrics in an accessible executive reporting format.

The objective is to help HR teams and business stakeholders explore workforce patterns, compare departments, and identify areas that may require further investigation.

---

## Project at a Glance

| Metric | Details |
| :--- | :--- |
| Report pages | 3 |
| Source tables | 11 (5 dimension and 6 fact tables) |
| Source records | 1,059,498 |
| Employees | 50,000 |
| Recruitment candidates | 500,000 |
| DAX measures | 26 |
| KPI cards | 14 |
| Analytical visuals | 12 |
| Recruitment data period | 2022–2025 |
| Reporting tool | Microsoft Power BI Desktop |

---

## Dashboard Pages

### 01 — HR & Workforce Overview

An executive summary of the organization's workforce, demographic composition, employment status, and experience profile.

**Key indicators**

- Total Employees: 50,000
- Active Employees: 48,006
- Inactive Employees: 1,994
- Active Employee Rate: 96.01%
- Average Tenure: 10.26 years
- Average Experience: 12.77 years

**Visual analysis**

- Employee distribution by department
- Gender diversity
- Employee tenure distribution
- Employee distribution by job level

Interactive slicers: Department, Location, and Job Level.

![HR and Workforce Overview](Workforce_Overview.png)

[View full screenshot](Workforce_Overview.png)

---

### 02 — Attrition & Compensation

An analytical view of recorded employee departures, compensation totals, and pay composition across the organization.

**Key indicators**

- Attrition Employees: 8,000
- Attrition Share: 16.00%
- Total Compensation: 165.30 billion
- Average Compensation: 3.31 million
- Total Bonus

**Visual analysis**

- Attrition heatmap using a conditionally formatted matrix
- Compensation versus attrition scatter chart
- Attrition reasons using a treemap
- Pay structure by job level using a 100% stacked bar chart

Interactive slicers: Department, Location, and Job Level.

![Attrition and Compensation Analytics](Attrition_Compensation.png)

[View full screenshot](Attrition_Compensation.png)

---

### 03 — Talent & Performance Analytics

A consolidated view of recruitment activity, employee performance, promotions, and learning outcomes.

**Key indicators**

- Total Candidates: 500,000
- Joined Candidates: approximately 40,000
- Joined or Retained Share: 13.01%
- Average Performance Rating: 3.58 out of 5
- Promoted Employees: approximately 12,000
- Training Completion Rate: 92.01%

**Visual analysis**

- Recruitment stage distribution using a funnel chart
- Monthly recruitment trend using an area chart
- Training completion using a gauge chart
- Performance rating distribution using a column chart

Interactive slicers: Department, Location, and Year. The Year slicer applies to recruitment data.

![Talent and Performance Analytics](Talent_Performance.png)

[View full screenshot](Talent_Performance.png)

---

## Project Demonstration

[Watch the dashboard walkthrough](YOUR_VIDEO_LINK_HERE)

The walkthrough showcases the three report pages, KPI cards, interactive filters, page navigation, and analytical visuals.

---

## Dataset & Data Model

The report uses a dimensional model with shared employee, department, location, job level, and date information.

| Dimension Tables | Fact Tables |
| :--- | :--- |
| DimDate | FactAttrition |
| DimDepartment | FactCompensation |
| DimEmployee | FactPerformance |
| DimJobLevel | FactRecruitment |
| DimLocation | FactTraining |
| — | FactWorkforce |

The model uses employee identifiers and organizational keys to support workforce analysis. A dedicated date dimension supports recruitment reporting, and a separate `_Measures` table organizes the report's DAX calculations.

### Data Preparation

Power Query was used to prepare the source data through:

- Data type standardization and text cleaning using Trim and Clean
- Column profiling and checks for missing values, errors, and duplicate keys
- Calendar enrichment with MonthName, DayName, and YearMonth
- Creation of TotalCompensation, EmployeeStatus, and TenureGroup columns
- Preservation of legitimate missing recruitment identifiers and repeated records where unique event identifiers are unavailable

### DAX Measures

The report contains 26 measures covering employee headcount, employment status, attrition share, compensation, recruitment, promotions, and training completion.

Selected calculations include:

```dax
Total Employees =
DISTINCTCOUNT('DimEmployee'[EmployeeID])
```

```dax
Attrition Share =
DIVIDE([Attrition Employees], [Total Employees], 0)
```

```dax
Training Completion Rate =
DIVIDE([Completed Training], [Total Training Records], 0)
```

---

## Key Observations

- **Workforce:** 96.01% of employees are marked as active in the workforce table.
- **Gender diversity:** The overview reports a workforce composition of 60.78% male and 39.22% female employees.
- **Attrition:** Better salary and relocation are the two most frequently recorded reasons for departure.
- **Talent acquisition:** The recruitment dataset contains 500,000 candidate records across five reported stages.
- **Performance:** Ratings of 3 and 4 account for the largest groups of performance records.
- **Learning and development:** The overall training completion rate is 92.01%.

These observations reflect the displayed, unfiltered report metrics and should be interpreted within the limitations of the source data.

---

## Dashboard Design

The report follows a custom **forest green and ivory** design system, with a featured KPI card, coordinated icons, consistent typography, and manual page navigation.

| Design Element | Color |
| :--- | :--- |
| Header and featured cards | `#123D34` |
| Primary chart color | `#185943` |
| Secondary chart color | `#9BBEAC` |
| Active navigation and highlights | `#D9F3B7` |
| Canvas theme | `#F2F5F1` |
| Card background | `#FFFFFF` |

The three pages use a 16:9 canvas and a shared visual identity while introducing different chart types for each analytical area.

---

## Tools & Skills

| Tool | Application |
| :--- | :--- |
| Power BI Desktop | Interactive reporting and dashboard development |
| Power Query | Data cleaning, transformation, and profiling |
| DAX | Calculated measures and KPI development |
| Data Modelling | Relationships and dimensional analysis |
| Data Visualization | Matrix heatmap, scatter, treemap, funnel, gauge, and other visuals |
| GitHub | Project documentation and portfolio presentation |

---

## Data Interpretation Notes

- Attrition Share represents recorded attrition employees relative to total employees. It is not an annual attrition rate because exit dates are unavailable.
- Attrition records and workforce active/inactive flags are separate source indicators and do not fully reconcile.
- Recruitment stages represent the recorded distribution of candidates, not a tracked historical conversion funnel.
- Performance and training data do not include event dates; date-based reporting is limited to recruitment.
- Compensation values are presented in the dataset's numeric units because a currency is not specified.

---

## Getting Started

1. Download `HR_Workforce_Intelligence.pbix` from this repository.
2. Open the file in Microsoft Power BI Desktop.
3. Use the top navigation buttons to explore all three report pages.
4. Apply the available slicers to interact with the visuals.
5. If refreshing the report, update the source file paths in Power Query to point to your local dataset files.

---

## Author

**Swayam Vekariya**

Data Analytics | Power BI | SQL | Python | Excel

This project demonstrates an end-to-end HR analytics workflow, from raw data preparation and modelling to DAX calculations, visual reporting, and business-focused interpretation.

---

*PEOPLE 360° — Turning workforce data into meaningful business insights.*
