# Data Analytics Projects | Google Data Analytics Professional Certificate | Course 5

## Overview

This repository contains 12 data analytics projects completed through practical exercises and case studies involving spreadsheet applications and SQL. These projects demonstrate my ability to transform raw datasets into structured, reliable, and actionable information using Microsoft Excel, Google Sheets, SQL, and Google BigQuery.

Throughout these projects, I worked with different types of datasets and business scenarios, including public health statistics, weather observations, retail sales, warehouse operations, food safety reports, movie industry data, public transportation, and inventory management.

The projects cover the end-to-end data analysis process, from data exploration and cleaning to querying, aggregation, validation, and interpretation.

**The primary objective** is to demonstrate how data analytics tools can be used to solve data-related problems, improve data quality, and support data-driven decision-making.

---

## Project Summary

| No. | Project | Tools & Techniques |
|:---:|---|---|
| 01 | CDC Birth Statistics Analysis | SQL, ORDER BY, Filtering |
| 02 | NYC Weather Data Analysis | SQL, BigQuery, Data Cleaning, IF |
| 03 | Spreadsheet Data Concatenation | Google Sheets, CONCATENATE |
| 04 | Employee Payroll Analysis | Excel, VLOOKUP, SUM, Pivot Tables |
| 05 | World Bank & NCAA Data Analysis | SQL, INNER JOIN, LEFT JOIN, Aliasing |
| 06 | Warehouse Orders Analysis | SQL, COUNT, COUNT DISTINCT, GROUP BY |
| 07 | FDA Food Safety Analysis | SQL, Subqueries, IN, LIKE |
| 08 | Sales Data Conditional Analysis | Excel, COUNTIF, SUMIF, AVERAGEIF, MAXIFS |
| 09 | Movie Industry Financial Analysis | Excel, Pivot Tables, Calculated Fields, Charts |
| 10 | NYC Subway Ridership Analysis | SQL, Arithmetic Operations, Aggregation |
| 11 | Retail Inventory & Sales Data Preparation | Excel/Google Sheets, Data Cleaning, BigQuery SQL |
| 12 | Austin Bikeshare Usage Analysis | SQL, CTE, Temporary Tables, INNER JOIN |

---

# Detailed Project Documentation

## 01. CDC Birth Statistics Analysis Using SQL

### Project Overview
Analyzed county-level birth statistics from the Centers for Disease Control and Prevention (CDC) public dataset using Google BigQuery.

### What I Did
- Explored the CDC natality dataset using `SELECT` statements.
- Applied `ORDER BY ASC` and `ORDER BY DESC` to identify counties with the lowest and highest birth counts.
- Used `LIMIT` to retrieve specific records.
- Filtered birth statistics for Erie, Niagara, and Chautauqua counties in New York.
- Organized the results by county and year to examine historical birth trends.

### Problem Solved
Raw statistical datasets can contain thousands of records, making it difficult to identify relevant observations manually. This project addressed that challenge by using SQL sorting and filtering techniques to retrieve specific records efficiently.

### Results & Impact
- Identified counties with relatively high and low birth counts.
- Narrowed the analysis to three selected counties.
- Prepared a structured dataset for examining year-over-year birth trends.
- Demonstrated how SQL can simplify the exploration of large public health datasets.

**Skills Demonstrated:** SQL, BigQuery, SELECT, ORDER BY, WHERE, LIMIT, Data Exploration.

---

## 02. NYC Weather Data Analysis Using NOAA GSOD

### Project Overview
Explored historical weather observations from the NOAA Global Summary of the Day (GSOD) dataset to analyze temperature, wind speed, and precipitation in New York City.

### What I Did
- Retrieved weather records for LaGuardia Airport and John F. Kennedy International Airport.
- Filtered weather observations for the year 2020.
- Selected relevant variables, including station ID, date, temperature, wind speed, and precipitation.
- Applied conditional logic using the `IF` function to identify and replace missing-value indicators with `NULL`.
- Prepared SQL queries to calculate average temperature in June and average wind speed in December.
- Designed a custom BigQuery table named `nyc_weather` within the `demos` dataset.

### Problem Solved
Weather datasets may contain special numeric values representing missing observations. These values can distort statistical calculations if treated as valid measurements.

This project addressed the issue by identifying invalid measurement indicators and converting them into `NULL` values before performing further analysis.

### Results & Impact
- Established a data-cleaning process for historical weather observations.
- Prepared cleaned weather data for monthly statistical analysis.
- Developed queries to calculate average temperature and wind speed.
- Demonstrated the importance of handling missing values before conducting quantitative analysis.

