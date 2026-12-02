# HR Analysis Dashboard

An interactive HR analysis dashboard built in Tableau, analyzing workforce composition, compensation, tenure growth, and leave balances across job roles and gender.

## Overview

This project turns employee-level HR data into a single-screen interactive dashboard, surfacing patterns in staffing, pay equity, age distribution, and leave liability across the organization.

## Dashboard Components

1. **Who Works With Us** – Horizontal bar chart of headcount by job title (Packaging Associate, Production Operator, Sales Representative, Quality Control, Chocolatier, Research Analyst, Product Manager, Research Scientist, Marketing Specialist, Marketing Manager)
2. **Gender Split of Staff** – Pie chart showing overall male/female headcount (73 Male / 88 Female)
3. **Sales & Marketing People Have High Leave Balances** – Table comparing average leave balance and count of staff with above-average leave, by job title and gender
4. **Who Gets Most Money** – Horizontal bar chart ranking top-paid employees by salary (Emp ID and Name)
5. **How Did We Grow Over Time** – Line chart of cumulative headcount growth by gender, 2017–2023
6. **Majority of Our Staff Are 30 to 40 Years Old** – Stacked histogram of age distribution by gender, with percentage breakdowns per bucket
7. **Master's Degree Holders Get Paid More** – Box plots comparing salary distribution across education levels (High School Diploma, Diploma, Bachelor's Degree, Master's Degree)

## Data

The underlying employee dataset includes the following fields:

| Column | Description |
|---|---|
| Name | Employee name |
| Emp ID | Unique employee identifier |
| Gender | Employee gender |
| Education Qualification | Highest qualification (High School Diploma, Diploma, Bachelor's Degree, Master's Degree) |
| Date of Join | Hire date |
| Job Title | Role (e.g., Chocolatier, Production Operator, Research Scientist) |
| Salary | Annual salary |
| Age | Employee age |
| Leave Balance | Remaining leave days |

## Key Insights

- Staff headcount has grown steadily from 18 (2017) to 161 (2023)
- The majority of employees are between 30–40 years old
- Master's degree holders show a visibly higher salary distribution than other education levels
- Sales, Marketing, and Research roles carry comparatively higher average leave balances
- Gender split is fairly balanced, with a slight skew toward female employees (88 vs 73)

## Tools Used

- Tableau (dashboard design, visualization, interactivity)

## How to Use

1. Open the `.twbx` file in Tableau Desktop (or publish it to Tableau Public/Server).
2. Use the built-in filters and tooltips to explore headcount, pay, and leave data by job title, gender, and education level.
