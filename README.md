# Superstore Sales Analysis

End-to-end data analysis project: **Python (Pandas, Matplotlib) → Oracle SQL → Power BI**

![Dashboard](dashboard.png)

## Problem statement

Sales of a retail store grew from **484K (2014) to 733K (2017)**, but the overall profit margin stayed at only **12.47%**.
The goal of this project was to find **where profit is being lost** and recommend what to change.

## Dataset

- Public Kaggle dataset: [Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- 9,994 order lines, 21 columns (order and ship dates, region, category, sub-category, product, sales, quantity, discount, profit)

## Tools used

| Step | Tool |
|------|------|
| Data cleaning and charts | Python (Pandas, Matplotlib), Jupyter Notebook |
| Analysis | Oracle SQL |
| Dashboard | Power BI Desktop |

## Approach

1. **Cleaned the data in Python:** loaded the CSV (`latin-1` encoding), converted `Order Date` and `Ship Date` to date type, removed duplicates, renamed columns, created `Order_Year` and `Order_Month`. No null values were found.
2. **Loaded the cleaned data into Oracle SQL** (`superstore_orders` table, 9,994 rows) and wrote queries for sales and profit by region, category, sub-category, product, discount band and year.
3. **Built charts in Python** for profit by sub-category and profit by discount band.
4. **Built a Power BI dashboard** with 4 KPI cards (Sales, Profit, Orders, Profit Margin %) and 4 visuals (region, category, yearly trend, discount band).

## Key metrics

| Total Sales | Total Profit | Total Orders | Profit Margin |
|-------------|--------------|--------------|---------------|
| 2,297,201 | 286,397 | 5,009 | 12.47% |

## Key findings

**1. High discounts are where profit is lost**

| Discount band | Order lines | Profit |
|---------------|-------------|--------|
| 0% | 4,798 | 320,988 |
| 1-20% | 3,803 | 100,785 |
| 21-40% | 460 | -35,817 |
| Above 40% | 933 | -99,559 |

Orders with more than 20% discount together lost about **135K**, which is nearly **47% of total profit**.

![Profit by discount band](chart_discount_profit.png)

**2. Furniture has a very low margin**

| Category | Sales | Profit | Margin |
|----------|-------|--------|--------|
| Technology | 836,154 | 145,455 | 17.4% |
| Office Supplies | 719,047 | 122,491 | 17.0% |
| Furniture | 741,999 | 18,451 | 2.5% |

Inside Furniture, **Tables (-17,725)** and **Bookcases (-3,473)** are loss-making. Tables have an average discount of 26.1% and Bookcases 21.1%. Supplies (-1,189) is also loss-making, but with a low average discount (7.7%), so its problem is not only discounting.

![Profit by sub-category](chart_subcategory_profit.png)

**3. Central region has the lowest margin**

| Region | Profit | Margin |
|--------|--------|--------|
| West | 108,418 | 14.9% |
| East | 91,523 | 13.5% |
| South | 46,749 | 11.9% |
| Central | 39,706 | 7.9% |

**4. Machines are discounted heavily but earn little**

Machines have an average discount of 30.6% and a margin of only about 1.8%.

**Note:** Discount is not the only cause. Binders have an average discount of 37.2% but still earn 30,222 profit, so product type matters as well.

## Recommendations

- Limit or cap discounts above 20%.
- Review pricing and discount policy for Tables, Bookcases and Machines.
- Investigate why the Central region earns a lower margin.

## Sample SQL

```sql
-- Profit by discount band
SELECT CASE WHEN discount = 0 THEN '0%'
            WHEN discount <= 0.2 THEN '1-20%'
            WHEN discount <= 0.4 THEN '21-40%'
            ELSE 'Above 40%' END AS discount_band,
       COUNT(*) AS order_lines,
       ROUND(SUM(sales), 2) AS total_sales,
       ROUND(SUM(profit), 2) AS total_profit
FROM superstore_orders
GROUP BY CASE WHEN discount = 0 THEN '0%'
              WHEN discount <= 0.2 THEN '1-20%'
              WHEN discount <= 0.4 THEN '21-40%'
              ELSE 'Above 40%' END
ORDER BY MIN(discount);

-- Profit and average discount by sub-category
SELECT sub_category,
       ROUND(SUM(sales), 2) AS total_sales,
       ROUND(SUM(profit), 2) AS total_profit,
       ROUND(AVG(discount) * 100, 1) AS avg_discount_pct
FROM superstore_orders
GROUP BY sub_category
ORDER BY total_profit;
```

## Files in this repository

| File | Description |
|------|-------------|
| `Project.ipynb` | Python notebook: data cleaning and charts |
| `projecttt.csv` | Original dataset |
| `superstore_clean.csv` | Cleaned dataset |
| `Superstore_Dashboard.pbix` | Power BI dashboard |
| `dashboard.png` | Dashboard screenshot |
| `chart_discount_profit.png`, `chart_subcategory_profit.png` | Python charts |

## Author

**Raj Titarmare** | Data Analyst | [LinkedIn](https://www.linkedin.com/in/raj-titarmare) | [GitHub](https://github.com/Raj50911)
