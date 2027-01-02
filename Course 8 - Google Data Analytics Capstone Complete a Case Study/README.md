# Data Analytics Projects | Google Data Analytics Professional Certificate | Course 8

## Overview

This repository contains three end-to-end data analytics case studies developed as part of my learning journey in the **Google Data Analytics Professional Certificate**.

Each project applies a structured, data-driven approach to solving business problems by transforming raw datasets into meaningful insights and actionable recommendations.

Throughout these projects, I practiced the six stages of the data analytics process:

**Ask → Prepare → Process → Analyze → Share → Act**

Using Python, Pandas, NumPy, Matplotlib, and Seaborn in Google Colab, I performed data cleaning, transformation, exploratory data analysis (EDA), statistical summaries, data visualization, and business-oriented interpretation.

The main objective was to demonstrate how data analytics can support business decisions in different industries, including transportation, wellness technology, and retail.

---

## Case Studies

### 1. Cyclistic Bike-Share Analysis
**Business Domain:** Transportation & Mobility  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

#### Business Problem

Cyclistic, a fictional bike-sharing company, aims to increase its annual membership subscriptions by converting casual riders into annual members.

However, the marketing team needs a better understanding of how casual riders and annual members use the bike-sharing service differently.

The key business question was:

**How do annual members and casual riders use Cyclistic bikes differently, and how can these differences support membership conversion strategies?**

#### Analytical Approach

I analyzed the provided Divvy bike-sharing trip datasets from Q1 2019 and Q1 2020 to identify differences in riding behavior between casual riders and annual members.

The analysis involved:

- Combining datasets from two different years with inconsistent column structures.
- Standardizing column names and rider categories.
- Cleaning invalid timestamps, missing rider classifications, and invalid ride durations.
- Calculating ride duration from trip start and end timestamps.
- Creating additional analytical variables, including weekday, month, year, and starting hour.
- Comparing ride frequency and ride duration between casual riders and annual members.
- Analyzing usage patterns by weekday and time of day.
- Identifying the most frequently used starting stations for each rider category.
- Developing visualizations to communicate behavioral differences.

#### Key Findings & Outcomes

The analysis generated insights into:

- Differences in total ride volume between casual riders and annual members.
- Differences in average and median ride duration.
- Preferred riding days and peak usage hours for each customer segment.
- Differences in station usage patterns.
- Potential behavioral characteristics that distinguish casual riders from annual members.

The notebook also generates executive findings directly from the cleaned dataset, ensuring that reported metrics are calculated rather than manually assumed.

#### Business Impact & Recommendations

Based on the observed usage patterns, I developed several marketing recommendations:

1. **Targeted Membership Campaigns:** Develop campaigns that address the different usage behaviors of casual riders and annual members.
2. **Weekend and Leisure-Oriented Promotions:** Consider campaigns targeting casual riders during periods when their riding activity is relatively high.
3. **Membership Conversion Opportunities:** Explore membership benefits that align with the observed frequency and duration of casual rides.
4. **Location-Based Marketing:** Use popular starting stations as potential locations for targeted promotional activities.

**Business Value:** The analysis provides Cyclistic's marketing team with a data-driven foundation for understanding customer segmentation and developing more targeted annual membership acquisition strategies.

> **Scope limitation:** The analysis covers Q1 2019 and Q1 2020, rather than a complete year of data. Therefore, the findings should be interpreted as a first-quarter comparison and not as a representation of all seasonal riding behavior.

---

### 2. Bellabeat – Smart Device Usage Analysis
**Business Domain:** Wellness Technology & Consumer Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

#### Business Problem

Bellabeat is a wellness technology company that develops smart products designed to help users understand and improve their daily health and wellness habits.

The company wants to explore how consumers use non-Bellabeat smart devices to identify behavioral trends that could support its marketing strategy, particularly for the Bellabeat Leaf product.

The key business questions were:

