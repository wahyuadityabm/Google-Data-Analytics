# Data Analytics Projects | Google Data Analytics Professional Certificate | Course 4

## Overview

This repository contains five practical data analytics projects completed as part of my learning journey in data analytics. These projects demonstrate my ability to clean, transform, validate, analyze, and interpret data using spreadsheet applications and SQL concepts.

Throughout these activities, I worked with different datasets and business scenarios to address data quality issues, improve data consistency, perform data analysis, and generate meaningful insights.

The projects cover essential data analytics skills, including:

- Data Cleaning and Data Transformation
- Data Validation and Quality Assurance
- Spreadsheet Analysis
- Pivot Table Development
- SQL Querying and CASE Statements
- Dataset Size and Query Performance Analysis
- Data Preparation for Business Decision-Making

## Project Summary

| No. | Project | Tools & Techniques | Key Focus |
|-----|---------|-------------------|-----------|
| 1 | Spreadsheet Data Cleaning and Transformation | Microsoft Excel, Google Sheets | Data cleaning, removing unnecessary records, and transposing data |
| 2 | San Francisco Boba Tea Shop Data Cleaning | Microsoft Excel, Data Cleaning | Duplicate removal, data validation, and location data transformation |
| 3 | SQL Query Runtime and Dataset Size Analysis | SQL, BigQuery Concepts | Query performance, dataset size, and processing efficiency |
| 4 | Automobile Dataset Cleaning Using SQL | SQL Concepts, Microsoft Excel | Data validation, handling missing values, and correcting inconsistencies |
| 5 | Jeff's Party Planet Data Cleaning | Microsoft Excel, Pivot Tables | Supplier data validation, Find and Replace, and frequency analysis |

---

# 1. Spreadsheet Data Cleaning and Transformation

## Project Overview

This project focused on preparing a spreadsheet dataset for further analysis by identifying and correcting data quality issues.

The main objective was to improve the dataset's structure, consistency, and usability through spreadsheet-based data cleaning and transformation techniques.

## Problems Identified

The original dataset contained several data organization issues that could affect the accuracy and efficiency of subsequent analysis.

These included:
- Unnecessary blank rows and records.
- Inconsistent text formatting.
- Data that required structural transformation.
- Spreadsheet formatting that needed standardization.

## Tasks Performed

To address these issues, I performed the following operations:

1. Inspected the original dataset to understand its structure and identify data quality issues.
2. Removed unnecessary blank rows and irrelevant records.
3. Cleaned text values by removing unwanted spaces.
4. Standardized text formatting by converting values in Column C to uppercase.
5. Transposed the dataset to reorganize its structure.
6. Cleared unnecessary formatting to create a cleaner and more consistent spreadsheet.

## Results

- Identified 49 initial records.
- Removed 5 unnecessary records.
- Retained 44 records after cleaning.
- Transformed the dataset into an 8-column by 45-row layout, including the header.
- Improved data consistency and spreadsheet organization.

## Impact

The cleaning and transformation process produced a more structured and standardized dataset.

By removing unnecessary records and correcting formatting inconsistencies, the dataset became easier to read, manage, and use for subsequent data analysis.

**Key Skills:** Data Cleaning, Data Transformation, Spreadsheet Management, Data Standardization.

---

# 2. San Francisco Boba Tea Shop Data Cleaning

## Project Overview

This project involved cleaning a dataset containing information about boba tea shops in San Francisco.

The dataset included business identifiers, shop names, ratings, addresses, city information, and geographical coordinates.

The objective was to improve data quality and ensure that the dataset was consistent and reliable for further analysis, particularly location-based analysis.

## Problems Identified

The initial dataset contained several data quality issues:

- Duplicate business records.
- Ratings exceeding the valid maximum rating of 5.
- Latitude and longitude values stored together in a single column.
- Missing address information.

These inconsistencies could affect the accuracy of business records and geographical analysis.

## Tasks Performed

I applied the following data cleaning techniques:

1. Inspected the dataset to identify missing values, duplicates, and inconsistent data.
2. Removed duplicate records based on business identifiers and names.
3. Corrected invalid ratings by replacing values exceeding 5 with the maximum valid rating of 5.
4. Separated combined latitude and longitude information into two individual columns.
5. Standardized longitude values by ensuring the correct negative sign for the San Francisco coordinates.
6. Identified and retained records with missing addresses rather than introducing unsupported address information.

## Results

| Data Quality Metric | Before Cleaning | After Cleaning |
|---------------------|-----------------|----------------|
| Total Records | 606 | 603 |
| Duplicate Records | 3 | 0 |
| Ratings Above 5 | 9 | 0 |
| Missing Addresses | 6 | 6 |
| Combined Coordinate Column | 1 | 0 |
| Separate Latitude and Longitude | No | Yes |

## Impact

