# SQL Exploratory Data Analysis

## Overview

This project performs Exploratory Data Analysis (EDA) on a real-world layoffs dataset using MySQL. The analysis identifies trends, patterns, and key insights related to layoffs across companies, industries, countries, and time periods.

---

## Dataset

- **Dataset:** Layoffs Dataset
- **Database:** MySQL
- **Table Used:** layoffs_staging2

---

## Project Objectives

- Analyze layoffs across different companies.
- Identify industries with the highest layoffs.
- Compare layoffs by country.
- Analyze yearly and monthly layoff trends.
- Identify companies with 100% layoffs.
- Calculate rolling monthly layoffs.
- Rank the top companies with the highest layoffs each year.

---

## Analysis Performed

### Company Analysis
- Total layoffs by company.
- Average percentage of layoffs by company.
- Top companies with the highest layoffs.

### Industry Analysis
- Total layoffs by industry.

### Country Analysis
- Total layoffs by country.

### Time Series Analysis
- Layoffs by date.
- Layoffs by year.
- Monthly layoffs.
- Rolling monthly total of layoffs.

### Funding & Business Analysis
- Companies with 100% layoffs.
- Companies ordered by funds raised.

### Ranking Analysis
- Top 5 companies with the highest layoffs for each year using `DENSE_RANK()`.

---

## SQL Concepts Used

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- Aggregate Functions (`SUM`, `AVG`, `MAX`, `MIN`)
- Date Functions (`YEAR()`, `SUBSTRING()`)
- Common Table Expressions (CTEs)
- Window Functions
- `DENSE_RANK()`
- Rolling Totals
- Data Aggregation

---

## Key Business Insights

- Identified companies responsible for the highest number of layoffs.
- Compared layoffs across industries and countries.
- Analyzed yearly and monthly layoff trends.
- Measured cumulative layoffs using rolling totals.
- Ranked the top companies with the highest layoffs each year.

---

## Files

- `Exploratory_Data_Analysis_Project.sql` – SQL queries used for analysis.
- `layoffs.csv` – Dataset used in the project.

---

## Skills Demonstrated

- SQL
- Exploratory Data Analysis (EDA)
- Business Intelligence
- Data Aggregation
- Window Functions
- CTEs
- Trend Analysis
- Ranking Functions

---

## Author

**Rehmat Ullah**

GitHub: https://github.com/ehmat007-star
