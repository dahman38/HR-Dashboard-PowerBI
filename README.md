# HR Dashboard - Power BI Analytics Project

A comprehensive interactive Power BI dashboard analyzing employee attrition patterns, department performance, and workforce demographics across an organization of 1,403 employees.

## Table of Contents

- [Project Overview](#project-overview)
- [Business Questions Addressed](#business-questions-addressed)
- [Dataset Overview](#dataset-overview)
- [Data Preparation & Cleaning](#data-preparation--cleaning)
- [Dashboard Components](#dashboard-components)
- [Key Insights](#key-insights)
- [Technical Stack](#technical-stack)
- [How to Use](#how-to-use)
- [Files in This Repository](#files-in-this-repository)
- [Learning Outcomes](#learning-outcomes)

---

## Project Overview

This HR Dashboard project demonstrates practical Power BI skills applied to real-world human resources analytics. The dashboard provides executives, HR managers, and department leads with actionable insights into workforce composition, attrition trends, and departmental performance metrics. The project emphasizes clean data transformation using Power Query and dynamic DAX calculations to create an interactive analytical experience.

**Project Scope:**
- 1,403 total employee records analyzed
- 1,176 active employees and 227 employee attrition cases
- 8 departments tracked across multiple metrics
- Multiple demographic and performance dimensions

---

## Business Questions Addressed

This dashboard was built to answer three core business questions:

### 1. Understanding Employee Attrition Patterns and Reasons

The organization needed to understand where and why employees are leaving. The dashboard reveals:
- Overall attrition rate: **16.2%** across the organization
- Attrition breakdown by department, salary slab, job role, and employee satisfaction levels
- High-risk segments: Laboratory Technicians (59 attritions) and Sales Executives (55 attritions) show elevated turnover
- Salary impact: Employees in the 6-10 LPA salary band experience 397 attrition cases, representing a significant retention risk

### 2. Analyzing Department-Level Performance and Staffing

Understanding departmental composition and efficiency:
- **Administration:** 400 employees, 83 attritions (20.75%)
- **Operations:** 510 employees, 29 attritions (5.7%)
- **Sales:** 204 employees, 43 attritions (21.1%)
- **IT:** 163 employees, 9 attritions (5.5%)
- **Marketing:** 64 employees, 50 attritions (78.1%)
- **Human Resources:** 39 employees, 9 attritions (23.1%)
- **Finance:** 23 employees, 4 attritions (17.4%)

Operations and IT demonstrate strong retention, while Marketing shows concerning attrition levels.

### 3. Job Satisfaction and Employee Engagement Metrics

The dashboard correlates satisfaction levels with attrition outcomes:
- Satisfaction ratings are tracked across four levels (1-4) for each job role
- Laboratory Technicians show mixed satisfaction with 21 out of 80 cases at satisfaction level 3
- Sales Executives have 18 out of 55 attrition cases at satisfaction level 3
- The dashboard enables HR to identify which roles and departments need engagement interventions

---

## Dataset Overview

**Data Source:** HR_Analytics-4.csv (1,480 employee records + 1 header row)

**Key Dimensions:**

| Category | Fields |
|----------|--------|
| **Employee Identification** | EmpID, EmployeeNumber, EmployeeCount |
| **Demographics** | Age, AgeGroup, Gender, MaritalStatus |
| **Organization** | Department, JobRole, JobLevel, BusinessTravel |
| **Compensation** | MonthlyIncome, DailyRate, HourlyRate, SalarySlab, SalaryHike % |
| **Employment** | YearsatCompany, YearsinCurrentRole, YearsSincePromotion, YearsWithCurrManager |
| **Performance** | PerformanceRating, JobInvolvement, TrainingsLastYear |
| **Satisfaction** | EnvironmentSatisfaction, JobSatisfaction, RelationshipSatisfaction, WorkLifeBalance |
| **Attrition** | Attrition (Yes/No), Education, EducationField, DistanceFromHome, NumCompaniesWorked |

**Age Groups:** 18-25, 26-35, 36-45, 46-55, 55+

**Salary Slabs:** 0-3 LPA, 3-6 LPA, 6-10 LPA, 10+ LPA

---

## Data Preparation & Cleaning

All data transformations were performed in **Power Query** to ensure data quality and consistency before visualization.

### Cleaning Steps Applied:

1. **Changed Data Types**
   - Automatically detected and applied appropriate data types (text, numbers, dates, whole numbers)
   - Ensured Power BI recognized numeric and categorical fields correctly

2. **Sorted and Removed Null Values**
   - Sorted rows in ascending order to consolidate null/missing values at the top
   - Removed all top rows containing null values to eliminate incomplete records
   - Preserved data integrity while cleaning

3. **Standardized Business Travel Values**
   - Identified inconsistent formatting: "Travel_Rarely" (underscore) vs. "Travel-Frequently" vs. "Non-Travel"
   - Replaced "Travel_Rarely" with "TravelRarely" to unify formatting across the column
   - Ensured consistent categorical values for accurate grouping and filtering

4. **Added Conditional Columns**
   - Created derived metrics to support dashboard calculations
   - Prepared calculated fields for advanced analytics

5. **Renamed Columns**
   - Standardized column naming conventions for clarity
   - Ensured column names are descriptive and follow best practices

---

## Dashboard Components

The HR Dashboard is built around six primary KPI cards and eight analytical visualizations, organized by business question:

### KPI Summary Section (Top)
Provides at-a-glance metrics with interactive filters:

- **Total Employees:** 1,403K (total workforce count)
- **Active Employees:** 1K (currently employed)
- **Attrition Count:** 227 (total employee departures)
- **Attrition Rate %:** 16.2% (proportion of workforce lost)
- **Average Age:** 37 years (workforce age profile)
- **Average Experience:** 7 years (tenure and institutional knowledge)

**Interactive Filters:**
- Gender filter: Select all, Female, or Male
- Age Group filter: Segment by 18-25, 26-35, 36-45, 46-55, 55+

### Analytical Visualizations

**1. Department Selector (Left Panel)**
- Interactive filter to drill down into specific departments
- Options: All departments or select individual departments (Administration, Finance, Human Resources, IT, Marketing, Operations, Sales)
- Updates all dashboard visuals dynamically

**2. Attrition by Department (Donut Chart)**
- Visual breakdown of attrition cases by department
- Shows both count and percentage distribution
- Identifies departments with highest attrition: Administration (37%), Sales (22%), Operations (13%)

**3. Attrition by Salary Slab (Horizontal Bar Chart)**
- Reveals correlation between compensation and turnover
- 6-10 LPA band shows highest attrition (397 cases)
- Salary impact on retention is clearly visible

**4. Attrition by Job Role & Satisfaction (Matrix/Table)**
- Cross-tabulation of job roles with satisfaction levels (1-4 scale)
- Shows total attrition per role
- Laboratory Technician (59), Sales Executive (55), and Research Scientist (44) are top attrition roles
- Satisfaction level 3 frequently associated with attrition

**5. Age Group Distribution (Column Chart)**
- Employee count by age group (26-35 is largest segment)
- Shows workforce age structure and composition
- Helps identify generational representation

**6. Attrition by Gender (Pie Chart)**
- 60% male (841 employees), 40% female (562 employees)
- Gender-based attrition patterns visible
- Supports diversity and inclusion analysis

**7. Attrition Trend by Experience (Line Chart)**
- Shows attrition count across years of experience (0-40+ years)
- Peak attrition occurs at 0-1 years of experience
- Identifies onboarding and early-tenure retention risks

**8. Department-Employees Count (Horizontal Bar Chart)**
- Total headcount per department (right side)
- Operations (510), Administration (400), Sales (204), IT (163), Marketing (64), Human Resources (39), Finance (23)
- Provides context for interpreting attrition percentages

---

## Key Insights

### Critical Findings:

**Attrition Hotspots:**
- Marketing department shows disproportionately high attrition relative to size (50 out of 64 employees)
- Laboratory Technician and Sales Executive roles are primary attrition sources
- Early-career employees (0-3 years tenure) experience highest turnover

**Compensation Patterns:**
- 6-10 LPA salary band accounts for 397 of 227 total attrition cases (highest risk segment)
- Salary progression and career advancement opportunities may need review

**Satisfaction Correlation:**
- Satisfaction level 3 frequently appears in attrition cases
- Employees with moderate satisfaction show increased departure risk
- Job involvement and work-life balance are critical retention drivers

**Department Performance:**
- Operations and IT maintain strong retention despite large headcounts
- Administration and Sales show moderate-to-high attrition despite organizational importance
- Finance maintains low attrition with smaller, stable team

**Demographic Insights:**
- 26-35 age group represents the largest workforce segment
- Gender distribution: 60% male / 40% female
- Average employee age is 37 years with 7 years average experience

---

## Technical Stack

| Component | Technology |
|-----------|-----------|
| **Business Intelligence Tool** | Microsoft Power BI Desktop |
| **Data Source** | CSV file (1,403 employee records) |
| **Data Transformation** | Power Query (M Language) |
| **Calculations & Metrics** | DAX (Data Analysis Expressions) |
| **Visualization Types** | KPI cards, donut charts, bar charts, matrices, line charts, pie charts |
| **Interactivity** | Slicers (Gender, Age Group, Department) |

### DAX Formulas Used:

**Attrition Rate % Calculation:**
```dax
Attrition Rate % = DIVIDE(SUM('HR_Analytics-4'[AttritionCount]), SUM('HR_Analytics-4'[EmployeeCount]), 0)
```
This formula divides total attrition count by total employee count, with a default value of 0 to handle division by zero scenarios.

---

## How to Use

### Prerequisites:

- **Microsoft Power BI Desktop** (free version available at https://powerbi.microsoft.com/desktop/)
- Windows 10 or later, or Mac with supported Power BI version
- Minimum 4GB RAM, 2GB free disk space

### Opening the Dashboard:

1. **Download the Files**
   - Clone or download this repository
   - Locate the file: `HR_dashboard.pbix`

2. **Open in Power BI Desktop**
   - Launch Microsoft Power BI Desktop
   - Click **File > Open** (or Ctrl+O)
   - Navigate to and select `HR_dashboard.pbix`
   - Wait for the file to load (typically 5-10 seconds)

3. **Refresh Data** (if needed)
   - Click **Home > Refresh** to reload data from the source CSV file
   - Ensure the data source path is correctly configured if you move files

### Interacting with the Dashboard:

**Using Filters:**
- **Gender Filter:** Click buttons (Select all / Female / Male) to filter KPIs and visualizations
- **Age Group Filter:** Click age range buttons (18-25, 26-35, 36-45, 46-55, 55+) to segment data
- **Department Selector:** Click department names in the left panel to drill down into specific departments

**Interpreting Visualizations:**
- **Donut/Pie Charts:** Hover over segments to see exact counts and percentages
- **Bar Charts:** Hover to view precise values; charts auto-scale based on filtered data
- **Matrix/Table:** Scroll to explore all job roles and satisfaction combinations
- **Line Chart:** Hover to identify exact attrition counts at each experience level

**Exporting Data:**
- Right-click any visualization > **Export data** to download underlying data as CSV
- Use **File > Print** to export dashboard as PDF for reports or presentations

### Tips for Navigation:

- **Reset Filters:** Click a blank area of the dashboard or use Power BI's filter pane to clear selections
- **Mobile View:** Power BI dashboards can be viewed on tablets/phones through the Power BI app (requires Power BI Service subscription for sharing)
- **Drill-Through:** Some dashboards support drill-through; check if tooltips or navigation options appear on hover

---

## Files in This Repository

```
HR-Dashboard-PowerBI/
├── README.md                          # This file - complete project documentation
├── HR_dashboard.pbix                  # Power BI dashboard file (main deliverable)
├── HR_Analytics-4.csv                 # Source dataset (1,480 employee records)
└── Screenshots/
    ├── dashboard_overview.png         # Full dashboard screenshot
    └── powerquery_steps.png           # Power Query transformation steps
```

### File Descriptions:

**HR_dashboard.pbix**
- Fully formatted Power BI report with all visualizations, calculations, and interactivity
- Ready to open in Power BI Desktop
- Contains all data transformations and DAX formulas
- File size: ~300KB

**HR_Analytics-4.csv**
- Source data file containing 1,480 employee records and 37 attributes
- UTF-8 encoded text file
- Contains headers in first row; data begins in row 2
- Includes both active employees and attrition cases

---

## Learning Outcomes

This project demonstrates proficiency in the following Power BI and data analytics competencies:

**Power BI Skills:**
- Creating interactive dashboards with multiple visualizations
- Implementing slicers and filters for dynamic exploration
- Building KPI cards with accurate business metrics
- Designing user-friendly layouts with logical information hierarchy

**Power Query Mastery:**
- Data type detection and conversion
- Handling missing values and null records
- Standardizing categorical values for consistency
- Adding derived columns for calculated fields

**DAX Proficiency:**
- Writing DIVIDE formulas with error handling
- Creating aggregate calculations (SUM, COUNT)
- Understanding measure vs. calculated column contexts
- Building reusable formulas for business logic

**Data Analysis & Interpretation:**
- Identifying attrition patterns and risk segments
- Correlating satisfaction metrics with employee turnover
- Analyzing departmental performance and staffing efficiency
- Drawing actionable insights from multi-dimensional data

**Dashboard Design:**
- Applying visual hierarchy and user experience principles
- Selecting appropriate chart types for different data dimensions
- Creating responsive, filterable reports
- Balancing aesthetic design with analytical clarity

---

## Author & Portfolio Context

This project is part of a comprehensive data analytics portfolio demonstrating real-world business intelligence capabilities. It showcases the ability to take raw operational data, transform it into clean, structured formats, and present insights through professional, interactive visualizations.

**Related Skills Demonstrated:**
- SQL database design and querying
- Data cleaning and validation
- Statistical analysis and business metrics
- Interactive reporting and storytelling
- Stakeholder communication through dashboards

---

## Future Enhancements

Potential improvements for expanding this project:

- **Predictive Analytics:** Build attrition risk models using machine learning
- **Drill-Through Pages:** Create detailed employee profiles accessible from department and role filters
- **Trend Analysis:** Add month-over-month or year-over-year comparison pages
- **RLS (Row Level Security):** Implement role-based access for managers to see only their department data
- **Integration:** Connect to live HR system database instead of CSV for real-time updates
- **Advanced Metrics:** Calculate tenure-weighted attrition, cost-per-hire, and replacement efficiency ratios

---

## Version History

- **v1.0** (July 2026) - Initial dashboard release with core attrition, department, and satisfaction analytics

---

## License

This project is provided as a portfolio demonstration. Feel free to use, modify, and share for learning and professional purposes.

---

## Contact & Questions

For questions about this project, methodology, or Power BI implementation, please refer to the portfolio repository or reach out through GitHub.

**Happy exploring! 📊**
