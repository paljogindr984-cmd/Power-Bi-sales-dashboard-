# Power BI Sales Performance Dashboard

Portfolio project using fictional 2025 retail sales data.

## Files
- `data/sales.csv` — 200 sample orders
- `data/customers.csv` — customer and region lookup
- `data/products.csv` — product/category lookup
- `powerbi/measures.dax` — DAX measures and Calendar table
- `DASHBOARD_GUIDE.md` — dashboard page design

## Build
1. In Power BI Desktop choose Get Data → Text/CSV and import all three CSV files.
2. Rename tables to `Sales`, `Customers`, and `Products`.
3. Create one-to-many relationships from Customers and Products to Sales using the IDs.
4. Create the Calendar table using the DAX in `powerbi/measures.dax`.
5. Relate `Calendar[Date]` to `Sales[OrderDate]`, then add the measures.
6. Build visuals using `DASHBOARD_GUIDE.md`.

All records are fictional. Revenue measures exclude cancelled orders.
The supplied files are the project source; create and save the actual `.pbix` report in Power BI Desktop.
