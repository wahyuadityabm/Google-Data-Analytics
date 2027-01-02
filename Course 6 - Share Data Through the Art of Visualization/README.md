
# Data Analytics Portfolio: Spreadsheet Analysis, Tableau Visualization & Data Storytelling

## Project Overview

This repository contains six data analytics projects completed through hands-on activities and practical exercises. These projects demonstrate my ability to transform raw data into meaningful insights through data cleaning, spreadsheet analysis, data visualization, dashboard development, and presentation design.

The projects cover different stages of the data analytics lifecycle, from organizing and analyzing business data to communicating findings through interactive visualizations and stakeholder presentations.

The primary objective was to solve practical data-related problems, improve data accessibility, identify meaningful patterns, and support data-driven decision-making.

## Projects Included

| No. | Project | Tools |
|---|---|---|
| 1 | Monthly Sales Analysis and Visualization | Microsoft Excel |
| 2 | Global CO₂ Per Capita Visualization | Tableau |
| 3 | Global CO₂ Emissions Analysis Dashboard | Tableau |
| 4 | Multi-Source CO₂ Emissions Visualization | Tableau |
| 5 | Cosmetics, Inc. Sales Analysis and Visualization | Microsoft Excel |
| 6 | Global CO₂ Analysis: Stakeholder Presentation | Microsoft PowerPoint |

---

## 1. Monthly Sales Analysis and Visualization

**Tools:** Microsoft Excel

### Project Overview
This project focused on analyzing monthly sales performance for two products, Product A and Product B, using spreadsheet data and graphical visualization.

The objective was to transform numerical sales records into a visual representation that makes it easier to compare product performance and identify monthly sales patterns.

### Problem Statement
Raw monthly sales figures can be difficult to interpret when presented only in tabular form. Without an appropriate visualization, identifying differences between products and understanding sales trends across months can require additional effort.

### What I Did
- Organized and reviewed monthly sales data for Product A and Product B.
- Used Microsoft Excel to structure and prepare the sales information.
- Created a line chart to visualize monthly sales performance.
- Compared the sales trends of both products across the reporting period.
- Applied chart formatting to improve readability and facilitate comparisons.
- Interpreted the visualization to identify differences in sales performance.

### Key Findings
- Product A experienced more noticeable fluctuations in monthly sales.
- Product B demonstrated relatively more consistent sales performance throughout the observed period.
- The line chart made it easier to compare the sales movements of both products over time.

### Results and Impact
- Transformed raw sales figures into an accessible visual report.
- Improved the readability and interpretation of monthly sales performance.
- Made comparisons between products easier and more efficient.
- Demonstrated how spreadsheet visualization can support basic sales monitoring and business reporting.

---

## 2. Global CO₂ Per Capita Visualization

**Tools:** Tableau

### Project Overview
This project involved developing a geographical visualization of global CO₂ emissions per capita using country-level data.

The analysis aimed to explore how average CO₂ emissions per capita differ across countries and geographical regions.

### Problem Statement
Global emissions data contains information from many countries, making it difficult to understand geographical differences through conventional tables.

A geographical visualization provides a more intuitive way to identify variations in emissions across countries.

### What I Did
- Imported and prepared the CO₂ dataset in Tableau.
- Reviewed relevant dimensions and measures, including Country Name, Region, CO₂ (kt), and CO₂ Per Capita (metric tons).
- Used generated Latitude and Longitude fields to create a geographical map.
- Plotted countries as individual marks on the map.
- Applied color encoding to represent average CO₂ emissions per capita.
- Used circle size to provide an additional visual representation of the measure.
- Configured the visualization to make country-level comparisons easier.

### Key Findings
- CO₂ emissions per capita vary substantially across countries.
- The visualization displayed values ranging from approximately 0.03 to 54.42 metric tons.
- Countries with different geographical and economic contexts exhibit different per-capita emissions patterns.

### Results and Impact
- Converted country-level emissions data into an interactive geographical visualization.
- Made geographical differences in CO₂ emissions easier to identify.
- Improved the accessibility of complex environmental data.
- Demonstrated the value of geographical analytics in exploring global environmental patterns.

---

## 3. Global CO₂ Emissions Analysis Dashboard

**Tools:** Tableau

### Project Overview
This project focused on developing a Tableau dashboard that combines two complementary perspectives of global CO₂ emissions:

1. Average CO₂ emissions per capita by country.
2. Total CO₂ production by geographical region over time.