**Skills Demonstrated:** SQL, BigQuery, IF, NULL Handling, SAFE_CAST, Date Functions, AVG, Data Cleaning.

---

## 03. Spreadsheet Data Concatenation and Formatting

### Project Overview
Performed data manipulation using spreadsheet functions to combine separate text fields and standardize date representations.

### What I Did
- Combined first names and last names into a single `Full Name` column.
- Used the `CONCATENATE` function to combine multiple text values.
- Combined month, day, and year fields into a standardized date representation.
- Applied formulas consistently across the dataset using fill-down operations.

### Problem Solved
Data stored in separate columns can create inconsistencies and reduce usability when preparing reports or integrating information from different sources.

This project addressed the problem by consolidating related information into standardized fields.

### Results & Impact
- Created a complete name field from separate name components.
- Generated a combined date field from individual date components.
- Improved the consistency and readability of spreadsheet data.
- Demonstrated how spreadsheet formulas can automate repetitive data preparation tasks.

**Skills Demonstrated:** Google Sheets, Excel, CONCATENATE, Text Manipulation, Data Formatting.

---

## 04. Employee Payroll Analysis Using VLOOKUP and Pivot Tables

### Project Overview
Analyzed employee working hours and payroll information by combining employee time records with compensation data.

### What I Did
- Cleaned employee names using the `TRIM` function.
- Calculated daily and total working hours using spreadsheet formulas.
- Retrieved employee pay rates from a separate worksheet using `VLOOKUP`.
- Calculated total employee compensation by multiplying working hours by pay rates.
- Prepared an employee-level summary using Pivot Table-style aggregation.

### Problem Solved
Employee working hours and pay rates were stored in separate datasets, making payroll calculations more complicated and increasing the possibility of manual errors.

This project addressed the problem by linking employee records through unique employee IDs and automating payroll calculations.

### Results & Impact
The calculated payroll summary produced the following results:

| Employee | Total Hours | Pay Rate | Total Pay |
|---|---:|---:|---:|
| Daniel Chan | 39 | $100.50 | $3,919.50 |
| Dana Ali | 46 | $75.00 | $3,450.00 |
| Alexis Sanchez | 44 | $150.00 | $6,600.00 |
| Wolfgang Fischer | 42 | $65.00 | $2,730.00 |
| Anika Patel | 29.5 | $3,000.00 | $88,500.00 |
| **Grand Total** | **200.5** | | **$105,199.50** |

- Automated employee pay-rate retrieval.
- Consolidated working hours and compensation information.
- Produced an employee-level payroll summary.
- Demonstrated how lookup functions and aggregation can support payroll reporting.

**Skills Demonstrated:** Excel, VLOOKUP, TRIM, SUM, Employee Data Management, Pivot Tables.

---

## 05. World Bank and NCAA Data Analysis Using SQL JOINs

### Project Overview
Explored relational datasets from the World Bank and NCAA using SQL JOIN operations to combine information from multiple tables.

### What I Did
- Explored the World Bank international education dataset.
- Used `INNER JOIN` to combine education indicators with country-level information.
- Applied table aliases to improve query readability.
- Filtered education data by indicator and year.
- Aggregated education-related population figures by geographic region.
- Explored NCAA historical basketball team statistics.
- Used `LEFT JOIN` to combine historical team records with mascot information.

### Problem Solved
Information in relational databases is often distributed across multiple tables. Analyzing each table independently may result in incomplete insights.

This project addressed the challenge by combining related datasets through common identifiers.

### Results & Impact
- Integrated education indicators with country-level metadata.
- Prepared regional education population summaries.
- Combined NCAA team statistics with mascot information.
- Demonstrated the practical use of relational database operations in integrating datasets.

**Skills Demonstrated:** SQL, INNER JOIN, LEFT JOIN, Table Aliasing, GROUP BY, Aggregation, BigQuery.

---

## 06. Warehouse Orders Analysis Using COUNT and COUNT DISTINCT

### Project Overview
Analyzed warehouse order records to understand the distribution of orders across different warehouse locations and states.

### What I Did
- Explored warehouse and order tables.
- Joined order records with warehouse information using `warehouse_id`.
- Used `COUNT()` to calculate the total number of non-null state observations.
- Applied `COUNT(DISTINCT)` to identify the number of unique states.
- Grouped distinct order counts by state.

### Problem Solved
Counting records and identifying unique categories are different analytical tasks. Without applying the correct aggregation functions, analysts may misinterpret the number of records or geographic categories represented in a dataset.

