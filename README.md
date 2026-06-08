# Task 6: Sales Trend Analysis Using Aggregations

## Objective
Analyze monthly revenue and order volume using SQL aggregation functions to identify sales trends over time.

## Tools Used
- SQLite
- DB Browser for SQLite

## Dataset
The dataset contains an `ORDERS` table with the following columns:
- ORDER_ID
- ORDER_DATE
- AMOUNT
- PRODUCT_ID

## Steps Performed
1. Created the ORDERS table.
2. Inserted sample sales records into the table.
3. Verified the data using SELECT statements.
4. Extracted year and month from ORDER_DATE using SQLite's `strftime()` function.
5. Calculated total monthly revenue using `SUM(AMOUNT)`.
6. Calculated monthly order volume using `COUNT(DISTINCT ORDER_ID)`.
7. Grouped data by year and month using `GROUP BY`.
8. Sorted results using `ORDER BY` for chronological analysis.

## SQL Query Used

```sql
SELECT
    strftime('%Y', ORDER_DATE) AS year,
    strftime('%m', ORDER_DATE) AS month,
    SUM(AMOUNT) AS total_revenue,
    COUNT(DISTINCT ORDER_ID) AS order_volume
FROM ORDERS
GROUP BY year, month
ORDER BY year, month;
```

## Results

| Year | Month | Total Revenue | Order Volume |
|------|--------|---------------|--------------|
| 2024 | 01 | 550 | 2 |
| 2024 | 02 | 650 | 2 |
| 2024 | 03 | 850 | 2 |
| 2024 | 04 | 1100 | 2 |
| 2024 | 05 | 1150 | 2 |

## Key Insights
- Monthly revenue was successfully calculated using SQL aggregation functions.
- Order volume remained consistent across all months.
- Revenue showed an increasing trend over the analyzed period.
- May 2024 generated the highest revenue (1150).

## Outcome
Learned how to:
- Use aggregate functions such as `SUM()` and `COUNT()`.
- Group data using `GROUP BY`.
- Extract date components using `strftime()`.
- Analyze monthly sales trends and business performance using SQL.

## Deliverables
- `sales_trend_analysis.sql`
- Results table/screenshot
