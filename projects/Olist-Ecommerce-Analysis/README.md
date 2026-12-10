# Olist E-commerce Analysis (Excel)

An e-commerce data analysis project using Microsoft Excel. The workbook contains source-data worksheets, analysis worksheets, PivotTable-based summaries, and an Excel KPI dashboard. This project does not include a Power BI dashboard.

## Project overview

This project explores the Olist Brazilian e-commerce dataset to review order activity, customers, products, sellers, payments, reviews, sales patterns, and delivery performance.

## Tools

- Microsoft Excel
- PivotTables and PivotCharts
- Excel dashboard reporting

## Workbook structure

The workbook includes worksheets for:
- Orders, customers, order items, products, sellers, payments, reviews, and geolocation
- Sales and customer analysis
- Seller performance and top sellers
- Payment installment distribution and payment analysis
- Product and category analysis
- Sales by state and monthly sales
- Review scores and delivery-time analysis
- KPI Dashboard

## Key KPI results

The following values were recorded during the project review:

| KPI | Result |
|---|---:|
| Unique orders | 99,441 |
| Unique customers | 96,096 |
| Unique products | 32,951 |
| Average product sales per order | 137.75 |
| Average review score | 4.09 |
| Average delivery days | 12.09 |

**Validation note:** Delivery-duration validation was marked as `not_checked`. The average delivery-days figure is presented as a workbook-reported KPI, not as an independently validated metric.

## Key business insights

1. **Credit cards lead payment value:** R$12,542,084.19 out of R$16,008,872.12 total payment value (78.3%) in the payment PivotTable.
2. **Five-star reviews are the largest review group:** 57,328 out of 99,224 reviews (57.8%).
3. **São Paulo leads the state sales summary:** R$5,202,955.05 in item price, or 43.5% of the state-summary total.
4. **Health & beauty is the top category** in the category sales PivotTable, with R$1,258,681.34 in item price.
5. **Average delivery time:** 12.09 days as reported by the workbook; this metric has not been independently validated.

These are descriptive findings from the workbook and do not establish causation. State and category figures come from separate PivotTable summaries and their totals should not be compared directly. See [detailed KPI and insight notes](docs/insights-summary.md).

## Dashboard

The project dashboard was created in Microsoft Excel, not Power BI.

The original Excel Binary Workbook (`.xlsb`) is approximately 120.34 MB. It is not included in this GitHub project because it exceeds GitHub's regular 100 MB per-file limit.

The original workbook is kept separately to preserve its PivotTables, caches, and dashboard interactivity.

### Dashboard Preview

![Olist Excel dashboard screenshot](images/Screenshot%202026-12-09%20112831.png)

[View the dashboard screenshot](images/Screenshot%202026-12-09%20112831.png).

## Repository contents

- `README.md` — project overview, KPI summary, business insights, and dashboard preview
- `docs/insights-summary.md` — recorded KPI and analysis notes
- `images/` — dashboard screenshot

## Analysis areas

- Sales analysis
- Customer sales analysis
- Seller performance
- Payment and installment analysis
- Product and category sales
- State-wise and monthly sales
- Review score analysis
- Delivery-time analysis

## Author

Jaykumar Patel — [GitHub profile](https://github.com/jaykumar-analyst)
