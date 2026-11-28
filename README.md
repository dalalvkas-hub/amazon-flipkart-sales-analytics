# Amazon vs Flipkart Sales 2026 | Power BI Portfolio Project

## Files
- `Amazon_Flipkart_Sales_2026.xlsx`: raw order data, data dictionary and public benchmark notes.
- `amazon_flipkart_sales_raw.csv`: 18,000 synthetic order rows.
- `amazon_flipkart_sales_clean.csv`: analysis-ready rows with simulated returns excluded.
- `01_clean.ipynb`: data validation and cleaning.
- `02_load_to_db.ipynb`: SQLite load workflow.
- `amazon_flipkart_sales_2026.db`: SQLite database with raw and clean tables.
- `Screenshots/`: save dashboard screenshots here.

## IMPORTANT: data honesty
There is no public, audited order-level file that reveals exact Amazon India vs Flipkart 2026 turnover, SKU sales and seller profits in a directly comparable way. Therefore all order-level records in this project are **synthetic simulated data**, not actual transactions. GMV is modeled gross merchandise value, NOT either company's corporate revenue. COGS, fees, shipping and seller-net values are illustrative assumptions, not actual platform commissions or audited profit. Publicly reported facts are listed separately in the workbook.

## Public context / sources
- Datum Intelligence estimated India's festive online sales at ₹1,40,800 crore over 34 sale days through 9 Nov 2026: https://datumintell.com/report-festive-barometer-2026
- Amazon reported Great Indian Festival 2026 shopping volume +50% YoY and 393 crore customer visits during the event: https://www.aboutamazon.in/news/retail/amazon-great-indian-festival-2026-record-customer-savings
- Flipkart reported Big Billion Days orders, units and buyers each grew about 20%-22% YoY: https://stories.flipkart.com/announcement/flipkarts-big-billion-days-brings-in-more-users-across-categories
- Flipkart announced Big Billion Days opened 9 Oct 2026, early access 8 Oct: https://stories.flipkart.com/announcement/flipkarts-big-billion-days-returns-for-its-13th-edition

## Power BI dashboard blueprint
### Page 1 — Executive Showdown
KPI cards: Total GMV, Orders, Units Sold, Average Order Value, Estimated Seller Net, Return Rate.
Visuals: Amazon vs Flipkart GMV clustered column; monthly GMV line; category share bar; sale-event comparison.
Slicers: Platform, Sale Event, Category, State, Month.

### Page 2 — Category & Product Wars
Category GMV and units; Top 10 products by units; Top 10 products by GMV; category/subcategory treemap; brand ranking.

### Page 3 — Sale Event Performance
Event-wise GMV, units, average discount, AOV; platform comparison by event; daily trend across festive window.

### Page 4 — Geography & Customer
State/city GMV; city-tier split; customer segment; payment mode.

### Page 5 — Seller Economics (Illustrative)
Estimated gross profit, estimated seller net, assumed platform fee and shipping cost. Label every such measure as ESTIMATED.

## DAX starter measures
```DAX
Total GMV = SUM('sales_clean'[GMV_INR])
Total Orders = DISTINCTCOUNT('sales_clean'[Order_ID])
Units Sold = SUM('sales_clean'[Units])
Average Order Value = DIVIDE([Total GMV], [Total Orders])
Estimated Seller Net = SUM('sales_clean'[Estimated_Seller_Net_INR])
Estimated Seller Net Margin % = DIVIDE([Estimated Seller Net], [Total GMV])
Average Discount % = AVERAGE('sales_clean'[Discount_Percent])
Returned Orders = CALCULATE(DISTINCTCOUNT('sales_raw'[Order_ID]), 'sales_raw'[Is_Returned] = 1)
Return Rate % = DIVIDE([Returned Orders], DISTINCTCOUNT('sales_raw'[Order_ID]))
```

## Import into Power BI
Import `amazon_flipkart_sales_clean.csv` as the main table. Set `Order_Date` to Date. Format INR measures as Indian Rupee. Sort Month by Month_Number. For return rate, import raw CSV separately as `sales_raw`.
