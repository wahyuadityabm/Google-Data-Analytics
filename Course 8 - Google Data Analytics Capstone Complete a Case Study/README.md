# Data Analytics Projects | Google Data Analytics Professional Certificate | Course 8

## Overview

This repository contains three end-to-end data analytics case studies completed as part of my learning journey in the **Google Data Analytics Professional Certificate**.

The projects demonstrate how data analytics can be applied to solve business problems, identify meaningful patterns, and generate actionable recommendations across different industries, including transportation, wellness technology, and retail.

Each case study follows the six stages of the data analytics process:

**Ask → Prepare → Process → Analyze → Share → Act**

Using Python and various data analytics libraries, I performed data cleaning, transformation, exploratory data analysis (EDA), statistical analysis, data visualization, and business interpretation.

**All three Jupyter Notebook files have been executed, and their execution results have been saved directly in the notebooks.** Therefore, readers can explore the generated outputs, tables, analytical findings, and visualizations directly through GitHub without having to execute the code themselves.

---

## Case Studies

### 1. Cyclistic Bike-Share Analysis

**Business Domain:** Transportation & Mobility  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

#### Business Problem

Cyclistic, a fictional bike-sharing company, aims to increase annual membership subscriptions by converting casual riders into annual members.

The marketing team needs to understand how casual riders and annual members use the bike-sharing service differently to develop more effective customer acquisition strategies.

**Key Business Question:**

How do annual members and casual riders use Cyclistic bikes differently, and how can these differences support membership conversion strategies?

#### Analytical Approach

I analyzed the provided Divvy bike-sharing trip datasets from Q1 2019 and Q1 2020.

The analysis included:

- Combining datasets from different years with inconsistent column structures.
- Standardizing column names and rider categories.
- Cleaning invalid timestamps, missing rider classifications, and invalid ride durations.
- Calculating ride duration using trip start and end timestamps.
- Creating additional variables, including weekday, month, year, and starting hour.
- Comparing ride frequency and duration between casual riders and annual members.
- Analyzing usage patterns by weekday and time of day.
- Identifying frequently used starting stations.
- Developing visualizations to communicate behavioral differences.

#### Key Findings & Outcomes

The analysis explored:

- Differences in ride volume between casual riders and annual members.
- Differences in average and median ride duration.
- Preferred riding days and peak usage hours.
- Differences in station usage patterns.
- Behavioral characteristics distinguishing the two customer segments.

The executed notebook contains the generated analytical outputs and visualizations, allowing readers to review the results directly.

#### Business Impact & Recommendations

Based on the observed usage patterns, I developed the following recommendations:

1. **Targeted Membership Campaigns:** Develop campaigns addressing the different usage behaviors of casual riders and annual members.
2. **Weekend and Leisure-Oriented Promotions:** Consider promotions targeting casual riders during periods of relatively high riding activity.
3. **Membership Conversion Opportunities:** Explore membership benefits that align with casual riders' observed frequency and duration of use.
4. **Location-Based Marketing:** Use popular starting stations as potential locations for targeted promotional activities.

**Business Value:** Provides a data-driven foundation for customer segmentation and more targeted annual membership acquisition strategies.

*Scope limitation: The analysis covers Q1 2019 and Q1 2020, rather than complete calendar years. Findings should therefore be interpreted as a first-quarter comparison.*

---

### 2. Bellabeat – Smart Device Usage Analysis

**Business Domain:** Wellness Technology & Consumer Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

#### Business Problem

Bellabeat is a wellness technology company that develops smart products designed to help users understand and improve their daily health and wellness habits.

The company wants to explore smart-device usage patterns to identify behavioral trends that could support its marketing strategy, particularly for the Bellabeat Leaf product.

**Key Business Questions:**

- What trends can be identified in daily physical activity, sedentary behavior, and sleep patterns?
- How do smart-device users interact with their devices throughout the day?
- How can these insights support Bellabeat's product positioning and marketing strategy?

#### Analytical Approach

I explored the Fitbit Fitness Tracker dataset, which contains activity, sleep, and smart-device usage observations collected from March 12 to April 11, 2016.

The analysis included:

- Extracting and inspecting multiple CSV datasets.
- Assessing missing values, duplicate records, and data consistency.
- Cleaning and standardizing participant identifiers and date-time variables.
- Analyzing daily activity metrics, including steps, distance, calories, and active and sedentary minutes.
- Deriving sleep sessions from minute-level sleep observations.
- Combining activity and sleep information using participant identifiers and calendar dates.
- Analyzing hourly activity and intensity patterns.
- Categorizing usage into morning, afternoon, evening, and night periods.
- Comparing participant-level behavioral patterns.
- Creating visualizations to communicate activity and sleep trends.

#### Key Findings & Outcomes

The analysis explored:

- Daily physical activity and step-count patterns.
- Differences in active and sedentary behavior.
- Sleep duration and sleep-session characteristics.
- Hourly activity and intensity distributions.
- Potential relationships between daily activity and sleep observations.

The executed notebook presents the processed data, generated summaries, analytical findings, and visualizations.

#### Business Impact & Recommendations

Based on the observed behavioral patterns, I proposed the following opportunities:

1. **Promote Achievable Daily Movement Goals:** Develop personalized content encouraging manageable daily movement goals and short activity breaks.
2. **Integrate Activity and Sleep Insights:** Connect activity and sleep information to improve users' awareness of everyday wellness habits.
3. **Implement Time-Based Personalized Engagement:** Test notification timing and content based on observed activity patterns throughout the day.

Potential performance indicators for future marketing experiments include user engagement, onboarding completion, retention, notification opt-out rates, and membership conversion.

**Business Value:** Demonstrates how consumer behavioral data can support wellness product positioning, personalized engagement, and data-driven marketing experimentation.

*Scope limitation: The dataset represents a relatively small group of Fitbit users over approximately one month in 2016. Findings are descriptive and should not be generalized to all consumers or interpreted as causal relationships.*

---

### 3. Amazon Bestsellers – Retail & Product Analysis

**Business Domain:** Retail, E-Commerce & Product Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

#### Business Problem

An online bookstore wants to better understand bestselling book characteristics and market patterns to support product assortment planning, pricing strategies, and marketing decisions.

Business stakeholders need structured insights into bestseller categories, customer ratings, review activity, pricing distributions, and author appearances.

**Key Business Question:**

How can historical bestseller-list data be analyzed to identify product and market patterns that support retail merchandising and marketing decisions?

#### Analytical Approach

I analyzed the Amazon Top 50 Bestselling Books dataset, containing annual bestseller-list records from 2009 to 2019.

The dataset includes book titles, authors, user ratings, review counts, prices, years, and genres.

The analysis included:

- Loading and inspecting the dataset.
- Standardizing column names and data types.
- Cleaning missing values and duplicate records.
- Validating numerical fields, including ratings, review counts, prices, and years.
- Analyzing bestseller representation by genre.
- Comparing annual genre composition and trends.
- Examining author appearances across annual bestseller lists.
- Evaluating user ratings and review distributions.
- Analyzing price distributions and price bands by genre.
- Exploring relationships among ratings, review counts, and prices.
- Creating visualizations to communicate product and category patterns.
- Exporting cleaned datasets and aggregated analytical outputs.

#### Key Findings & Outcomes

The analysis generated insights into:

- Representation of Fiction and Non Fiction books in the selected bestseller lists.
- Changes in genre composition across the observed years.
- Authors with frequent appearances in annual bestseller lists.
- Differences in rating and review characteristics.
- Price distributions and pricing patterns across genres.
- Potential relationships among book ratings, review counts, and listed prices.

The executed notebook contains the calculated summaries, analytical outputs, and visualizations.

#### Business Impact & Recommendations

Based on the analysis, I developed the following recommendations:

1. **Data-Driven Product Assortment Planning:** Use bestseller genre representation as an initial reference for assortment planning, supported by actual sales and profitability data.
2. **Price-Band Merchandising:** Explore pricing-based product filters, promotional placements, and bundle strategies through controlled experiments.
3. **Author and Title-Based Marketing:** Use recurring author appearances to identify opportunities for curated collections and themed promotions.
4. **Customer Review Optimization:** Leverage ratings and review counts as supporting information in product-page design and customer discovery.

Additional business metrics recommended for future analysis include sales volume, gross margin, inventory turnover, conversion rate, average order value, and repeat purchase rate.

**Business Value:** Provides a structured understanding of bestseller-list composition and product characteristics to support retail merchandising, pricing experiments, and marketing planning.