This project addressed the problem by distinguishing total observations from unique values.

### Results & Impact
The activity's reference results were:

| Analysis | Result |
|---|---:|
| Total state observations | 9,999 |
| Distinct states | 3 |
| Total distinct orders across states | 9,999 |

- Identified the number of unique states represented in the warehouse dataset.
- Calculated order distribution by state.
- Demonstrated the importance of selecting appropriate counting methods.
- Prepared structured results for warehouse performance reporting.

**Skills Demonstrated:** SQL, COUNT, COUNT DISTINCT, INNER JOIN, GROUP BY, BigQuery.

---

## 07. FDA Food Safety Analysis Using SQL Subqueries

### Project Overview
Analyzed food safety reports from the FDA public dataset to identify industries with the highest number of reports and examine hospitalization-related outcomes.

### What I Did
- Explored the FDA food enforcement and food event datasets.
- Counted reports by product industry.
- Identified the ten industries with the highest report counts.
- Used a subquery to retrieve the top ten industries.
- Applied the `IN` operator to filter records based on the subquery results.
- Used `LIKE` to identify records containing hospitalization-related outcomes.
- Grouped and sorted the results by industry.

### Problem Solved
Analyzing all industries simultaneously can make it difficult to focus on the categories with the highest reporting activity.

This project addressed the challenge by narrowing the analysis to the top ten industries and examining a specific reported outcome.

### Results & Impact
- Identified the analytical approach for ranking industries by report volume.
- Filtered hospitalization-related reports within the selected industries.
- Demonstrated how subqueries can simplify multi-step analytical tasks.
- Prepared a structured approach for investigating food safety reporting patterns.

**Skills Demonstrated:** SQL, Subqueries, IN, LIKE, COUNT, GROUP BY, ORDER BY, BigQuery.

**Data Interpretation Note:** FDA adverse-event reports describe reported events and should not automatically be interpreted as proof that a particular product caused the reported outcome.

---

## 08. Sales Data Conditional Analysis Using Excel

### Project Overview
Applied conditional spreadsheet functions to analyze sales performance based on geographic location and transaction values.

### What I Did
- Used `COUNTIF` to count salespeople associated with New York.
- Applied `SUMIF` to calculate sales above a specified threshold.
- Calculated total sales for New York using conditional summation.
- Used `AVERAGEIF` to calculate average sales by location.
- Applied `MAXIFS` to identify the highest sales value under specified conditions.
- Explored cell-based criteria references to make formulas more flexible.

### Problem Solved
Analyzing sales performance often requires applying multiple conditions rather than calculating totals or averages across the entire dataset.

This project addressed the problem by applying conditional functions to extract relevant sales information without manually filtering and calculating individual records.

### Results & Impact
The activity's reference calculations included:

| Analysis | Result |
|---|---:|
| Number of salespeople in NY | 6 |
| Sales above $500 | $19,007.61 |
| Total sales in NY | $5,417.30 |
| Average sales in NY | $902.83 |
| Maximum sales in NY | $1,666.61 |

- Generated sales summaries based on specific conditions.
- Identified location-based sales performance.
- Automated conditional calculations using spreadsheet formulas.
- Demonstrated how Excel can support business reporting and performance monitoring.

**Skills Demonstrated:** Excel, COUNTIF, SUMIF, AVERAGEIF, MAXIFS, Conditional Analysis.

---

## 09. Movie Industry Financial Analysis Using Pivot Tables

### Project Overview
Analyzed movie industry financial data to compare average box office revenue, production budgets, and estimated profitability across movie genres.

### What I Did
- Explored the movie dataset containing financial and categorical information.
- Created a Pivot Table-style summary grouped by movie genre.
- Calculated average box office revenue.
- Calculated average production budget.
- Created a calculated profit measure based on the difference between average revenue and average budget.
- Prepared a bar chart to visualize average box office revenue by genre.
- Examined genre-level financial performance.

### Problem Solved
Movie financial data contains multiple records across different genres, making it difficult to compare financial performance directly from raw transaction-level data.

This project addressed the problem by summarizing financial metrics by genre.

### Results & Impact
- Created a structured financial summary by movie genre.
- Compared average revenue and production budget.
- Established a calculated measure to examine differences between revenue and budget.
- Demonstrated how Pivot Tables can transform detailed records into management-friendly summaries.

**Skills Demonstrated:** Excel, Pivot Tables, Calculated Fields, AVERAGE, Charts, Financial Data Analysis.

---

## 10. NYC Subway Ridership Analysis Using SQL Arithmetic Operations

