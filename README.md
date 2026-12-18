# BuildPro-Advanced-Excel-Analysis
Advanced Excel project analysing sales performance, profitability, customer segmentation, logistics and revenue targets using Power Query, advanced formulas and an interactive dashboard.

# BuildPro Supply & Distribution – Advanced Excel Analysis

## Project Overview

This project presents an end-to-end sales, financial and logistics performance analysis for BuildPro Supply & Distribution, a fictional construction and industrial materials supplier, covering January to June 2026.

The project demonstrates advanced Microsoft Excel capabilities by transforming multiple raw datasets into a structured, refreshable analytical model and an interactive management dashboard.

## Project Objectives

- Clean, validate and reconcile multiple datasets.
- Analyse revenue, costs, profitability and sales performance.
- Evaluate customer segments and customer revenue concentration.
- Assess product profitability and branch performance.
- Compare recognized revenue against monthly sales targets.
- Evaluate delivery efficiency and logistics carrier performance.
- Develop an interactive dashboard to support business decision-making.

## Tools and Skills Applied

**Microsoft Excel**

- Data cleaning and validation
- Conditional formatting
- XLOOKUP
- SUMIFS, COUNTIFS and AVERAGEIFS
- IF and nested IF statements
- UNIQUE, SORT, FILTER and RANK.EQ
- Dynamic array formulas
- Financial reconciliation
- Customer segmentation and Pareto analysis
- PivotTables, PivotCharts and slicers
- Dynamic KPI cards

**Power Query**

- Data transformation
- Data type standardization
- Unpivoting columns
- Left outer joins
- M language custom columns
- Grouping and aggregation
- Query references and refreshable data connections

## Dataset Overview

| Dataset | Description |
|---|---|
| Order Lines | Sales transaction records |
| Products | Product information, categories, prices and costs |
| Customers | Customer details and segments |
| Deliveries | Delivery dates, statuses and logistics carriers |
| Monthly Targets | Monthly revenue targets for five branches |

The dataset contains synthetic business records created for analytical practice.

## Data Preparation and Transformation

The original dataset contained 1,454 order-line records. After removing duplicates, investigating invalid records and documenting exceptions, 1,412 valid order lines remained for analysis.

Product, customer, branch and delivery information was integrated using Excel lookup functions and Power Query merges.

Monthly revenue targets were transformed from wide format into long format using Power Query unpivoting.

Only delivered orders were included in recognized revenue, cost and profit calculations. Pending and cancelled orders were excluded from recognized sales.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Recognized Revenue | ₦213,110,828.75 |
| Recognized Cost | ₦159,156,000.00 |
| Gross Profit | ₦53,954,828.75 |
| Profit Margin | 25.32% |
| Revenue Target | ₦694,000,000.00 |
| Target Attainment | 30.71% |
| Distinct Valid Orders | 719 |
| Delivered Orders | 616 |
| On-Time Delivery Rate | 37.01% |

## Dashboard Preview

![BuildPro Performance Dashboard](BuildPro_Dashboard.png)

The interactive dashboard enables users to filter financial and delivery performance by branch and month. KPI cards and PivotCharts update dynamically based on slicer selections.

## Key Business Insights

- Revenue attainment was 30.71%, representing a shortfall of approximately ₦480.89 million against the overall revenue target.
- Abuja generated the highest recognized branch revenue of approximately ₦49.46 million.
- March recorded the highest monthly recognized revenue of approximately ₦44.23 million.
- Angle Grinder generated the highest recognized product profit of ₦5.91 million.
- Cement 50kg recorded the lowest product profit margin at 12.90%.
- Only 37.01% of delivered orders met their promised delivery deadlines, indicating opportunities for logistics improvement.
- Customer Pareto analysis of all order values showed that the top 20% of customers contributed 36.20% of total order value, indicating a relatively diversified customer base.

## Recommendations

1. Review branch revenue targets and implement targeted sales improvement strategies.
2. Evaluate logistics carrier performance and establish measurable delivery service standards.
3. Review product pricing, supplier costs and discount policies to improve low-profit-margin products.
4. Maintain strong relationships across customer segments while prioritizing profitable customer accounts.

## Project Files

- [Excel Analysis Workbook](BuildPro_Advanced_Excel_Analysis.xlsx)
- [Dashboard Preview](BuildPro_Dashboard.png)

## Conclusion

This project demonstrates my ability to manage a complete data analytics workflow, from data cleaning and transformation to advanced calculations, business performance analysis, interactive dashboard development and actionable recommendations.