- What trends can be identified in daily physical activity, sedentary behavior, and sleep patterns?
- How do smart device users interact with their devices throughout the day?
- How can these behavioral insights support Bellabeat's product positioning and marketing strategy?

#### Analytical Approach

I explored the Fitbit Fitness Tracker dataset, which contains activity, sleep, and smart-device usage observations collected from March 12 to April 11, 2016.

The analysis involved:

- Extracting and inspecting multiple CSV datasets from the provided ZIP archive.
- Assessing data quality, missing values, duplicate records, and data consistency.
- Cleaning and standardizing participant identifiers and date-time variables.
- Analyzing daily activity metrics, including steps, distance, calories, and active and sedentary minutes.
- Deriving sleep sessions from minute-level sleep observations.
- Combining activity and sleep information using participant identifiers and calendar dates.
- Analyzing hourly activity and intensity patterns.
- Categorizing usage into morning, afternoon, evening, and night periods.
- Comparing participant-level behavioral patterns.
- Creating visualizations to communicate activity and sleep trends.

#### Key Findings & Outcomes

The analysis explored several dimensions of smart-device usage:

- Daily physical activity and step-count patterns.
- Differences in active and sedentary behavior.
- Sleep duration and sleep-session characteristics.
- Hourly activity and intensity distributions.
- Potential relationships between daily activity and sleep observations.

The notebook generates key findings from the processed dataset and presents the results through descriptive summaries and visualizations.

#### Business Impact & Recommendations

Based on the observed behavioral patterns, I proposed three strategic marketing opportunities for Bellabeat:

1. **Promote Achievable Daily Movement Goals:** Develop personalized app content that encourages manageable daily movement goals and short activity breaks.
2. **Integrate Activity and Sleep Insights:** Connect daily activity and sleep information to help users become more aware of their everyday wellness habits.
3. **Implement Time-Based Personalized Engagement:** Test notification timing and content based on observed activity patterns throughout the day.

I also proposed performance indicators for future marketing experiments, including user engagement, onboarding completion, retention, notification opt-out rates, and membership conversion.

**Business Value:** The analysis demonstrates how consumer behavioral data can support wellness product positioning, personalized engagement strategies, and data-driven marketing experimentation.

> **Scope limitation:** The dataset represents a relatively small group of Fitbit users over approximately one month in 2016. The findings are descriptive and should not be generalized to all consumers or interpreted as evidence of causal relationships. The dataset also does not contain Bellabeat customer or marketing conversion data.

---

### 3. Amazon Bestsellers – Retail & Product Analysis
**Business Domain:** Retail, E-Commerce & Product Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

#### Business Problem

An online bookstore wants to better understand the characteristics and composition of bestselling books to support product assortment planning, pricing strategies, and marketing decisions.

However, business stakeholders need structured insights into bestseller categories, customer ratings, review activity, pricing distributions, and author appearances.

The key business question was:

**How can historical bestseller-list data be analyzed to identify product and market patterns that support retail merchandising and marketing decisions?**

#### Analytical Approach

I analyzed the Amazon Top 50 Bestselling Books dataset, containing annual bestseller-list records from 2009 to 2019.

The dataset includes book titles, authors, user ratings, review counts, prices, publication-list years, and genres.

The analysis involved:

- Loading and inspecting the provided dataset.
- Standardizing column names and data types.
- Cleaning missing values and duplicate records.
- Validating numerical fields, including ratings, review counts, prices, and years.
- Analyzing bestseller representation by genre.
- Comparing annual genre composition and trends.
- Examining author appearances across annual bestseller lists.
- Evaluating user ratings and review distributions.
- Analyzing price distributions and price bands by genre.
- Exploring relationships between ratings, review counts, and prices.
- Creating visualizations to communicate product and category patterns.
- Exporting cleaned datasets and aggregated analytical outputs for further analysis.

#### Key Findings & Outcomes

The analysis generated insights into:

- The representation of Fiction and Non Fiction books in the selected bestseller lists.
- Changes in genre composition across the observed years.
- Authors with frequent appearances in annual bestseller lists.
- Differences in rating and review characteristics.
- Price distribution and pricing patterns across genres.
- Potential relationships among book ratings, review counts, and listed prices.

