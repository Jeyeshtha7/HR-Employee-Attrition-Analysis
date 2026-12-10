# HR-Employee-Attrition-Analysis

## Project Overview

Employee attrition is a major challenge for organizations because it affects workforce stability, recruitment costs, productivity, and employee engagement.

This project analyzes the IBM HR Analytics Employee Attrition dataset to identify patterns and factors associated with employee turnover. Using SQL, Python, and Power BI, the project explores workforce characteristics, calculates attrition rates, and presents insights through an interactive HR analytics dashboard.

The goal is to help HR teams understand employee attrition trends and make data-driven employee retention decisions.

## Business Objectives

- Calculate the overall employee attrition rate.
- Identify departments and job roles with higher attrition.
- Analyze the relationship between overtime and employee turnover.
- Examine attrition patterns across age groups and income levels.
- Investigate the association between job satisfaction and attrition.
- Build an interactive dashboard to communicate key workforce metrics.

## Dataset

**Dataset:** IBM HR Analytics Employee Attrition & Performance

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data cleaning and exploratory data analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| SQL (SQLite) | Data querying and business analysis |
| Power BI | Interactive dashboard development |

## Project Workflow

### 1. Data Cleaning and Preparation
- Loaded and explored the HR dataset using Pandas.
- Checked data types, missing values, and duplicate records.
- Identified employee identifiers and constant-value columns.
- Prepared the dataset for further analysis.

### 2. Exploratory Data Analysis (Python)
Performed exploratory analysis to investigate:
- Overall employee attrition distribution.
- Attrition by department and job role.
- Attrition across overtime categories.
- Age-group and monthly-income patterns.
- Years at company and promotion history.
- Job satisfaction and distance-from-home patterns.

### 3. SQL Analysis

Used SQL queries to answer business questions, including:

- What is the total number of employees?
- How many employees left the organization?
- What is the overall attrition rate?
- Which departments have higher attrition?
- Which job roles experience higher employee turnover?
- Is overtime associated with employee attrition?
- How does attrition vary across age and income groups?
- How do business travel, job satisfaction, and tenure relate to attrition?

SQL concepts used:
- SELECT and WHERE
- GROUP BY and ORDER BY
- COUNT() and SUM()
- CASE WHEN
- Aggregate functions
- Conditional aggregation
- ROUND()

### 4. Power BI Dashboard

Developed an interactive HR analytics dashboard to visualize employee attrition patterns.

**Key Dashboard Components:**

**KPI Cards**
- Total Employees
- Employees Left
- Employees Stayed
- Attrition Percentage

**Visualizations**
- Employee attrition by department.
- Employee attrition by job role.
- Attrition by overtime.
- Attrition across age groups.

**Interactive Filters**
- Department
- Job Role
- Gender

The dashboard enables users to explore workforce trends through interactive filtering and visual analysis.

## Key Metrics

Based on the original IBM HR Analytics dataset:

| Metric | Value |
|---|---:|
| Total Employees | 1,470 |
| Employees Left | 237 |
| Employees Stayed | 1,233 |
| Overall Attrition Rate | 16.12% |


## Business Recommendations

Based on the analysis, HR teams can use the findings to:

- Investigate departments and job roles with relatively high attrition.
- Review overtime policies and employee workload distribution.
- Strengthen employee engagement and satisfaction initiatives.
- Examine career development and promotion opportunities.
- Develop targeted employee retention strategies.
- Monitor attrition trends regularly using HR analytics dashboards.

## Project Structure

```text
HR-Employee-Attrition-Analysis/
│
├── data/
│   └── HR_Attrition_Analysis.csv
│
├── SQL/
│   └── attrition_analysis.sql
│
├── Python/
│   └── HR_Attrition_Analysis.ipynb
│
├── PowerBI/
│   ├── HR_Employee_Attrition_Analysis.pbix
│   └── dashboard_screenshot.png
│
└── README.md
```

## How to Run the Project

1. Download the dataset from Kaggle.
2. Open the Python notebook in Google Colab or Jupyter Notebook.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib
```

4. Run the notebook to perform data cleaning and exploratory analysis.
5. Import the dataset into SQLite and execute the SQL analysis queries.
6. Open the Power BI `.pbix` file in Power BI Desktop.
7. Interact with the dashboard using the available slicers and visualizations.
