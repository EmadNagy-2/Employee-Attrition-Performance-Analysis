# Employee Attrition & Performance Analysis

An interactive Power BI report analyzing hiring, attrition, performance, satisfaction and salary for **1,470 employees**. Built as the graduation project of the **DEPI** program (Junior Data Analyst track), in a team of four.

## Business Problem
Why do employees leave, and how do performance, satisfaction and pay relate to it? The report helps HR see where attrition is concentrated (roles, overtime, tenure, travel) and where performance and satisfaction can improve.

## Dataset
Five CSV files, all used in the model:

| File | Content |
|---|---|
| `Employee.csv` | 1,470 employees |
| `PerformanceRating.csv` | 6,709 performance reviews |
| `EducationLevel.csv` | 5 levels, No Formal Qualifications to Doctorate |
| `RatingLevel.csv` | 5 ratings, Unacceptable to Above and Beyond |
| `SatisfiedLevel.csv` | 5 levels, Very Dissatisfied to Very Satisfied |

## Tools
Power BI · Power Query · DAX · Data Modeling

## Process
1. **Data preparation (Power Query):** connected to the data folder, promoted headers, set data types, merged first and last name, applied Trim, Clean and Capitalize Each Word, and converted `ReviewDate` using the en-US locale.
2. **Modeling and DAX:** star-style model with 10 many-to-one relationships (single direction), a hire calendar and a separate review calendar, and a dedicated `Measures_` table.
3. **Dashboard design:** 4 main pages and 1 drillthrough page, with a shared layout (navigation, slicers, KPI cards) and a single blue palette.
4. **Analysis and recommendations:** insights and recommendations documented in the final report.

## Dashboard Preview

### HR Overview
![HR Overview](Images/Screenshot%202026-12-05%20204021.png)

### Employee Attrition Analysis
![Employee Attrition Analysis](Images/Screenshot%202026-12-05%20204034.png)

### Performance & Satisfaction
![Performance and Satisfaction](Images/Screenshot%202026-12-05%20223716.png)

### Salary & Demographics
![Salary and Demographics](Images/Screenshot%202026-12-05%20204059.png)

### Employee Details (drillthrough)
![Employee Details](Images/Screenshot%202026-12-05%20204134.png)

## Data Model

### Model diagram
![Data model](Images/Screenshot%202026-12-05%20203859.png)

### Relationships
![Relationships](Images/Screenshot%202026-12-07%20152915.png)

### Measures
![Measures](Images/Screenshot%202026-12-05%20203930.png)

## Key Insights

**Attrition**
- Overall attrition is **16.1%** (237 of 1,470 employees).
- Highest attrition by role: Sales Representative **39.8%**, Recruiter **37.5%**, Data Scientist **23.8%**.
- Employees working overtime leave at **30.5%**, against **10.4%** for those who do not.
- Attrition falls with tenure: **29.7%** in years 0-2, **15.1%** in years 3-5, **5.5%** after 6 years.
- Frequent travellers have about **25%** attrition, against 8% for no travel.

**Performance and satisfaction**
- Employees rate themselves higher than their managers do: **3.98 vs 3.47** (self rating is higher in 51.1% of reviews).
- Environment satisfaction (3.87) is clearly higher than job satisfaction (3.43) and work-life balance (3.41).
- Only **50.5%** of the offered training opportunities were taken.

**Salary and demographics**
- Average salary rises with education, from **94.98K** (no formal qualifications) to **154.27K** (doctorate).
- The workforce is young: average age is **28.99**, and about 76% are under 35.

> These findings show associations in the data; they do not prove causes.

## Recommendations
1. Review onboarding, targets and incentives for Sales Representatives.
2. Run exit interviews and a career path review for Recruiters and Data Scientists.
3. Review the frequency of business travel and how it is compensated.
4. Hold rating calibration sessions between managers and employees to narrow the 0.51 rating gap.
5. Raise training uptake, since about half of the offered opportunities go unused.
6. Follow up on job satisfaction, relationships and work-life balance with short regular surveys.

Priority should go to overtime workload and the first two years of employment.

## My Role
**Phase 2: Data Modeling and DAX**
- Built the hire calendar and the review calendar tables.
- Designed the relationships between Employee, PerformanceRating and the lookup tables (including inactive relationships activated with `USERELATIONSHIP`).
- Wrote the measures in the `Measures_` table, for example:

```DAX
Attrition Rate% = DIVIDE ( [Attrition Count], [Hiring] )

Review Coverage % = DIVIDE ( [Reviewed Employees], [Hiring] )

Rating Gap = [Avg Self Rating] - [Avg Manager Rating]
```

- Created the `Age Group` and `Tenure Group` calculated columns used in the charts.

## Team
| Phase | Owner |
|---|---|
| 1. Data preparation | Abd Elmohsen Yasser |
| 2. Modeling and DAX | Emad Nagy |
| 3. Dashboard design | Youssef Hassan |
| 4. Analysis and documentation | Ahmed Salah |

## Repository Structure
```
├── Dashboard/       Power BI report (HR.pbix)
├── Data/            Source CSV files
├── Documentation/   Full project documentation (PDF)
├── Images/          Dashboard screenshots
├── Infographic/     Project infographic (PDF)
└── Presentation/    Project presentation (PPTX)
```

## How to Open
Download `Dashboard/HR.pbix` and open it with Power BI Desktop.