*Scope limitation: The dataset contains selected annual Top 50 bestseller-list records, not complete Amazon sales or transaction data. Review counts cannot be treated as sales volume, and listed prices do not establish price elasticity or profitability.*

---

## Technical Skills Demonstrated

| Category | Skills & Tools |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Data Cleaning | Missing Value Handling, Duplicate Detection, Data Standardization, Data Validation |
| Exploratory Data Analysis | Descriptive Statistics, Distribution Analysis, Trend Analysis, Comparative Analysis |
| Data Visualization | Matplotlib, Seaborn |
| Data Transformation | Data Type Conversion, Feature Engineering, Data Aggregation, Data Merging |
| Business Analytics | Customer Segmentation, Behavioral Analysis, Product Analysis, Marketing Insights |
| Analytical Framework | Ask, Prepare, Process, Analyze, Share, Act |
| Development Environment | Google Colab, Jupyter Notebook |
| Reporting | Executive Summaries, Data-Driven Recommendations, Analytical Documentation |

---

## Repository Structure

```text
Google-Data-Analytics-Case-Studies/
│
├── Cyclistic_Bike_Share_Case_Study_1.ipynb
│
├── Bellabeat_Case_Study_2.ipynb
│
├── Amazon_Bestsellers_Case_Study_3.ipynb
│
└── README.md
```

Each notebook contains:

- Business problem and analytical objectives.
- Data preparation and cleaning procedures.
- Python code and data transformation steps.
- Exploratory data analysis.
- Generated tables and statistical summaries.
- Data visualizations and charts.
- Key findings and business recommendations.
- Relevant analytical limitations.

**Notebook execution status:** All three notebooks have been executed, and their outputs have been saved in the notebook files.

---

## How to Explore the Projects

### View the Results Directly on GitHub

You can open each `.ipynb` file directly through GitHub to explore:

- Python code and analytical workflows.
- Previously executed code cells.
- Generated tables and data summaries.
- Charts and visualizations.
- Analytical findings and recommendations.

No additional execution is required to view the saved notebook outputs.

### Reproduce the Analysis

To reproduce the analysis:

1. Open the notebook in Google Colab or a compatible Jupyter Notebook environment.
2. Obtain and upload the required source dataset.
3. Execute the notebook cells sequentially.
4. Review the generated outputs and visualizations.
5. Access the exported analytical datasets when generated by the notebook.

**Note:** The original datasets are separate from the notebooks and may need to be obtained from their respective sources or supplied separately, subject to applicable licensing and attribution requirements.

---

## Overall Project Outcomes

These three case studies demonstrate the application of data analytics to different business contexts.

| Case Study | Business Focus | Main Analytical Contribution |
|---|---|---|
| Cyclistic Bike-Share | Customer Behavior & Transportation | Identifying differences between casual riders and annual members to support membership marketing strategies. |
| Bellabeat | Consumer Behavior & Wellness Technology | Exploring activity, sleep, and device usage patterns to support personalized wellness engagement. |
| Amazon Bestsellers | Retail & Product Analytics | Analyzing bestseller composition, genre representation, pricing, ratings, and author appearances to support merchandising decisions. |

### Key Competencies Developed

Through these projects, I demonstrated the ability to:

- Translate business questions into structured analytical tasks.
- Process and analyze multiple datasets using Python.
- Identify data quality issues and prepare reliable analytical datasets.
- Extract meaningful patterns through exploratory data analysis.
- Communicate findings using clear and informative visualizations.
- Translate analytical results into practical business recommendations.
- Recognize data limitations and avoid unsupported business conclusions.
- Develop reproducible analytical workflows.
- Save and present executed notebook outputs for transparent and accessible reporting.

---

## Conclusion

These three case studies represent my practical application of data analytics concepts to business-oriented scenarios.

By combining data preparation, Python-based analysis, visualization, and business interpretation, I strengthened my understanding of how data can be transformed into actionable insights across transportation, wellness technology, and retail industries.

All three notebooks include saved execution outputs, enabling reviewers to explore both the analytical process and its results directly through GitHub.

I believe effective data analytics goes beyond producing charts and calculating statistics. It requires understanding business problems, validating information quality, interpreting findings responsibly, and communicating recommendations that support better decisions.

**Thank you for visiting my repository!**