### Project Overview
Analyzed New York City subway ridership data to examine changes in passenger traffic between 2013 and 2016.

### What I Did
- Retrieved annual ridership information by subway station.
- Calculated the difference between 2014 and 2013 ridership.
- Used arithmetic operations to calculate average ridership across four years.
- Compared annual ridership values against the calculated average.
- Examined station-level ridership patterns.

### Problem Solved
Annual ridership records provide individual yearly observations, but identifying changes and longer-term patterns requires additional calculations.

This project addressed the challenge by applying arithmetic operations directly within SQL queries.

### Results & Impact
The activity provided the following examples of changes in ridership between 2013 and 2014:

| Subway Station | 2013 Ridership | 2014 Ridership | Change |
|---|---:|---:|---:|
| Atlantic Av - Barclays Ctr | 39,871 | 41,645 | +1,774 |
| 4 Av | 13,156 | 12,835 | -321 |
| 14 St/6Av | 49,316 | 49,990 | +674 |
| Jamaica - Van Wyck | 4,992 | 5,121 | +129 |
| Crown Hts - Utica Av | 27,780 | 28,287 | +507 |

- Quantified annual ridership changes.
- Calculated four-year average ridership.
- Established a method for identifying increasing and decreasing station traffic.
- Demonstrated how SQL arithmetic operations support time-based analysis.

**Skills Demonstrated:** SQL, Arithmetic Operations, Aggregation, Average Calculation, BigQuery.

---

## 11. Retail Inventory and Sales Data Preparation

### Project Overview
Prepared retail inventory, product, and sales datasets for further analysis by combining spreadsheet-based data cleaning with SQL-based data aggregation.

### What I Did

**Inventory Data Cleaning**
- Inspected the Inventory dataset using spreadsheet filters.
- Identified a missing store name associated with StoreId 21791.
- Compared other records with the same StoreId.
- Corrected the missing store name to Dollar Tree based on the repeated records.

**Products Data Cleaning**
- Inspected the Products dataset.
- Identified an invalid record containing a non-numeric or missing ProductId.
- Removed the invalid row following the dataset owner's instruction.

**Sales Data Analysis**
- Inspected the Sales dataset.
- Examined the available date range.
- Used SQL date extraction functions to obtain year and month.
- Grouped sales by year, month, and ProductId.
- Calculated maximum unit price and total quantity sold.
- Prepared the aggregated results for spreadsheet export.

### Problem Solved
Retail datasets often contain missing values, invalid records, and information distributed across different files.

These issues can affect the reliability of subsequent analysis, particularly when examining inventory and sales performance.

This project addressed the problem by cleaning inconsistent records and preparing structured monthly sales data.

### Results & Impact

| Data Preparation Activity | Result |
|---|---|
| Inventory correction | 1 missing StoreName corrected |
| Products cleaning | 1 invalid row removed |
| Sales source records | 200,000 rows |
| Sales data coverage | 2017–2020 |
| Monthly sales aggregation | 47,269 rows |

The monthly sales aggregation used the following SQL logic:

```sql
SELECT
  EXTRACT(YEAR FROM Date) AS Year,
  EXTRACT(MONTH FROM Date) AS Month,
  ProductId,
  ROUND(MAX(UnitPrice), 2) AS UnitPrice,
  SUM(Quantity) AS UnitsSold
FROM
  `PROJECT_ID.sales.sales_info`
GROUP BY
  Year,
  Month,
  ProductId
ORDER BY
  Year,
  Month,
  ProductId;
```

- Improved data consistency across the three datasets.
- Reduced the monthly sales data into a structured analytical dataset.
- Prepared the data for further inventory and sales comparisons.
- Demonstrated the ability to combine spreadsheet data cleaning with SQL aggregation.

**Skills Demonstrated:** Excel, Google Sheets, SQL, BigQuery, Data Cleaning, Data Validation, EXTRACT, SUM, MAX, GROUP BY.

---

## 12. Austin Bikeshare Analysis Using Temporary Tables and CTEs

### Project Overview
Analyzed Austin Bikeshare trip records to identify the bicycle with the highest cumulative trip duration and determine the station where that bicycle most frequently started its trips.

### What I Did
- Explored the public Austin Bikeshare dataset in BigQuery.
- Created a Common Table Expression (CTE) named `longest_used_bike`.
- Grouped trip records by `bike_id`.
- Used `SUM(duration_minutes)` to calculate cumulative trip duration for each bicycle.
- Sorted the results in descending order to identify the bicycle with the highest total trip duration.
- Used `INNER JOIN` to connect the selected bicycle with its original trip records.
- Applied `COUNT(*)` to count trips by starting station.
- Sorted station-level trip counts in descending order to identify the most frequently used starting station.

