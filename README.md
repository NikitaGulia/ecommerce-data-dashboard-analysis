# E-commerce Data & Dashboard Analysis

Excel analytics case study for order value, category mix, region and channel using a fictional online-store dataset. No real customers or transactions are included.

## Use the dashboard
- [Open the interactive dashboard preview](https://nikitagulia.github.io/project-dashboard.html?project=ecommerce-data-dashboard-analysis).
- In Excel, import `data/sample.csv` as a table and follow `docs/EXCEL_GUIDE.md` for PivotTables, sales formulas, charts and slicers.
- Local preview: run `python -m http.server 8000` from the repository root and visit `/dashboard/`. Internet is needed for the hosted dashboard engine and Chart.js.

## Dataset & KPIs
One synthetic order line per row includes date, region, channel, category, quantity, gross revenue, net revenue and status. Filters update net sales, order-line count, units and cancellation rate.

## Model & caveats
See `docs/DATA_MODEL.md` for the order-line grain and suggested date/product/channel/region dimensions. The small synthetic sample is for practicing analysis—not evidence about customer behavior or business performance.

**Author:** Nikita Gulia · **License:** portfolio/educational sample.
