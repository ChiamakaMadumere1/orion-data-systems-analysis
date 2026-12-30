# Orion Data Systems Analysis Report

![Header Image](header_image.jpeg)

## Executive Summary
An exploratory workforce analysis was conducted on Orion Data Systems' HR dataset in MySQL (capstone schema), answering eight business questions on headcount distribution, compensation levels and salary bands, country-level department and payroll footprint, high earners, high-paying job roles, and unassigned job roles.

Headcount is heavily concentrated in Shipping (45) and Sales (34), while average compensation ranges from Shipping (3,475.56, the lowest) to Executive (19,333.33, the highest). All job roles in the jobs table currently have at least one assigned employee.

## Business Context
Orion Data Systems, headquartered in San Francisco, USA, is a multinational consulting and technology firm operating across Europe, Asia, and the Americas. The HR & Strategy team required workforce insights from the company database to guide staffing, compensation, and organisational planning.

## Business Questions
1. How many employees are in each department, and which department has the highest headcount?
2. What is the average salary per department, and which departments have the highest and lowest average salaries?
3. How many employees fall into Low (<5,000), Medium (5,000–10,000), and High (>10,000) salary bands?
4. Which countries appear in the analysis, and how many departments are associated with each?
5. Which employees earn above the company-wide average salary?
6. Which job roles have an average employee salary above 12,000?
7. What is the total salary cost per country, ordered from highest to lowest?
8. Which job roles currently have no employees assigned?

## Data Overview
Four tables in the capstone schema were used:
- **employees:** employee_id, emp_name, email, phone_number, hire_date, job_id, salary, commission_pct, manager_name, department_id, country_id
- **departments:** department_id, department_name, manager_id, location_id
- **jobs:** job_id, job_title, min_salary, max_salary
- **countries:** country_id, country_name, region

## Data Preview
### employees
| employee_id | emp_name | job_id | salary | department_id | country_id |
| --- | --- | --- | --- | --- | --- |
| 100 | Steven King | AD_PRES | 24000 | 90 | ... |
| 101 | Neena Kochhar | AD_VP | 17000 | 90 | ... |
| 102 | Lex De Haan | AD_VP | 17000 | 90 | ... |

### departments
| department_id | department_name | manager_id | location_id |
| --- | --- | --- | --- | --- |
| 10 | Administration | ... | ... |
| 20 | Marketing | ... | ... |
| 50 | Shipping | ... | ... |
| 80 | Sales | ... | ... |
| 90 | Executive | ... | ... |

### jobs
| job_id | job_title | min_salary | max_salary |
| --- | --- | --- | --- |
| AD_PRES | President | ... | ... |
| AD_VP | Administration Vice President | ... | ... |
| MK_MAN | Marketing Manager | ... | ... |
| SA_MAN | Sales Manager | ... | ... |

### countries
| country_id | country_name | region |
| --- | --- | --- |
| CH | Switzerland | ... |
| IT | Italy | ... |
| IL | Israel | ... |
| AR | Argentina | ... |
| CN | China | ... |

## Approach
- Inspected all four tables before analysis
- Connected employees, departments, jobs, and countries using INNER JOIN and LEFT JOIN
- Aggregated metrics with COUNT, AVG, and SUM, using COUNT(DISTINCT ...) where joined rows would otherwise double-count departments
- Categorised salaries into bands using CASE
- Used a scalar subquery to compare salaries against the company average, a CTE with HAVING to filter high-paying roles, and UNION to return the highest and lowest department averages together

## Key Findings
- **Headcount concentration:** Shipping leads with 45 employees, followed by Sales with 34. Finance (6), Purchasing (6), and IT (5) are much smaller teams.
- **Wide pay gap by department:** Executive has the highest average salary (19,333.33), while Shipping, the largest department, has the lowest (3,475.56).
- **Most staff are in lower salary bands:** 49 employees are Low, 43 are Medium, and only 15 are High.
- **Country footprint:** 25 countries appear in the analysis. Switzerland is associated with the most departments (5), followed by Australia, Italy, Japan, and the United States (4 each).
- **High earners:** 51 employees earn above the company-wide average salary, led by Steven King (24,000), Neena Kochhar (17,000), and Lex De Haan (17,000).
- **High-paying roles:** Four job titles average above 12,000: President (24,000.00), Administration Vice President (17,000.00), Marketing Manager (13,000.00), and Sales Manager (12,250.00).
- **Country payroll:** Switzerland has the highest total salary cost (75,100), followed by Italy (52,100), Israel (45,200), Argentina (43,800), and China (40,400). Switzerland also has the most associated departments, so its payroll lead reflects footprint as well as pay.
- **No workforce gaps:** 0 job roles are unassigned. Every role in the jobs table has at least one employee.

## Recommendations
- **Review compensation and retention in high-volume teams:** Shipping has the most employees and the lowest average salary, and most of the workforce sits in the Low and Medium bands. HR should review pay competitiveness, progression paths, and turnover risk in operational roles.
- **Monitor country-level payroll budgets:** High-payroll markets such as Switzerland (75,100) and Italy (52,100) warrant ongoing budget tracking alongside headcount and role mix.
- **Audit role-to-salary alignment:** Periodically compare actual salaries against the min_salary and max_salary in the jobs table, and verify location and department mappings for clearer geographic reporting.

## Tools and SQL Techniques
- MySQL and MySQL Workbench (capstone schema)
- INNER JOIN, LEFT JOIN, GROUP BY, HAVING, CASE, scalar subqueries, CTEs (WITH), UNION, COUNT(DISTINCT), and aggregate/formatting functions (COUNT, AVG, SUM, FORMAT)

## Conclusion
This analysis gives Orion's HR & Strategy team a clear baseline view of headcount concentration, salary distribution, high-earning roles, country payroll totals, and job-role coverage.

Full queries: see `orion_workforce_analysis.sql` in this repository.
