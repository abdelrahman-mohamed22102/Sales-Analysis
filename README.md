# Sales Data Analysis & Dashboard Project

## 1. Project Overview

This project focuses on analyzing historical sales data sourced from a flat Excel file and transforming it into a structured **star schema model** to support effective analytical reporting.  
Two dashboards were created to present descriptive insights across time, customer demographics, and sales behavior.

**Analysis Period:**  
- July 2005 – July 2008

**Primary Objectives:**
- Transform raw flat data into an analytical star schema
- Enhance the dataset through feature engineering
- Build clear, descriptive dashboards for business insights

---

## 2. Data Source

- **Source Type:** Flat file (Excel)
- **Date Range:** July 2005 to July 2008
- **Fact Table Size:** ~60,000 records

---

## 3. Data Modeling

The dataset was transformed into a **Star Schema** model to improve analytical performance and clarity.

### Model Components

- **Fact Table**
  - Sales transactions (~60K rows)
  - Measures: Revenue, COGS, Profit, Profit Margin

- **Dimension Tables**
  - Date
  - Customer
  - Product
  - Geography (where applicable)

---

## 4. Data Transformation & Feature Engineering

Examples of transformations and calculated features applied include:

- Calculating customer age from birthdate
- Creating age group classifications
- Sorting day names using day numbers
- Classifying days into weekday and weekend

---

## 5. Analysis & Dashboards

Examples of analytical enhancements and visualizations implemented in this project include:

- Developed charts using calculated measures from the fact table, such as:
  - Revenue
  - Cost of Goods Sold (COGS)
  - Profit
  - Profit Margin

- Developed bar charts showing yearly performance for revenue, profit, and number of transactions, incorporating an average benchmark line with conditional highlighting for years exceeding the average.


- Implemented interactive slicers to filter analysis by:
  - Year
  - Month
  - Country

- Developed a line chart for a selected year to visualize monthly profit performance, including:
  - Highlighting the top 3 performing months
  - Calculating the percentage contribution of these top 3 months relative to total annual profit

- Built a bar chart identifying the top 3 days achieving the highest profit

- Created a pie chart illustrating the percentage contribution of weekdays versus weekends

- Developed charts to analyze quarterly performance, showing:
  - Profit by quarter
  - Percentage contribution of each quarter within the year

---

## 6. Dashboards Overview

Two descriptive dashboards were developed.

### Dashboard 1 – Sales Overview
![Recording2025-12-25092405-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/a1dbf4e5-0d62-4b72-bb43-04040b4fa870)

**Notes:**
- Focuses on overall sales performance and long-term trends
- Presents key KPIs such as revenue, profit, and number of transactions
- Compares yearly performance using bar charts with average benchmark lines
- Highlights years performing above the overall average
- Supports high-level performance comparison across time
---

### Dashboard 2 – Product & Customer Analysis
![2-ezgif com-video-to-gif-converter (1)](https://github.com/user-attachments/assets/43d4e562-b05a-4ffa-b78e-67e99f9235a9)

**Notes:**
- Focuses on product performance and customer-related analysis
- Identifies top-performing products based on profit
- Analyzes customer segments using age groups
- Examines profit patterns across weekdays and weekends
- Highlights top-performing months and days contributing to overall profit
- Enables interactive analysis through year, month, and country slicers

---

## 7. Key Outcomes

- Successfully transformed flat data into a star schema model
- Enhanced analytical value through feature engineering
- Delivered two dashboards providing:
  - Time-based insights
  - Customer demographic analysis
  - Sales behavior by day and period
---

## 8. Key Insights

Based on the overall analysis across all years and countries, the following key findings were identified:

- The years **2007 and 2008** achieved the strongest performance, contributing approximately **67.1% of overall Profit**.

- **Weekdays** generated the majority of profit, accounting for around **72% of total profit**, compared to weekends.

- The months **May, June, and December** collectively contributed approximately **32% of total profit**, indicating notable seasonal concentration.

- Out of **606 available products**, only **158 products were sold**, showing that a limited subset of products drove sales activity.

- Customers aged **50 years and above** contributed approximately **41% of total profit**, highlighting this segment as a key revenue driver.

- Approximately **95% of products** are priced above **$150**, reflecting a predominantly high-value product portfolio.

- The **top 5 products** alone generated around **25% of total profit**, indicating a high concentration of profitability among a small number of products.

---

