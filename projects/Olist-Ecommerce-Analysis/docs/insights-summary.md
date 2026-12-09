# Olist E-commerce Analysis — KPI and Analysis Notes

## Recorded KPIs

| KPI | Result |
|---|---:|
| Unique orders | 99,441 |
| Unique customers | 96,096 |
| Unique products | 32,951 |
| Average product sales per order | 137.75 |
| Average review score | 4.09 |
| Average delivery days | 12.09 |

## Verified business insights

1. **Credit cards are the largest payment method by payment value.** The payment pivot reports R$12,542,084.19 for credit cards out of R$16,008,872.12 total payment value (78.3%).
2. **Five-star reviews are the largest review group.** The review pivot reports 57,328 five-star reviews out of 99,224 reviews (57.8%).
3. **São Paulo (SP) leads the state sales summary.** Its sum of item price is R$5,202,955.05 out of R$11,949,880.06 in that pivot (43.5%).
4. **Health & beauty is the top category in the category sales pivot.** Its sum of item price is R$1,258,681.34, the highest category value shown.
5. **Average delivery time is 12.09 days** in the workbook's delivery analysis.

## Validation and interpretation notes

- Delivery-duration validation was recorded as `not_checked`. The 12.09-day result is a workbook-reported KPI and has not been independently validated here.
- Monetary amounts are reported in Brazilian reais (R$), consistent with the Brazilian Olist dataset.
- The state and category figures come from separate PivotTable summaries; their totals should not be compared directly.
- These are descriptive findings from the workbook and do not establish causation.

## Analysis areas present in the workbook

- Sales analysis
- Customer sales analysis
- Seller performance and top sellers
- Payment analysis and installment distribution
- Product and category sales
- Sales by state and monthly sales
- Review score analysis
- Delivery-time analysis
