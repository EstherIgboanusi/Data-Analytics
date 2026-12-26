# Coffee Shop Sales Analysis | Excel Dashboard

## Project overview
Excel analysis of **149,116 coffee shop transactions** from January to June 2023 across Astoria, Hell's Kitchen and Lower Manhattan. The project includes a dashboard, performance summaries, 50 business-question answers and recommendations.

## Dashboard preview
![Coffee Shop Sales Dashboard](Charts/Coffee_Shop_Sales_Dashboard.jpg)

## Data preparation and feature engineering
The original dataset contained **11 columns (A–K)**. I retained those fields and added **eight calculated analysis columns (L–S)**, creating an enhanced dataset with **19 columns (A–S)**.

| Original columns | Fields |
|---|---|
| A–K | `transaction_id`, `transaction_date`, `transaction_time`, `transaction_qty`, `store_id`, `store_location`, `product_id`, `unit_price`, `product_category`, `product_type`, `product_detail` |

| Added column | Field | Reproducible Excel formula (row 2) | Purpose |
|---|---|---|---|
| L | Revenue | `=D2*H2` | Revenue per transaction line |
| M | Month_Name | `=TEXT(B2,"MMMM")` | Monthly analysis |
| N | Weekday | `=TEXT(B2,"DDDD")` | Day-of-week analysis |
| O | Quarter | `="Q"&ROUNDUP(MONTH(B2)/3,0)` | Quarterly analysis |
| P | Transaction_Hour | `=HOUR(C2)` | Hourly analysis |
| Q | Day_Type | `=IF(OR(TEXT(B2,"DDD")="Sat",TEXT(B2,"DDD")="Sun"),"Weekend","Weekday")` | Weekday versus weekend |
| R | Time_Band | `=IF(HOUR(C2)<12,"Morning",IF(HOUR(C2)<17,"Afternoon","Evening"))` | Morning/afternoon/evening |
| S | Value_Band | `=IF(L2<=5,"Low",IF(L2<=10,"Medium","High"))` | Low/medium/high value |

The `How_To_Use` sheet documents these formulas; the `Transactions` sheet contains the resulting values.

## Interactive Excel analysis
The updated workbook contains **five native PivotTables and five PivotCharts** in addition to the seven original Excel charts.

| Pivot worksheet | Analysis | Chart type |
|---|---|---|
| `Pivot_Revenue_by_Store` | Revenue by store location | Column |
| `Pivot_Revenue_by_Category` | Revenue by product category | Bar |
| `Pivot_Monthly_Revenue.` | Monthly revenue trend | Line |
| `Pivot_Transactions_by_Hour` | Transaction count by hour | Column |
| `Pivot_Top_10_Products` | Top 10 products by revenue | Bar |

### Interactive filters
- **Product Category slicer** on the store revenue analysis.
- **Store Location slicer** on the category revenue analysis.
- **Day Type slicer** on the hourly transaction analysis.
- **Date timeline** using `transaction_date` on the monthly revenue analysis.

**Monthly PivotTable verified:** The saved worksheet shows January through June 2023 and a Grand Total of **$698,812.33** after the timeline filter was cleared and the PivotTable refreshed.

## Dashboard KPIs
- **Total revenue:** $698,812.33
- **Transactions:** 149,116
- **Items sold:** 214,470
- **Average ticket:** $4.69
- **Highest-revenue month:** June
- **Highest-revenue store:** Hell's Kitchen

## Original dashboard charts
The existing workbook also includes seven charts across `Dashboard`, `Store_Performance`, `Product_Performance` and `Date_Time`: revenue by store, monthly revenue trend, revenue by category, transactions by hour, store performance, product performance and a date/time trend. The original chart PNGs can be retained in the existing `Charts/` folder.

## Key findings and recommendations
- Sales increased from approximately $81,678 in January to $166,486 in June, following a February dip.
- Hell's Kitchen led total revenue; Lower Manhattan had the highest average ticket.
- Morning hours, particularly 8–10am, were busiest.
- Coffee and Tea were major revenue categories.

**Recommendations:** Schedule staffing for the morning rush; promote suitable drink-and-bakery combinations; tailor upselling to each location; and use monthly trends for stock and staffing decisions.

## Workbook navigation
Start with `Dashboard`, then explore `Transactions`, `Store_Performance`, `Product_Performance`, `Date_Time`, `Store_x_Product`, the five `Pivot_` worksheets, `Question_Tracker`, `Insights_Recommendations` and `How_To_Use`.

## Assignment instructions
The original brief is **Inferaq Academy's Week 4 Coffee Shop Sales Excel Dashboard Project**, containing 50 business questions. Keep the authorised instructions PDF in a separate `Project_Instructions/` folder alongside this README.

## Conclusion
The project extends the raw data from **A–K to A–S**, uses feature engineering to support analysis, and adds interactive PivotTables, PivotCharts, slicers and a timeline to make sales performance easier to explore.
