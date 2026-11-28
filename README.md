# Amazon vs Flipkart Sales 2026 | Power BI Portfolio Project

An end-to-end Data Analytics project comparing Amazon and Flipkart sales performance in India using Python, SQL, SQLite and Microsoft Power BI.

## Project Overview

This project analyzes synthetic e-commerce order-level data to explore platform performance, category trends, geographical distribution, sale-event performance and estimated seller economics.

The objective is to demonstrate practical data analytics skills, including data cleaning, validation, exploratory analysis, SQL database management, DAX calculations and interactive dashboard development.

## Project Files

- `Amazon_Flipkart_Sales_2026.xlsx`: Raw order data, data dictionary and public benchmark notes.
- `amazon_flipkart_sales_raw.csv`: 18,000 synthetic order rows.
- `amazon_flipkart_sales_clean.csv`: Analysis-ready rows with simulated returns excluded.
- `01_clean.ipynb`: Data validation and cleaning workflow.
- `02_load_to_db.ipynb`: SQLite database loading workflow.
- `amazon_flipkart_sales_2026.db`: SQLite database containing raw and clean tables.
- `Screenshots/`: Power BI dashboard screenshots.
- `Dashboard/`: Power BI report file.

## IMPORTANT: Data Honesty & Disclaimer

There is no public, audited order-level file that reveals exact Amazon India vs Flipkart 2026 turnover, SKU sales and seller profits in a directly comparable way.

Therefore, all order-level records in this project are **synthetic simulated data**, not actual transactions.

- GMV represents modeled Gross Merchandise Value, NOT either company's corporate revenue.
- COGS, platform fees, shipping and seller-net values are illustrative assumptions.
- Estimated profitability does not represent actual platform commissions or audited seller profit.
- Publicly reported facts are documented separately in the workbook.

This project is intended for educational, analytical and portfolio demonstration purposes.

## Public Context & Sources

- Datum Intelligence estimated India's festive online sales at ₹1,40,800 crore over 34 sale days through 9 Nov 2026: https://datumintell.com/report-festive-barometer-2026
- Amazon reported Great Indian Festival 2026 shopping volume growth of 50% YoY and 393 crore customer visits during the event: https://www.aboutamazon.in/news/retail/amazon-great-indian-festival-2026-record-customer-savings
- Flipkart reported Big Billion Days orders, units and buyers each grew approximately 20–22% YoY: https://stories.flipkart.com/announcement/flipkarts-big-billion-days-brings-in-more-users-across-categories
- Flipkart announced Big Billion Days opened on 9 October 2026, with early access on 8 October: https://stories.flipkart.com/announcement/flipkarts-big-billion-days-returns-for-its-13th-edition

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| Power Query | Data transformation |
| DAX | Measures and KPI calculations |
| Python | Data validation and cleaning |
| Pandas | Data manipulation |
| Jupyter Notebook | Data analysis workflow |
| SQL | Data querying |
| SQLite | Database management |
| Microsoft Excel | Dataset inspection and documentation |
| GitHub | Project version control and portfolio hosting |

## Data Processing Workflow

1. Imported and inspected the synthetic raw dataset.
2. Performed data validation and cleaning using Python and Pandas.
3. Identified and excluded simulated returned orders from the clean sales dataset.
4. Maintained separate raw and clean datasets.
5. Loaded the datasets into SQLite.
6. Imported the cleaned CSV into Power BI.
7. Created DAX measures for business KPIs.
8. Developed interactive dashboards for business performance analysis.

## Power BI Dashboard

The report contains five analytical dashboard pages.

### Page 1 — Executive Overview

Provides a high-level summary of overall business performance.

**KPIs:**
- Total GMV (INR)
- Total Orders
- Total Units
- Estimated Gross Profit (INR)

**Visualizations:**
- GMV contribution by platform
- Category-wise GMV
- Monthly GMV and order trends
- Platform filters

### Page 2 — Platform Performance

Compares Amazon and Flipkart across key sales and financial indicators.

**Visualizations:**
- Estimated Gross Profit and GMV by platform
- Monthly GMV trend
- Platform-wise performance comparison

### Page 3 — Category & Geography

Explores product category performance and geographical sales distribution.

**Visualizations:**
- Category-wise GMV treemap
- Orders by city tier
- City-wise GMV and order table
- Category filters

### Page 4 — Seller Economics (Estimates)

Analyzes illustrative seller economics across platforms.

**Metrics:**
- Estimated Gross Profit
- Estimated Seller Net
- Estimated COGS
- Estimated Platform Fees
- Estimated Shipping Costs

