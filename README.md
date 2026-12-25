# Interactive sales performance dashboard

I use Excel to analyze sales performance across months, products and regions. This updated dashboard uses the 489 transaction records from my original Sales Data workbook, covering January–June 2024.

![Data-derived interactive dashboard design](interactive_preview.png)

**[Explore the interactive dashboard](dashboard.html)** — download the HTML file and open it in a browser. Use the filter and Reset button to explore the calculated views offline.

[View the redesigned Excel workbook preview](dashboard_preview.png). The native workbook and the additional browser dashboard use the same source data but offer different filters.

## Project results

| KPI | Value |
|---|---:|
| Transactions | 489 |
| Total sales (source currency) | 2,591,268.62 |
| Units sold | 5,224 |
| Average sale per transaction | 5,299.12 |

May has the highest monthly sales in this sample, West leads regional sales, and Mouse is the leading product by total sales.

## Download and explore

- **[Interactive Excel dashboard](Sales_Performance_Dashboard.xlsx)** — select Month and Product on the Dashboard tab. Formulas update KPI cards, source summaries and three editable Excel charts.
- [CSV dataset](sales_data.csv) — the 489 original sales transactions.
- [Original Excel dashboard with slicers](.Sales_Dashboard.xlsx) and [original data workbook](.Sales_Data.xlsx) — preserved unchanged.

The updated workbook has three sheets: Dashboard, Analysis, and Data. I use SUMIFS and COUNTIFS to calculate filtered results, and Excel data validation for the two interactive controls. The original workbook has native slicers; I preserved it and added a refreshed dropdown-driven dashboard that avoids the original region pie's grand-total duplication.

Open the .xlsx in Microsoft Excel to use the dropdowns, view chart bindings and examine the formula-based analysis. The new dashboard was rendered and tested with All and January/Laptop selections; native Excel desktop behavior has not been independently tested here.

## Data fields

Date, Month, Region, Salesperson, Product, Units Sold, Unit Price and Total Sales. Total Sales is taken from the original dataset as supplied. Source currency is not specified in that workbook.

## Connect with me

[LinkedIn](https://www.linkedin.com/in/adithyapt/) · [GitHub](https://github.com/aadithyapt)