The dashboard was designed to provide stakeholders with a consolidated view of geographical differences and historical regional emissions trends.

### Problem Statement
Analyzing global CO₂ emissions requires understanding both country-level emissions intensity and regional emission volumes.

Looking at only one metric may provide an incomplete understanding of global emissions patterns. Separate visualizations also make it more difficult to compare different perspectives in one place.

### What I Did
- Connected the World Bank CO₂ dataset to Tableau.
- Identified relevant dimensions and measures for the analysis.
- Created a geographical map showing average CO₂ emissions per capita.
- Developed a time-series line chart showing total CO₂ production by region.
- Used Region as a categorical dimension to distinguish regional emission trends.
- Combined the visualizations into a single dashboard.
- Organized dashboard components to improve readability and support stakeholder exploration.

### Key Findings
- CO₂ emissions per capita show substantial differences across countries.
- East Asia & Pacific experienced a particularly strong increase in total CO₂ production during the later years displayed.
- Europe & Central Asia experienced a sharp increase around the early 1990s, followed by a comparatively stable trend.
- North America showed substantial growth over much of the observed period before declining in the final years.
- Other regions generally recorded lower total emissions than the leading regions.

### Results and Impact
- Consolidated geographical and historical emissions analysis into one dashboard.
- Enabled users to compare country-level and regional emissions patterns.
- Improved the accessibility of global emissions information for stakeholders.
- Demonstrated the ability to combine multiple visualizations into a coherent analytical dashboard.

---

## 4. Multi-Source CO₂ Emissions Visualization

**Tools:** Tableau, Data Integration, Data Visualization

### Project Overview
This project involved integrating multiple datasets to create a broader analytical view of CO₂ emissions and their relationship with other country-level indicators.

The analysis combined information from four major data categories:

- CO₂ emissions.
- Energy-related indicators.
- Gross Domestic Product (GDP).
- Total population.

The datasets were integrated using common country and year identifiers to support a multi-dimensional analysis.

### Problem Statement
Environmental and economic datasets are often stored separately and may have different structures.

Analyzing these datasets independently makes it difficult to examine potential relationships between emissions, economic activity, energy indicators, and population.

A consistent and integrated dataset is therefore necessary to support more comprehensive analysis.

### What I Did
- Reviewed and prepared the source datasets before integration.
- Identified common fields used to connect the datasets, including country and year.
- Integrated the datasets using country and year as common joining keys.
- Applied an inner join approach to retain records with matching identifiers across the integrated sources.
- Organized the resulting dataset for analytical use.
- Prepared the integrated data for visualization and further exploration in Tableau.
- Developed Tableau visualizations using the combined dataset.

### Data Integration Scope
The integrated dataset covered:

- 212 countries.
- 12 years of observations, from 2000 to 2011.
- 5,088 resulting records after the integration process.

### Results and Impact
- Combined multiple independent datasets into a unified analytical dataset.
- Improved data consistency by aligning country and year identifiers.
- Created a broader foundation for examining environmental, demographic, energy, and economic indicators.
- Reduced the need to analyze each source independently.
- Enabled more comprehensive multi-dimensional analysis through Tableau.

---

## 5. Cosmetics, Inc. Sales Analysis and Visualization

**Tools:** Microsoft Excel

### Project Overview
This project focused on analyzing purchasing activity across different stores for Cosmetics, Inc.

The objective was to summarize total purchases by store and communicate the results through a column chart.

### Problem Statement
Store-level purchasing records can be difficult to compare when presented only as raw transaction data.

A summarized view is needed to help identify differences in purchasing contributions across stores and make the results easier to communicate.

### What I Did
- Reviewed the original Cosmetics, Inc. dataset.
- Examined store-level purchasing information.
- Used the provided summary table containing Store Name and Total Purchases.
- Created a column chart to compare total purchases across stores.
- Excluded Candy's Beauty Supply from the displayed chart, as required by the activity.
- Applied an accessible blue color (`#0071BC`) to the chart series.
- Added chart titles and axis labels to improve interpretation.
- Preserved the original data worksheet.

### Key Findings
Based on the store-level summary:

- Rudiger Pharmacy recorded the highest total purchases at approximately $48,753.88.
- Elizabethtown Supply followed with approximately $46,644.42.
- Candy's Beauty Supply recorded approximately $23,541.02.
- Rockland's recorded approximately $12,794.67.

Candy's Beauty Supply was excluded from the final chart according to the activity instructions.