### Problem Solved
The bikeshare company wanted to identify its most-used bicycle and determine the station where that bicycle was most frequently found at the start of a trip.

Analyzing the raw trip records directly would require multiple aggregation and filtering steps.

This project addressed the problem by using a CTE to temporarily isolate the bicycle with the highest cumulative trip duration before performing a second-level station analysis.

### Results & Impact

The course activity provided the following expected results:

| Metric | Expected Result |
|---|---:|
| Most-used bike's start station ID | 3798 |
| Number of trips starting from that station | 177 |

The core SQL query:

```sql
WITH
  longest_used_bike AS (
    SELECT
      bike_id,
      SUM(duration_minutes) AS trip_duration
    FROM
      `bigquery-public-data.austin_bikeshare.bikeshare_trips`
    GROUP BY
      bike_id
    ORDER BY
      trip_duration DESC
    LIMIT 1
  )

SELECT
  trips.start_station_id,
  COUNT(*) AS trip_ct
FROM
  longest_used_bike AS longest
INNER JOIN
  `bigquery-public-data.austin_bikeshare.bikeshare_trips` AS trips
ON
  longest.bike_id = trips.bike_id
GROUP BY
  trips.start_station_id
ORDER BY
  trip_ct DESC
LIMIT 1;
```

- Identified the bicycle with the highest cumulative trip duration.
- Identified its most frequent starting station.
- Demonstrated how CTEs simplify multi-step SQL analysis.
- Produced insights that could support the bikeshare company's marketing communication.

**Skills Demonstrated:** SQL, BigQuery, CTE, Temporary Query Results, INNER JOIN, SUM, COUNT, GROUP BY, ORDER BY.

---

# Technical Skills Demonstrated

Through these 12 projects, I strengthened my practical knowledge in the following areas:

### Spreadsheet Analysis
- Data Cleaning and Validation
- Data Formatting and Transformation
- CONCATENATE
- VLOOKUP
- TRIM
- COUNTIF and SUMIF
- AVERAGEIF and MAXIFS
- Pivot Tables
- Calculated Fields
- Data Visualization

### SQL and Database Analysis
- SELECT and FROM
- WHERE and Filtering
- ORDER BY and LIMIT
- GROUP BY
- COUNT and COUNT DISTINCT
- SUM, MAX, and AVG
- Arithmetic Operations
- Date and Time Functions
- IF and NULL Handling
- INNER JOIN and LEFT JOIN
- Table Aliasing
- Subqueries
- Common Table Expressions (CTEs)
- Temporary Query Results

### Data Analytics Capabilities
- Data Exploration
- Data Cleaning
- Data Transformation
- Data Aggregation
- Data Validation
- Exploratory Data Analysis
- Relational Data Analysis
- Business Performance Analysis
- Structured Problem Solving
- Data-Driven Decision Support

---

# Business Value and Key Learnings

These projects demonstrate how spreadsheet applications and SQL can complement each other throughout the data analytics workflow.

**1. Improving Data Quality**

Identifying missing values, correcting inconsistent information, and removing invalid records helps establish a more reliable foundation for analysis.

**2. Increasing Analytical Efficiency**

Using SQL queries and spreadsheet formulas reduces repetitive manual work and makes calculations more systematic and reproducible.

**3. Transforming Raw Data into Meaningful Information**

Aggregation, filtering, and data transformation help convert detailed records into structured summaries that are easier to interpret.

**4. Supporting Data-Driven Decisions**

The projects demonstrate how data analysis can help organizations understand sales performance, operational activity, financial metrics, customer-related patterns, and resource utilization.

**5. Combining Multiple Analytical Tools**

Working with both spreadsheets and SQL demonstrates the ability to select appropriate tools depending on dataset size, analytical requirements, and reporting needs.

---

# Conclusion

Completing these 12 projects has strengthened my understanding of practical data analytics workflows, particularly in spreadsheet-based data preparation and SQL-based database analysis.

From cleaning raw datasets and performing conditional calculations to joining relational tables and developing multi-step SQL queries, these projects demonstrate my ability to approach data problems systematically.

I continue to develop my analytical capabilities by applying technical tools to practical business scenarios and transforming data into meaningful information that can support better decision-making.

---

**Repository Focus:** Data Analytics | Spreadsheet Analysis | SQL | Google BigQuery | Data Cleaning | Business Intelligence
