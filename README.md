# Online Retail Sales Analysis

## Goal
To find out which months, products and countries bring the most revenue for a UK-based online gift shop.

## Dataset
UCI Online Retail dataset: 541,909 transactions from Dec 2010 to Dec 2011.
Source: https://archive.ics.uci.edu/dataset/352/online+retail

## Tools Used
Python, pandas, matplotlib, Jupyter Notebook

## What I Did
1. Loaded the data (541,909 rows)
2. Cleaned it: removed duplicates, cancelled orders, zero or negative prices, and non-product rows like postage (522,697 rows remained)
3. Created a Revenue column (Quantity x UnitPrice) and a Month column
4. Analyzed revenue by month, product and country

## Key Findings
- Revenue peaks in November 2011 (about £1.45M), likely driven by Christmas shopping. Sales rise steadily from September to November.
- The UK accounts for about 85% of total revenue. Outside the UK, the Netherlands, Ireland (EIRE) and Germany are the top markets.
- The top product by revenue is the Regency Cakestand 3 Tier (about £174K), followed by Paper Craft Little Birdie and the White Hanging Heart T-Light Holder.
- Note: December 2011 looks low only because the data ends on 9 December.

  
## Charts
![Monthly Revenue](images/monthly_revenue.png)
![Top Products](images/top_products.png)
![Top Countries](images/top_countries.png)

## Files
- `Online_Retail_Analysis.ipynb`: full code and analysis
- `images/`: charts used in this README
