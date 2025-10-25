#  HR Analytics Dashboard | Power BI

###  Data-Driven Insights for Workforce Retention

The **HR Analytics Dashboard** is an interactive Power BI report designed to analyze employee attrition trends, identify key drivers of turnover, and support data-driven HR decision-making.  
Using Power Query transformations and DAX-based KPIs, this dashboard converts raw employee data into actionable insights on workforce demographics, performance, and compensation.

---

##  Project Overview

Employee attrition impacts productivity, morale, and hiring costs.  
This dashboard provides a comprehensive overview of employee demographics, job performance, and compensation to reveal hidden attrition patterns and help HR leaders take preventive action.

**Key Business Questions Addressed:**
- What is the overall employee attrition rate?
- Which departments and education levels show the highest turnover?
- How do salary hikes, age, and performance ratings influence attrition?
- What actionable insights can HR derive to improve retention?

---

##  Dashboard Summary

| Metric | Value |
|--------|--------|
| **Total Employees** | 43 |
| **Active Employees** | 37 |
| **Attrition Count** | 6 |
| **Attrition Rate** | **13.95%** |
| **Average Age** | 37.88 years |

---

##  Visuals & Features

| Visualization | Insight |
|----------------|----------|
| **Overall KPIs** | Displays key workforce indicators — total employees, attrition rate, and average age. |
| **Attrition by Age Group** | Equal attrition distribution across three age categories. |
| **Attrition by Education** | Employees with an *Associate’s Degree* exhibit the highest attrition (2 cases). |
| **Attrition by Performance Rating** | Most attrition cases (5 of 6) are from employees rated “3”. |
| **Attrition by Salary Hike (%)** | Attrition occurs mainly among employees with 11–17% salary hikes. |
| **Attrition by Department** | 100% attrition observed in the **HR department**. |
| **Attrition by Job Role** | All attrition cases occurred within HR roles (6 of 6). |
| **Interactive Filters** | Gender (Male/Female) and Department filters for focused exploration. |

---

##  Tools & Technologies

- **Microsoft Power BI**
- **Power Query (ETL)**
- **DAX (Data Analysis Expressions)**
- **Microsoft Excel (Data Source)**
- **Data Modeling & Relationship Mapping**

---

##  Dataset Description

Source File: `HR Data.xlsx`

| Column | Description |
|---------|-------------|
| `EmployeeID` | Unique ID for each employee |
| `Age` | Age of the employee |
| `Gender` | Male or Female |
| `Department` | Department of employment |
| `Education` | Highest qualification achieved |
| `PerformanceRating` | Annual employee performance score |
| `PercentSalaryHike` | Yearly salary hike percentage |
| `Attrition` | Indicates whether the employee left the company (Yes/No) |

---

##  Key Insights

- **Overall Attrition Rate:** 13.95% (6 of 43 employees).  
- **Department Impact:** All attrition cases are within the HR department.  
- **Education Factor:** Highest attrition observed for *Associate’s Degree* holders.  
- **Performance Factor:** 83% of attrition cases are among employees rated “3”.  
- **Salary Hike Factor:** Employees with 11–17% salary hikes show increased turnover.  
- **Demographics:** Average employee age is approximately **38 years**, with balanced gender distribution.

---

##  How to Use

1. Download the repository and open the file `HR_Attrition_DB.pbix` in **Power BI Desktop**.  
2. Connect or refresh the data source (`HR Data.xlsx`).  
3. Explore the dashboard using slicers for **Gender** and **Department**.  
4. Hover over charts and visuals for tooltips and deeper insights.  
5. Export visuals or insights as reports or PDFs for presentations.

---

##  Dashboard Preview

![Screenshot 1](Screenshot%202025-10-25%20213426.png)
![Screenshot 2](Screenshot%202025-10-25%20213448.png)

> *This dashboard snapshot showcases key HR metrics, attrition breakdowns, and education-based insights.*

---

##  Learnings & Outcomes

- Built a complete **ETL-to-Visualization pipeline** using Power BI and Excel.  
- Created **custom DAX measures** for Attrition Rate, Active Employees, and KPIs.  
- Designed a clean, professional layout optimized for HR data storytelling.  
- Gained deeper understanding of **people analytics** and HR performance metrics.

---

##  Author

**Sourav Kumar**  
 Bangalore, India  
 [souravmail003@gmail.com](mailto:souravmail003@gmail.com)  
 [LinkedIn](https://linkedin.com/in/sourav-kumar-5814341b8)

---

##  Tags

`#PowerBI` `#HRAnalytics` `#DataAnalytics` `#DashboardDesign`  
`#AttritionAnalysis` `#BusinessIntelligence` `#PeopleAnalytics`

---

##  License

This project is created for **educational and portfolio** purposes.  
You are welcome to fork, adapt, and reuse it with proper attribution.

