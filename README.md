# Online Retail Sales Analysis

## Project Overview

An exploratory data analysis project using Python to analyze online retail transactions and identify patterns in sales performance, product revenue, geographical markets, and customer purchasing behaviour.

## Project Objective

The objective of this project is to explore and analyze retail transaction data, calculate revenue, identify sales trends, understand customer purchasing patterns, and generate meaningful business insights that can support data-driven decisions.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## Dataset

The project uses the **Online Retail Dataset** containing transaction records from December 2010 to December 2011.

The dataset includes:
- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

## Project Workflow

1. Loaded the retail transaction dataset using Pandas.
2. Performed initial data exploration and examined data types.
3. Identified missing values and duplicate records.
4. Cleaned the data and filtered transactions for sales analysis.
5. Calculated revenue using quantity and unit price.
6. Analyzed monthly revenue trends.
7. Identified top revenue-generating products and entries.
8. Compared revenue across different countries.
9. Analyzed customer revenue, order frequency, and average order value.
10. Performed RFM analysis to segment customers based on purchasing behaviour.

## Key Findings

### 1. Overall Sales Performance
- Total calculated revenue was approximately **£10.64 million**.
- Overall Average Order Value (AOV) was approximately **£533.17**.

### 2. Monthly Revenue Analysis
- November 2011 recorded the highest monthly revenue at approximately **£1.50 million**.
- February 2011 recorded the lowest monthly revenue at approximately **£522,546**.
- Revenue increased significantly between September and November 2011.
- December 2011 contains partial-month data.

### 3. Product Analysis
- DOTCOM POSTAGE was the highest-revenue entry at approximately **£206,249**.
- REGENCY CAKESTAND 3 TIER was the highest-revenue physical merchandise entry among the top 10.

### 4. Country Analysis
- The United Kingdom generated approximately **£9 million** in revenue.
- It contributed approximately **84.6%** of total calculated revenue.
- The Netherlands and EIRE were the next highest-revenue markets.

### 5. Customer Analysis
- Identified **4,338 customers** with recorded CustomerIDs.
- Customer 14646 generated the highest total revenue among identified customers.
- Customer 12748 placed the highest number of distinct orders.
- Customer 16446 had the highest average order value among identified customers, based on two orders.

### 6. RFM Customer Segmentation

Performed RFM analysis to understand customer purchasing behaviour using three metrics:

- **Recency:** How recently a customer made a purchase.
- **Frequency:** How often a customer made purchases.
- **Monetary:** How much a customer spent.

Customers were scored from 1 to 5 for each metric using quintile-based scoring.

Five customer segments were created using custom rule-based conditions:

- Champions
- Loyal Customers
- At Risk
- New Customers
- Others

This segmentation helps identify valuable customers and customers who may require targeted engagement or retention strategies.

## Data Cleaning and Methodology

- Removed exact duplicate records.
- Retained missing CustomerIDs for overall sales analysis.
- Excluded missing CustomerIDs from customer-level and RFM analyses.
- Filtered transactions to include only positive quantities and positive unit prices for the main revenue analysis.
- Excluded returns, zero-priced transactions, and negative-price adjustments from the filtered sales revenue calculations.

**Note:** The calculated revenue represents the filtered sales dataset, not profit or the total value of every original transaction.

## Repository Contents

- `Online_Retail_Sales_Analysis.ipynb` — Jupyter Notebook containing the complete exploratory data analysis, visualizations, and RFM segmentation.

## How to Run the Project

1. Download or clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Obtain the Online Retail dataset and upload `Online Retail.xlsx` to your Colab session.
4. Ensure the dataset file path matches the path used in the notebook.
5. Run the notebook cells from beginning to end.

## Conclusion

This project demonstrates the application of Python, Pandas, and Matplotlib for exploratory data analysis and business insight generation.

Through sales analysis, customer analysis, and RFM segmentation, the project identifies important revenue trends, key markets, and different customer purchasing patterns.

It provides a foundation for further work in customer analytics, business intelligence, and data-driven decision-making.