The cleaning process improved the reliability and consistency of the boba tea shop dataset.

Removing duplicate records prevented businesses from being counted multiple times, while correcting invalid ratings improved the accuracy of rating-based analysis.

Separating geographical coordinates also made the dataset more suitable for mapping, geographical visualization, and location-based business analysis.

Missing address values were preserved and documented to avoid introducing inaccurate information.

**Key Skills:** Data Cleaning, Duplicate Detection, Data Validation, Data Standardization, Geographical Data Transformation.

---

# 3. SQL Query Runtime and Dataset Size Analysis

## Project Overview

This project explored the relationship between dataset size and SQL query execution time using BigQuery concepts.

The activity focused on understanding how data volume affects query processing performance and how SQL queries can be used to retrieve information from large datasets.

The analysis used two different dataset scales: Wiki10B and Wiki100B.

## Problems and Analytical Objectives

As datasets grow, query processing can require more computational resources and longer execution times.

Understanding this relationship is important when working with large-scale datasets and designing efficient analytical workflows.

The main objectives were:

- Understand how dataset size affects query execution time.
- Compare query performance across different dataset sizes.
- Understand data storage units and large-scale data measurements.
- Explore SQL query structures for retrieving information from large datasets.

## Tasks Performed

1. Reviewed data measurement units, including bytes, kilobytes, megabytes, gigabytes, and terabytes.
2. Explored SQL query structures used to retrieve data from large datasets.
3. Reviewed the Wiki10B and Wiki100B dataset scenarios.
4. Compared the dataset sizes and query runtime benchmarks provided in the learning activity.
5. Evaluated the relationship between data volume and query execution time.

## Results

Based on the benchmark figures provided in the course activity:

| Dataset | Approximate Dataset Size | Query Runtime |
|---------|--------------------------|---------------|
| Wiki10B | More than 415 GB | Approximately 15 seconds |
| Wiki100B | Approximately 4.1 TB | Approximately 27.6 seconds |

The comparison demonstrated that the larger dataset required more processing time.

However, the increase in execution time was not directly proportional to the increase in dataset size, illustrating that query performance can also depend on processing architecture and optimization.

## Impact

This activity strengthened my understanding of SQL query performance and large-scale data processing.

It highlighted the importance of considering dataset size, query efficiency, and computational resources when working with large volumes of data.

These concepts are relevant to data analytics workflows involving cloud-based platforms and large-scale databases.

**Key Skills:** SQL Fundamentals, BigQuery Concepts, Query Performance Analysis, Dataset Size Analysis, Analytical Thinking.

**Note:** The runtime figures represent benchmark results provided in the course activity. The SQL queries and performance comparison were studied as part of the learning exercise, not independently executed against the unavailable course tables.

---

# 4. Automobile Dataset Cleaning Using SQL

## Project Overview

This project focused on cleaning an automobile dataset using SQL data cleaning concepts.

The dataset contained information about automobile manufacturers, fuel types, vehicle specifications, engine characteristics, and pricing.

The objective was to identify and correct inconsistencies, handle missing values, and improve data accuracy using SQL-based cleaning logic.

## Problems Identified

The original dataset contained several data quality issues:

- Missing values in the `num_of_doors` column.
- Incorrect spelling in the `num_of_cylinders` column.
- Invalid values in the `compression_ratio` column.
- Inconsistent whitespace in categorical values.
- Potential inconsistencies in numeric data types.

These issues could negatively affect data analysis and produce misleading results.

## Tasks Performed

I applied SQL-related data cleaning techniques to address the identified issues:

1. Inspected the dataset and reviewed the distinct values in categorical columns.
2. Identified missing values in the `num_of_doors` column.
3. Replaced missing door-count values with `four` based on the corresponding vehicle records.
4. Corrected the misspelled value `tow` to `two` in the `num_of_cylinders` column.
5. Identified an invalid `compression_ratio` value of 70 and removed the affected record.
6. Trimmed unnecessary whitespace from categorical values, including `drive_wheels`.
7. Standardized numeric columns to ensure appropriate data types.
8. Validated the cleaned dataset to confirm that the identified issues had been addressed.

## Results

| Data Quality Metric | Before Cleaning | After Cleaning |
|---------------------|-----------------|----------------|
| Total Records | 203 | 202 |
| Missing `num_of_doors` | 2 | 0 |
| Misspelled Cylinder Value (`tow`) | 1 | 0 |
| Invalid `compression_ratio` Value (70) | 1 | 0 |
| Inconsistent `drive_wheels` Formatting | Present | Standardized |
| Valid `fuel_type` Categories | diesel, gas | diesel, gas |

Additional validation confirmed that the cleaned `compression_ratio` values ranged from 7.0 to 23.0.

## Impact

The cleaning process improved the consistency and reliability of the automobile dataset.

