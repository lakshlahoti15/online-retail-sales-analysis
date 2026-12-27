# Online Retail Sales Analysis

## Project Overview
An exploratory data analysis project using Python to analyze online retail transactions and identify patterns in sales performance, product revenue, geographical markets, and customer purchasing behaviour.

## Objective
To explore and analyze retail transaction data, calculate revenue, identify sales trends, and extract meaningful business insights that can support data-driven decisions.

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## Project Workflow
1. Loaded and explored the retail transaction dataset.
2. Examined missing values and duplicate records.
3. Cleaned the data and filtered transactions for sales analysis.
4. Calculated revenue using quantity and unit price.
5. Analyzed monthly revenue trends.
6. Identified top revenue-generating products and entries.
7. Compared revenue across countries.
8. Analyzed customer revenue, order frequency, and average order value.

## Key Findings
- Total calculated revenue: approximately **£10.64 million**.
- November 2011 recorded the highest monthly revenue.
- The United Kingdom contributed approximately **84.6%** of calculated revenue.
- Customer 14646 generated the highest total revenue among identified customers.
- Customer 12748 had the highest number of distinct orders among identified customers.

## Data Cleaning Note
The sales analysis uses transactions with positive quantities and positive unit prices. Returns, zero-priced transactions, and negative-price adjustments are excluded from this revenue analysis. Missing CustomerIDs are retained for overall sales analysis but excluded from customer-level analysis.

## Repository Contents
- `Online_Retail_Sales_Analysis.ipynb` — Notebook containing the complete analysis.

## How to Run
1. Download the notebook from this repository.
2. Open it in Google Colab.
3. Upload the `Online Retail.xlsx` dataset when required, or update the file path.
4. Run the notebook cells from top to bottom.

## Conclusion
This project demonstrates the use of Python, Pandas, and Matplotlib for exploratory data analysis and business insight generation from retail transaction data.
