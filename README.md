Project Overview

This project is an end-to-end Real Estate Market Analysis Dashboard built using Power BI to analyze property listings across multiple states and uncover insights related to pricing trends, property characteristics, market segmentation, and data quality.

The dashboard focuses on understanding how different factors such as location, property size, lot size, bedrooms, bathrooms, and listing status influence real estate prices.

The project also includes a dedicated data quality analysis section to evaluate missing values and preprocessing challenges before performing analysis.

Business Problem

The real estate market contains large amounts of property listing data, but raw data alone does not provide meaningful business insights.

This project aims to answer key business questions such as:

Which states have the highest average property prices?
How does property size influence listing price?
Do luxury properties have more bedrooms and larger lot sizes?
How does listing status affect average property pricing?
What property characteristics are most strongly associated with higher prices?
How reliable is the dataset and what missing value issues exist?

The goal is to transform raw property data into actionable insights that can support real estate investors, analysts, and market researchers.

Dashboard Pages
1. Executive Overview

Provides a high-level summary of the overall market.

Key metrics included:

Average Property Price
Median Property Price
Total Acre Lot Coverage
Top 10 States by Average Property Price
State-wise filtering for comparative analysis

Main objective:

Provide a quick overview of the overall real estate market.

2. Price Analysis

Focuses on price segmentation and pricing trends across property categories.

Analysis performed:

Average Price by Listing Status (For Sale, Sold, Ready to Build)
Average Bedrooms across different Price Groups
Average Price by Acre Lot Size Groups
Price segmentation from Budget to Ultra Luxury properties

Questions answered:

Which listing status has the highest average price?
How do property features vary across price segments?
How does lot size affect pricing?
3. Property Analysis

Explores relationships between physical property characteristics and pricing.

Analysis performed:

House Size vs Property Price correlation
Average Bedrooms and Bathrooms comparison by State
Acre Lot distribution analysis
Property characteristic comparisons across multiple states

Questions answered:

Does larger house size result in higher pricing?
How do bedrooms and bathrooms vary across regions?
Which property characteristics influence market value?
4. Data Quality Analysis

Evaluates data completeness and preprocessing quality.

Metrics analyzed:

Missing House Size Percentage
Missing Acre Lot Percentage
Missing Bedroom Percentage
Missing Bathroom Percentage

Purpose:

Identify incomplete data fields
Understand preprocessing challenges before analysis
Evaluate dataset reliability before modeling or reporting
Key Insights Generated

Some major findings from the analysis:

Premium and Ultra Luxury properties consistently have higher bedroom counts.
Properties with larger acre lots generally have higher average prices.
Significant differences exist in average property prices across states.
Listing status impacts pricing patterns, with For Sale properties showing higher average prices than sold listings.
Missing values were concentrated primarily in house size, acre lot, bedroom, and bathroom attributes.
Tools & Technologies Used
Power BI → Dashboard development and visualization
Power Query → Data cleaning and transformation
DAX (Data Analysis Expressions) → KPI calculations and custom measures
Microsoft Excel / CSV Dataset → Raw data source
Data Modeling → Relationships and calculated columns
Data Cleaning Process

The dataset contained missing values and inconsistent records.

Cleaning steps performed:

Identified null values in major columns
Checked missing value percentage for each feature
Created custom calculated columns for price segmentation
Grouped acre lot values into categorical ranges
Prepared cleaned dataset for analysis and visualization
Skills Demonstrated

This project demonstrates practical experience in:

**Data Analysis**
Exploratory Data Analysis (EDA)
Statistical Aggregation
Trend Analysis
Correlation Analysis
Data Segmentation
**Power BI**
Interactive Dashboard Development
KPI Cards
Slicers and Filters
DAX Measures
Data Modeling
Multi-page Dashboard Design
**Business Analysis**
Market Trend Analysis
Pricing Pattern Identification
Property Feature Comparison
Data Quality Assessment
Business Insight Generation
