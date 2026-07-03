# Olist Brazilian E-Commerce: Business Performance Analysis

End-to-end data analytics project exploring ~100k orders from the Olist marketplace (2016–2018) to identify revenue drivers, growth opportunities, and operational issues affecting customer satisfaction.

## Problem
Which regions, product categories, and operational factors are driving (or holding back) revenue growth and customer satisfaction on the Olist marketplace?

## Approach
1. **Data Cleaning** — loaded 7 related tables (orders, customers, order items, products, payments, reviews, sellers), checked for missing values, converted date fields, merged into one working dataset.
2. **Exploratory Data Analysis** — customer geography, revenue by state/category/month, payment methods, delivery performance, review scores, top sellers.
3. **Visualization** — bar charts and trend lines built with Matplotlib/Seaborn.
4. **Business Recommendations** — translated findings into concrete action items.

## Key Findings
- **São Paulo drives ~37% of total revenue** and has by far the largest customer base — the business is heavily dependent on one region.
- **SP is still the fastest-growing core market (+30.4%)**, alongside emerging states RR and MS (+36%+ growth).
- **Revenue is seasonal**, with a clear Black Friday spike (Nov 2017) and steady ~R$1M+/month through mid-2018.
- **Delivery delays are a real problem:** average delivery takes 12 days, but some orders take up to 209 days — likely linked to the 11.5% of reviews rated 1-star.
- **Credit card dominates checkout** (~74% of orders).
- **Seller revenue is concentrated** among a small group of top sellers.

## Recommendations
- Invest further in São Paulo logistics/fulfillment given its outsized share of revenue.
- Expand marketing in high-growth states (RR, MS) to diversify away from SP dependency.
- Prioritize fixing delivery-time outliers — likely the highest-leverage fix for review scores and retention.
- Double down on home & lifestyle category merchandising (bed/bath/table, home decor).
- Support and retain top sellers with better tools/incentives.

## Dataset
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle) — place the CSV files in a `data/` folder before running the notebook.

## Tools Used
Python · Pandas · Matplotlib · Seaborn · Jupyter Notebook

## How to Run
```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook olist_business_analysis.ipynb
```
