
# Data Analytics Projects | Google Data Analytics Professional Certificate | Course 3

## Overview

This repository contains four data analytics projects completed as part of my data analytics learning journey. These projects demonstrate my ability to clean and organize datasets, explore large databases, write SQL queries, perform data aggregation, identify patterns, and transform raw data into meaningful insights.

Each project focuses on solving a specific data-related problem through practical applications of spreadsheet tools and SQL using Google BigQuery.

### Tools & Technologies

- **Microsoft Excel / Google Sheets** – Data cleaning, data organization, and spreadsheet operations.
- **SQL** – Data retrieval, filtering, aggregation, and analysis.
- **Google BigQuery** – Querying and exploring large public datasets.
- **GitHub** – Project documentation and version control.

---

# 1. Student Performance Data Cleaning

### Project Overview

This project focused on cleaning and preparing a student performance dataset containing demographic, family background, and academic-related information.

The main objective was to improve data quality and consistency so that the dataset could be used reliably for further analysis.

### Problem Statement

The original dataset contained several data quality issues, including:
- Inconsistent data organization and sorting.
- Missing values in the `reason` column.
- Student records with ages between 20 and 22 that needed to be excluded based on the activity requirements.
- Parental education variables (`Medu` and `Fedu`) stored as categorical text rather than numerical values.

These issues could affect the consistency and usability of the dataset during subsequent analysis.

### Data Cleaning Process

The following steps were performed:

1. Sorted the dataset alphabetically by school and arranged student ages in descending order.
2. Identified and removed 9 records belonging to students aged 20, 21, and 22.
3. Replaced 70 missing values in the `reason` column with `none_given`.
4. Converted the `Medu` and `Fedu` columns from categorical text into numerical values:

| Original Category | Numerical Value |
|---|---:|
| None | 0 |
| Primary Education (4th Grade) | 1 |
| 5th to 9th Grade | 2 |
| Secondary Education | 3 |
| Higher Education | 4 |

### Results & Impact

- Retained **640 student records** after removing the specified records.
- Addressed 70 missing values in the `reason` column.
- Standardized parental education variables into numerical formats.
- Improved dataset consistency and structure.
- Prepared the dataset for more efficient statistical analysis and future data-driven investigations.

**Key Takeaway:** This project strengthened my understanding of data quality management, missing-value handling, data transformation, and the importance of preparing reliable datasets before conducting analysis.

---

# 2. London Bicycle Hire Data Analysis

### Project Overview

This project involved exploring the London Bicycle Hire public dataset using Google BigQuery and SQL.

The objective was to retrieve relevant information about bicycle rentals, starting stations, ending stations, and bike characteristics by writing SQL queries.

**Dataset:** `bigquery-public-data.london_bicycles.cycle_hire`

### Problem Statement

Working with large transportation datasets requires an efficient way to retrieve specific information without manually examining every record.

The project focused on answering questions such as:
- Which stations are recorded as bicycle starting and ending locations?
- Which bicycle rentals lasted at least 20 minutes?
- Which station corresponds to a particular station ID?
- What rental records are associated with a specific bicycle ID?
- What model is associated with a particular bicycle?

### SQL Analysis

**1. Retrieve ending station names**

```sql
SELECT
    end_station_name
FROM
    `bigquery-public-data.london_bicycles.cycle_hire`;
```

**2. Identify bicycle rentals lasting at least 20 minutes**

```sql
SELECT
    duration,
    start_station_name
FROM
    `bigquery-public-data.london_bicycles.cycle_hire`
WHERE
    duration >= 1200;
```

**3. Retrieve the starting station associated with station ID 111**

```sql
SELECT DISTINCT
    start_station_id,
    start_station_name
FROM
    `bigquery-public-data.london_bicycles.cycle_hire`
WHERE
    start_station_id = 111;
```

**4. Investigate rental records for bicycle ID 1710**

```sql
SELECT
    rental_id,
    start_station_id,
    start_station_name,
    end_station_id,
    end_station_name
FROM
    `bigquery-public-data.london_bicycles.cycle_hire`
WHERE
    bike_id = 1710;
```

**5. Identify the bicycle model associated with bike ID 58782**

```sql
SELECT DISTINCT
    bike_id,
    bike_model
FROM
    `bigquery-public-data.london_bicycles.cycle_hire`
WHERE
    bike_id = 58782;
```

### Results & Impact

- Successfully explored a large public bicycle rental dataset using SQL.
- Retrieved station information and filtered rental records based on duration.
- Practiced using `SELECT`, `WHERE`, and `DISTINCT` to retrieve relevant information.
- Developed the ability to investigate specific records using unique identifiers.
- Learned how SQL can support transportation data exploration and operational analysis.

**Key Takeaway:** This project strengthened my ability to navigate large relational datasets and retrieve targeted information efficiently using SQL queries.

---

# 3. Baby Names Analysis – 2014

### Project Overview

This project involved analyzing the United States Social Security Administration's baby names dataset for 2014 using Google BigQuery.

The objective was to explore baby name records and identify the five most popular male baby names based on the number of registrations.

**Dataset:** `yob2014.txt`  
**Source:** U.S. Social Security Administration

### Problem Statement

A dataset containing thousands of baby name records can be difficult to analyze manually.

The challenge was to organize the data in BigQuery, retrieve the relevant records, filter male names, and rank them based on registration frequency.

### Data Preparation

The following steps were performed:

1. Created a BigQuery dataset named `babynames`.
2. Uploaded `yob2014.txt` into a table named `names_2014`.
3. Defined the table schema:

