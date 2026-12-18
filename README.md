# Cafe Sales: Data Cleaning & Exploratory Analysis

Cleaning a deliberately messy dataset of 10,000 cafe transactions and analysing revenue by product, month, weekday, payment method and location.

**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn) · SQL (SQLite) · Tableau / Power BI

## Business questions
1. Which products bring in the most revenue and sell the most units?
2. How does revenue change across the months of the year?
3. Which days of the week are the busiest?
4. How do customers pay, and do they eat in or take away?

## Data
[Cafe Sales – Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) on Kaggle: 10,000 rows, 8 columns, transactions from 2023. Missing values appear as blanks and as the text `ERROR` / `UNKNOWN`.

## Approach
1. **Audit** – counted blanks, `ERROR` and `UNKNOWN` values in every column.
2. **Clean** – treated all invalid values as missing and fixed data types (numbers, dates).
3. **Recover** – filled missing prices, quantities, totals and items using each item's menu price and the rule `Total = Quantity × Price`, instead of deleting rows.
4. **Validate** – checked that every row satisfies `Total = Quantity × Price` and has no missing revenue.
5. **Analyse** – answered the questions with Pandas and again with SQL queries.
6. **Export** – saved a clean CSV for Tableau / Power BI dashboards.

## Key findings
<!-- Copy the printed results from section 8 of the notebook here -->
- **Data quality:** [X]% of rows kept after cleaning.
- **Products:** [Item] brings in the most revenue ([X]% of total); [Item] sells the most units.
- **Seasonality:** revenue peaks in [Month] and is lowest in [Month].
- **Busiest day:** [Day].
- **Payments:** [Method] is the most common known payment method.

![Monthly revenue](images/monthly_revenue.png)
![Revenue and units by item](images/revenue_units_by_item.png)

## Repository structure
```
cafe-sales-analysis/
├── cafe_sales_analysis.ipynb   # full analysis
├── data/
│   ├── dirty_cafe_sales.csv    # raw data (from Kaggle)
│   └── cafe_sales_clean.csv    # output of the notebook
├── images/                     # charts saved by the notebook
├── requirements.txt
└── README.md
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook cafe_sales_analysis.ipynb
```

## Author
Efe Duran · [LinkedIn](https://www.linkedin.com/in/efe-duran-028148247)