The notebook automatically calculates headline metrics from the cleaned dataset, making the findings reproducible when the source data is updated.

#### Business Impact & Recommendations

Based on the analysis, I developed several recommendations for an online bookstore:

1. **Data-Driven Product Assortment Planning:** Use bestseller genre representation as an initial reference for assortment planning, supported by actual sales, inventory, and profitability data.
2. **Price-Band Merchandising:** Explore pricing-based product filters, promotional placements, and bundle strategies through controlled experiments.
3. **Author and Title-Based Marketing:** Use recurring author appearances to identify opportunities for curated collections and themed promotional campaigns.
4. **Customer Review Optimization:** Leverage ratings and review counts as supporting information in product-page design and customer discovery.

I also identified additional business metrics that should be incorporated into future analysis, including sales volume, gross margin, inventory turnover, conversion rate, average order value, and repeat purchase rate.

**Business Value:** The analysis provides a structured understanding of bestseller-list composition and product characteristics that can support retail merchandising, pricing experiments, and marketing planning.

> **Scope limitation:** The dataset contains selected annual Top 50 bestseller-list records, not complete Amazon sales or transaction data. Review counts cannot be treated as sales volume, and the listed prices do not establish price elasticity or profitability. The currency is also not explicitly identified in the dataset.

---

## Technical Skills Demonstrated

Across the three case studies, I applied and strengthened the following technical and analytical skills:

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

## Overall Project Outcomes

These three case studies demonstrate the application of data analytics to different business contexts.

| Case Study | Business Focus | Main Analytical Contribution |
|---|---|---|
| Cyclistic Bike-Share | Customer Behavior & Transportation | Identifying differences between casual riders and annual members to support membership marketing strategies. |
| Bellabeat | Consumer Behavior & Wellness Technology | Exploring activity, sleep, and device usage patterns to support personalized wellness engagement. |
| Amazon Bestsellers | Retail & Product Analytics | Analyzing bestseller composition, genre representation, pricing, ratings, and author appearances to support merchandising decisions. |

### Overall Impact

Through these projects, I demonstrated the ability to:

- Translate business questions into structured analytical tasks.
- Process and analyze multiple datasets using Python.
- Identify data quality issues and prepare reliable analytical datasets.
- Extract meaningful patterns through exploratory data analysis.
- Communicate findings using clear and informative visualizations.
- Translate analytical results into practical business recommendations.
- Recognize data limitations and avoid unsupported business conclusions.
- Produce reproducible analytical workflows and export structured outputs for further analysis.

Most importantly, these projects strengthened my ability to bridge the gap between **data analysis and business decision-making**.

---

## Repository Structure

The repository contains the following case study notebooks:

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

Each notebook includes the analytical workflow, Python implementation, data processing steps, visualizations, key findings, business recommendations, and relevant limitations.

---

## How to Explore the Projects

1. Open the `.ipynb` notebook corresponding to the case study you want to explore.
2. Review the business problem and analytical objectives.
3. Run the notebook in Google Colab or a compatible Jupyter Notebook environment.
4. Upload the required source dataset when prompted.
5. Execute the notebook cells sequentially to reproduce the analysis, visualizations, and exported outputs.

**Note:** The original datasets are separate from the notebooks and may need to be obtained from their respective sources or supplied separately, subject to applicable licensing and attribution requirements.

---

## Conclusion

These three case studies represent my practical application of data analytics concepts to real-world-inspired business scenarios.

By combining data preparation, Python-based analysis, visualization, and business interpretation, I developed a stronger understanding of how data can be transformed into actionable insights across transportation, wellness technology, and retail industries.

I believe that effective data analytics goes beyond producing charts and calculating statistics. It requires understanding business problems, validating the quality of information, interpreting findings responsibly, and communicating recommendations that can support better decisions.

**Thank you for visiting my repository!**

