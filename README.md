#Sales Performance Dashboard (2020-22) using Power BI
## Project Objective
To analyze computer hardware sales data from 2020-22 in one interactive Power BI dashboard.
To track sales, cost, profit, and quantity, and identify top categories, brands, and states.
To evaluate supervisor performance and support data-driven business decisions.

## Project Overview
- I developed an interactive **Power BI dashboard** that analyzes computer hardware sales across India from **January 2020 to December 2022**.
- The goal is to turn raw sales data into clear insights on products, brands, regions, and team performance.

## Dataset
- **File:** `Sales_Data.xlsx` with 3 sheets:
  - `Sales_Data`: 5,095 orders with order number, customer, date, status, product, category, brand, cost, sales, quantity, and assigned supervisor
  - `State_list`: 35 Indian states and union territories with state codes
  - `Supervisor`: 6 supervisors with their profile images
- **Order status:** Order, Processing, Shipped, and Delivered
- **Coverage:** 11 brands and 35 states and union territories

## Key Metrics (KPIs)
- **Total Sales:** 99M
- **Total Cost:** 76M
- **Total Profit:** 23M
- **Total Quantity:** 13K units
- **Total Transactions:** 5,095

## Dashboard Features
- **Total Quantity by Category:** Bar chart across 13 product categories. Monitor (1,843), Mouse (1,496), and CPU (1,450) are the top sellers.
- **Sum of Sales by State:** Map showing regional sales distribution across India.
- **Total Sales by Brand:** Pie chart where Intel leads with 18.89%, followed by Samsung and Dell.
- **Supervisor Panel:** Slicer to filter every visual by team member (Aadil Khan, Aarvi Gupta, Advika Joshi, Ajay Sharma, Roshan Kumar, Vijay Singh).
- **Dark tech-themed layout** with KPI cards for a quick overview.

## Key Insights
- Monitors, mice, and CPUs account for the highest sales volume.
- Intel, Samsung, and Dell together contribute nearly half of the total sales.
- Sales are spread across 35 states and union territories, with some regions showing noticeably higher demand.
- Overall profit margin is about **23%** of total sales.

## Tools & Skills Used
- **Power BI Desktop:** data modeling, DAX measures, and interactive visuals
- **MS Excel:** source data
- **Techniques:** data cleaning, table relationships, KPI cards, slicers, map and chart visualization

## Repository Contents
- `Sales_Data.xlsx`: dataset
- `Sales_Dashboard.pbix`: Power BI dashboard file
- `Dashboard.png`: dashboard screenshot

## Business Use
- Track sales, cost, and profit at a glance
- Identify best-selling products and top brands
- Find high-demand regions
- Evaluate individual supervisor performance