| Column | Data Type | Description |
|---|---|---|
| name | STRING | Baby name |
| gender | STRING | Gender classification |
| count | INTEGER | Number of registrations |

4. Prepared SQL queries to filter and rank male baby names.

### SQL Analysis

```sql
SELECT
    name,
    count
FROM
    `YOUR_PROJECT_ID.babynames.names_2014`
WHERE
    gender = 'M'
ORDER BY
    count DESC
LIMIT 5;
```

### Results

The five most popular male baby names in the 2014 dataset were:

| Rank | Baby Name | Number of Registrations |
|---:|---|---:|
| 1 | Noah | 19,316 |
| 2 | Liam | 18,465 |
| 3 | Mason | 17,206 |
| 4 | Jacob | 16,890 |
| 5 | William | 16,830 |

### Results & Impact

- Successfully prepared and structured the baby names dataset for querying in BigQuery.
- Applied filtering using the `WHERE` clause to isolate male baby names.
- Used `ORDER BY` to rank names according to registration frequency.
- Applied `LIMIT` to retrieve the five highest-ranking records.
- Identified the most popular male baby names in the 2014 dataset.

**Key Takeaway:** This project demonstrated how SQL can transform raw demographic data into concise and meaningful insights through filtering, sorting, and ranking operations.

---

# 4. New York City Street Tree Census Analysis

### Project Overview

This project involved analyzing New York City's street tree census data using Google BigQuery and SQL.

The primary objective was to calculate and compare the average diameter of trees recorded in the 1995, 2005, and 2015 census datasets.

**Dataset:** `bigquery-public-data.new_york_trees`

### Problem Statement

Analyzing changes in urban tree characteristics over multiple census years requires aggregating and comparing data from different tables.

The main challenge was to calculate average tree diameters across different years, particularly because the column name used for tree diameter differs between the 1995 and later census tables.

### SQL Analysis

**1. Explore the 2005 tree census dataset**

```sql
SELECT
    *
FROM
    `bigquery-public-data.new_york_trees.tree_census_2005`
LIMIT 1000;
```

**2. Calculate the average tree diameter in 2005**

```sql
SELECT
    AVG(tree_dbh) AS average_tree_diameter
FROM
    `bigquery-public-data.new_york_trees.tree_census_2005`;
```

**3. Calculate the average tree diameter in 1995**

```sql
SELECT
    AVG(diameter) AS average_tree_diameter
FROM
    `bigquery-public-data.new_york_trees.tree_census_1995`;
```

**4. Calculate the average tree diameter in 2015**

```sql
SELECT
    AVG(tree_dbh) AS average_tree_diameter
FROM
    `bigquery-public-data.new_york_trees.tree_census_2015`;
```

**5. Compare average tree diameters across all three census years**

```sql
SELECT
    1995 AS census_year,
    AVG(diameter) AS average_tree_diameter
FROM
    `bigquery-public-data.new_york_trees.tree_census_1995`

UNION ALL

SELECT
    2005 AS census_year,
    AVG(tree_dbh) AS average_tree_diameter
FROM
    `bigquery-public-data.new_york_trees.tree_census_2005`

UNION ALL

SELECT
    2015 AS census_year,
    AVG(tree_dbh) AS average_tree_diameter
FROM
    `bigquery-public-data.new_york_trees.tree_census_2015`

ORDER BY
    census_year;
```

### Results

The average tree diameter results were:

| Census Year | Average Tree Diameter |
|---|---:|
| 1995 | 11.439 inches |
| 2005 | 12.833 inches |
| 2015 | 11.279 inches |

### Analysis & Interpretation

The results indicate that:

- The average tree diameter increased between 1995 and 2005.
- The average diameter decreased between 2005 and 2015.
- The 2015 average was slightly lower than the 1995 average.

These findings suggest that the average recorded tree diameter did not increase consistently across the three census periods.

However, the comparison represents changes in average measurements across separate census datasets, rather than the growth of the same individual trees over time.

### Results & Impact

- Successfully explored multiple tables within a public BigQuery dataset.
- Applied the `AVG()` aggregate function to calculate average tree diameters.
- Used `UNION ALL` to combine analytical results from multiple census years.
- Identified differences in average tree diameter across three census periods.
- Practiced interpreting aggregate results in the context of urban environmental data.

**Key Takeaway:** This project demonstrated how SQL aggregation and multi-table analysis can help identify trends and support evidence-based interpretation of environmental datasets.

---

# Overall Learning Outcomes

Through these four projects, I developed practical experience in several essential data analytics competencies.

| Competency | Practical Application |
|---|---|
| Data Cleaning | Handling missing values, removing records, and standardizing categorical data. |
| Data Preparation | Organizing datasets and defining appropriate data structures. |
| SQL Querying | Retrieving, filtering, and exploring large datasets. |
| Data Aggregation | Calculating averages and summarizing numerical information. |
| Data Analysis | Identifying patterns and comparing results across datasets. |
| Data Interpretation | Translating query results into meaningful analytical findings. |
| Data Documentation | Documenting analytical processes, queries, and findings. |

## Conclusion

These projects provided hands-on experience in solving different data-related problems, from improving raw dataset quality to extracting insights from large public databases.

By combining spreadsheet operations and SQL querying in Google BigQuery, I strengthened my ability to work with structured data, apply analytical techniques, and communicate findings in a clear and organized manner.

I will continue expanding this repository with additional data analytics projects as I develop my technical and analytical skills.

---

**Author:** Wahyu Aditya Bagus Mahardika  
**Field of Interest:** Data Analytics | Business Intelligence | Data-Driven Decision Making
