# Pet Retail Business Intelligence & Customer Analytics

## Project Overview
An end-to-end Power BI analytics project exploring sales performance, customer purchasing behaviour, and product performance using a sample pet retail dataset.

The project demonstrates data preparation, data modelling, DAX calculations, interactive dashboard development, and business insight generation.

**Note:** This is an independent portfolio project using sample data. It does not represent actual Heads Up For Tails business data.

## Business Objectives
- Evaluate overall sales performance and revenue trends.
- Understand customer purchasing frequency and repeat behaviour.
- Identify top-performing products and product categories.
- Compare revenue contribution across product lines.
- Translate analytical findings into actionable business recommendations.

## Dashboard Pages

### 1. Executive Overview
Overall business performance, revenue trends, key performance indicators, and product performance.

### 2. Customer Analytics
Customer segmentation, repeat purchasing, customer acquisition, and customer revenue contribution.

### 3. Product Analytics
Product-level revenue, units sold, category performance, and product line comparisons.

### 4. Business Insights & Recommendations
Key findings, data quality observations, and recommended business actions.

## Key Performance Indicators
- Total Revenue: $16.41K
- Total Orders: 267
- Identified Customers: 223
- Average Order Value: $61.45
- Repeat Customers: 34
- Repeat Customer Rate: 15.25%
- Revenue Growth: 50.83%

## Data Model
The project uses a star-schema approach with:

- **FactSales:** Transaction-level sales data.
- **DimDate:** Date dimension for time-based analysis.
- **DimProduct:** Product attributes and classifications.
- **DimCustomer:** Unique identified customers.

## Tools & Technologies
- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- GitHub

## Data Preparation & Methodology
- Cleaned and validated transaction records.
- Standardised date formats and data types.
- Checked missing values and duplicate records.
- Built relationships between fact and dimension tables.
- Created calculated measures for sales and customer analytics.
- Sales is calculated as Price × Quantity, following the original dataset documentation.
- Monetary values are presented in USD.

Some source records have missing customer IDs and product size information. These limitations were retained and considered during analysis.

## Key Business Insights
- Repeat purchasing represents an opportunity to strengthen customer retention.
- Purchase frequency analysis can support targeted replenishment and engagement campaigns.
- Product-level performance can help identify products suitable for promotions and cross-selling.
- Better customer and product data collection can improve future reporting.

## Repository Contents
- Final Power BI report (`.pbix`)
- Dashboard screenshots
- Project documentation

---

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](./01_Executive_Overview.png)

### 2. Customer Analytics
![Customer Analytics](./02_Customer_Analytics.png)

### 3. Product Analytics
![Product Analytics](./03_Product_Analytics.png)

### 4. Business Insights & Recommendations
![Business Insights](./04_Business_Insights_%26_Recommendations.png)