Handling missing values, correcting categorical inconsistencies, and removing an invalid record helped reduce potential errors in subsequent analysis.

The resulting dataset was better prepared for exploratory data analysis, statistical analysis, and automotive-related business insights.

**Key Skills:** SQL Data Cleaning Concepts, Data Validation, Missing Value Handling, CASE Statements, Data Standardization, Data Quality Assurance.

**Note:** The cleaning operations were performed locally using Python-based spreadsheet processing with SQL-equivalent logic. The workbook also includes SQL reference examples. The activity's original dataset was not modified through a live BigQuery session.

---

# 5. Jeff's Party Planet Data Cleaning

## Project Overview

This project involved cleaning supplier information in the Jeff's Party Planet dataset.

The dataset contained product information, purchase orders, supplier names, prices, revenue, total expenditure, and profit.

The main objective was to identify and correct supplier name inconsistencies using spreadsheet tools and understand the distribution of supplier records through a pivot table.

## Problems Identified

The dataset contained a supplier name with a spelling inconsistency:

- `Inflatibles Plos`
- `Inflatibles Plus`

Although both names referred to the same supplier, the spelling difference could cause the supplier to be counted as two separate entities during analysis.

This issue could lead to inaccurate supplier counts and misleading reporting.

## Tasks Performed

1. Inspected the supplier column to identify inconsistent supplier names.
2. Used the Find and Replace feature to locate the misspelled value `Plos`.
3. Replaced all occurrences of `Plos` with `Plus`.
4. Created a pivot table to summarize supplier frequency.
5. Used the supplier column as both the Rows and Values fields.
6. Applied COUNTA to count the number of records associated with each supplier.
7. Reviewed the pivot table to verify supplier consistency and identify potential anomalies.

## Results

After correcting the spelling inconsistency, the supplier distribution was:

| Supplier | Number of Records |
|----------|-------------------|
| Eco-Disposables | 10 |
| Inflatibles Plus | 9 |
| Sparklefest Ltd. | 9 |
| Supply 4U | 6 |
| **Grand Total** | **34** |

The cleaning process successfully corrected the misspelled supplier name while preserving all 34 original records.

## Impact

Correcting the supplier name prevented the same supplier from being treated as two separate entities.

The pivot table provided a clearer overview of supplier frequency and demonstrated how aggregation can help identify data inconsistencies.

This process improved the accuracy of supplier-level reporting and supported more reliable procurement and supplier analysis.

**Key Skills:** Find and Replace, Pivot Tables, COUNTA, Data Validation, Data Cleaning, Supplier Data Analysis.

---

# Tools and Technologies

The following tools and analytical techniques were used throughout these projects:

| Category | Tools / Techniques |
|----------|--------------------|
| Spreadsheet Applications | Microsoft Excel, Google Sheets |
| Data Cleaning | Find and Replace, Duplicate Removal, TRIM, Data Standardization |
| Data Transformation | Transposing Data, Splitting Columns, Data Type Conversion |
| Data Analysis | Pivot Tables, COUNTA, Dataset Comparison |
| SQL Concepts | SELECT, FROM, WHERE, CASE Statements |
| Cloud Data Platform Concepts | Google BigQuery |
| Data Quality | Missing Value Handling, Validation, Consistency Checks |

---

# Key Learnings and Takeaways

Completing these five projects provided practical experience in several important areas of data analytics.

### 1. Data Quality Is Fundamental

Reliable analysis starts with reliable data. Identifying duplicates, missing values, spelling errors, and inconsistent formats is essential before performing further analysis.

### 2. Spreadsheet Skills Support Business Analysis

Spreadsheet tools such as Find and Replace, Pivot Tables, and data transformation functions can efficiently solve common data quality problems and support business reporting.

### 3. SQL Enables Structured Data Manipulation

SQL concepts such as CASE statements provide a systematic approach to identifying and correcting data inconsistencies in query results.

### 4. Data Validation Improves Analytical Reliability

Validating data before and after cleaning helps ensure that the transformation process produces accurate and consistent results.

### 5. Data Processing Efficiency Matters

Understanding dataset size and query runtime provides useful insights into the challenges of working with large datasets and the importance of efficient data processing.

---

# Conclusion

These five projects demonstrate my foundational capabilities in data cleaning, data transformation, data validation, spreadsheet analysis, and SQL concepts.

By working with different datasets and addressing practical data quality challenges, I developed a stronger understanding of how raw data can be transformed into structured and reliable information.

The experience also strengthened my ability to approach analytical problems systematically:

**Identify Data Issues → Clean and Transform Data → Validate Results → Analyze Findings → Generate Insights**

These projects represent an important part of my continuous learning journey and my development toward becoming a data analyst capable of supporting data-driven business decisions.

---

*Project Portfolio | Google Data Analytics Learning Activities*