### Results and Impact
- Transformed store-level purchasing figures into a clear comparative visualization.
- Improved the readability of store purchasing performance.
- Made differences in total purchases easier to identify.
- Applied accessible chart formatting to improve visual communication.
- Demonstrated the use of Excel charts for business performance reporting.

---

## 6. Global CO₂ Analysis: Stakeholder Presentation

**Tools:** Microsoft PowerPoint, Tableau

### Project Overview
This project focused on communicating the findings of the global CO₂ analysis through a structured stakeholder presentation.

Using screenshots from the previously developed Tableau dashboard, I created a presentation that explains geographical differences in CO₂ emissions and regional production trends.

The presentation was designed for stakeholders who were interested in the analytical process, dashboard, and key findings but were not directly involved in the project.

### Problem Statement
Data analysis is not complete simply because insights have been generated. Findings must also be communicated effectively so that stakeholders can understand the results and their relevance.

Complex visualizations may become difficult to interpret without sufficient context and a clear narrative.

### What I Did
- Selected screenshots from the completed Tableau dashboard.
- Organized the visualizations into a structured PowerPoint presentation.
- Created a professional title slide containing the presentation title, presenter name, and date.
- Included the complete dashboard overview.
- Presented the geographical distribution of average CO₂ emissions per capita.
- Explained the regional trends in total CO₂ production.
- Summarized the main analytical findings into key takeaways.
- Created a closing slide highlighting the importance of data analysis.
- Structured the presentation to move from general context to specific findings.

### Presentation Structure
1. **Title Slide** – Introduction to the global CO₂ analysis.
2. **Dashboard Overview** – Overview of the Tableau dashboard and its two analytical views.
3. **Geographic Analysis** – Country-level differences in average CO₂ emissions per capita.
4. **Regional Trend Analysis** – Historical CO₂ production trends across seven regions.
5. **Key Takeaways** – Summary of the most important findings.
6. **Closing Slide** – Final message about turning data into clearer decisions.

### Results and Impact
- Transformed analytical findings into a structured stakeholder presentation.
- Improved the communication of complex environmental data.
- Connected visual evidence with meaningful analytical explanations.
- Demonstrated data storytelling and presentation development skills.
- Established a foundation for communicating data-driven insights to non-technical audiences.

---

## Technical Skills Demonstrated

Throughout these six projects, I applied and strengthened the following technical competencies:

| Category | Skills |
|---|---|
| Spreadsheet Analysis | Data organization, spreadsheet management, chart creation, data comparison |
| Data Cleaning & Preparation | Data inspection, data preparation, data structuring |
| Data Integration | Multi-source data integration, inner joins, key matching |
| Data Visualization | Line charts, column charts, geographical maps, time-series analysis |
| Dashboard Development | Tableau worksheets, dashboard composition, visual encoding |
| Data Analysis | Sales performance analysis, geographical comparison, trend analysis |
| Data Storytelling | Insight interpretation, presentation design, stakeholder communication |

## Tools & Technologies

- **Microsoft Excel** – Spreadsheet analysis, data organization, and business visualization.
- **Tableau** – Geographical visualization, time-series analysis, and interactive dashboard development.
- **Microsoft PowerPoint** – Stakeholder presentations and data storytelling.

## Overall Project Outcomes

These six projects demonstrate my ability to work through different stages of the data analytics process:

1. **Organize and prepare data** to ensure it is structured for analysis.
2. **Analyze business and environmental information** to identify relevant patterns.
3. **Integrate multiple datasets** to create a more comprehensive analytical foundation.
4. **Develop meaningful visualizations** that make complex information easier to understand.
5. **Build dashboards** that combine different analytical perspectives.
6. **Communicate findings effectively** through structured presentations.

By completing these projects, I strengthened my practical understanding of how data analytics can transform raw information into meaningful insights and support more informed decision-making.

## Conclusion

This portfolio reflects my interest in data analytics, business intelligence, and data-driven problem-solving.

Through practical projects involving sales analysis, environmental data, multi-source integration, dashboard development, and stakeholder communication, I developed a stronger understanding of how analytical tools can be applied to real-world data challenges.

I believe that effective data analytics goes beyond processing numbers. It involves identifying the right questions, preparing reliable data, discovering meaningful insights, and communicating the results in a way that supports better decisions.

---

**Author:** Wahyu Aditya Bagus Mahardika

**Focus Areas:** Data Analytics | Business Intelligence | Data Visualization | Data Storytelling

**Tools:** Microsoft Excel | Tableau | Microsoft PowerPoint