All financial figures on this page are estimates based on synthetic data and assumptions.

### Page 5 — Sale Event Performance

Explores modeled sales performance during major promotional events.

**Visualizations:**
- GMV by sale event
- Platform-wise sale-event comparison
- Regular period vs promotional period performance

## Key Business Questions

This project explores the following questions:

1. Which platform contributes more to total GMV?
2. Which product categories generate the highest sales?
3. How does monthly sales performance change over time?
4. Which cities contribute the most to GMV?
5. How do Metro, Tier 1 and Tier 2 cities perform?
6. How do major sale events compare with regular periods?
7. What are the estimated seller economics across platforms?
8. What is the impact of assumed COGS, platform fees and shipping costs?

## DAX Measures

The following DAX measures are used as a starting point for the analysis.

**Total GMV**
```dax
Total GMV =
SUM('sales_clean'[GMV_INR])
```

**Total Orders**
```dax
Total Orders =
DISTINCTCOUNT('sales_clean'[Order_ID])
```

**Units Sold**
```dax
Units Sold =
SUM('sales_clean'[Units])
```

**Average Order Value**
```dax
Average Order Value =
DIVIDE([Total GMV], [Total Orders])
```

**Estimated Seller Net**
```dax
Estimated Seller Net =
SUM('sales_clean'[Estimated_Seller_Net_INR])
```

**Estimated Seller Net Margin %**
```dax
Estimated Seller Net Margin % =
DIVIDE([Estimated Seller Net], [Total GMV])
```

**Average Discount %**
```dax
Average Discount % =
AVERAGE('sales_clean'[Discount_Percent])
```

**Returned Orders**
```dax
Returned Orders =
CALCULATE(
    DISTINCTCOUNT('sales_raw'[Order_ID]),
    'sales_raw'[Is_Returned] = 1
)
```

**Return Rate %**
```dax
Return Rate % =
DIVIDE(
    [Returned Orders],
    DISTINCTCOUNT('sales_raw'[Order_ID])
)
```

## Data Model & Methodology

- Raw dataset contains 18,000 synthetic order-level records.
- Clean dataset excludes simulated returned orders.
- Python notebooks handle validation and cleaning workflows.
- SQLite stores raw and cleaned datasets.
- Power BI uses the cleaned dataset for primary sales analysis.
- Raw data is retained separately for return-rate analysis.
- DAX measures calculate business KPIs and analytical metrics.

## Key Project Highlights

- Interactive multi-page Power BI dashboard.
- Amazon vs Flipkart platform comparison.
- Category-wise GMV and sales analysis.
- Geographical and city-tier performance analysis.
- Monthly sales trend analysis.
- Sale-event performance tracking.
- Estimated seller profitability analysis.
- Dynamic filtering and interactive visualizations.
- Synthetic data methodology with transparent assumptions.

## Skills Demonstrated

- Data Cleaning and Validation
- Exploratory Data Analysis (EDA)
- Python and Pandas
- SQL and SQLite
- Power Query
- DAX Measures
- Data Modeling
- KPI Development
- Business Intelligence
- Data Visualization
- Business Performance Analysis

## Dashboard Screenshots

Screenshots of all five Power BI report pages will be available in the `Screenshots/` directory.

### 01 — Executive Overview
![Executive Overview](Screenshots/Executive_Overview.png)

### 02 — Platform Performance
![Platform Performance](Screenshots/Platform_Performance.png)

### 03 — Category & Geography
![Category & Geography](Screenshots/Category_Geography.png)

### 04 — Seller Economics
![Seller Economics](Screenshots/Seller_Economics.png)

### 05 — Sale Event Performance
![Sale Event Performance](Screenshots/Sale_Event_Performance.png)

## How to Use This Project

1. Download or clone this repository.
2. Open the Excel or CSV files to inspect the dataset.
3. Run the Python notebooks in sequence.
4. Explore the SQLite database.
5. Open the Power BI `.pbix` file using Microsoft Power BI Desktop.
6. Interact with dashboard pages, filters and visualizations.

## Future Improvements

- Advanced DAX calculations and KPI development.
- Customer retention and repeat-purchase analysis.
- Product-level profitability analysis.
- Improved drill-through and tooltip functionality.
- Automated data refresh workflows.
- Expanded geographical and category-level insights.
- Additional interactive business intelligence features.

## Author

**Data Analytics Portfolio Project**

Built using Python, SQL, SQLite and Microsoft Power BI.

---

*This project is independently developed for educational and portfolio purposes. All order-level sales records and seller economics are synthetic or estimated, not actual marketplace transactions.*
