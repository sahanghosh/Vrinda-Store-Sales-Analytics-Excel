# Vrinda Store Sales Analytics | Excel

An Excel-based retail analytics project exploring 2022 sales, customer demographics, regional performance, order status and online sales channels. The objective is to identify business opportunities through an interactive dashboard and actionable insights.

## Dashboard

![Sales dashboard](Images/dashboard.png)

## Dataset and methodology

- Original dataset: 31,047 records and 19 columns.
- Analysis dataset: 31,047 records, 21 columns and 28,471 distinct Order IDs.
- Added Month and Age Group fields for time-based analysis and customer segmentation.
- Fields include date, gender, age group, product category, channel, order status, amount and shipping state.
- Used Excel PivotTables, PivotCharts, calculated KPI cells and slicers for channel, category, month and age group.
- Repeated Order IDs are retained; count-based metrics describe records, not unique orders. Sales represent the sum of recorded Amount values, not verified net revenue.

## Key performance indicators

| Metric | Value |
|---|---:|
| Total recorded sales | ₹21,176,377 |
| Order records | 31,047 |
| Average record value | ₹682.07 |
| Delivered records | 28,641 |
| Record delivery rate | 92.25% |

## Business questions

![Business questions](Images/business_questions.png)

## Key findings and recommendations

![Business insights](Images/insights.png)

- Women contribute approximately 64% of recorded sales; adult women represent 52.39% of order records. Test targeted marketing.
- Amazon, Myntra and Flipkart account for approximately 80% of records. Evaluate channel profitability before increasing spend.
- Maharashtra leads sales at ₹2.99M, followed by Karnataka and Uttar Pradesh. Test regional campaigns.
- March is the strongest month; investigate the subsequent overall decline and test seasonal promotions.
- Investigate the 7.75% of records not marked delivered to improve fulfilment.

## Project files

- [Original dataset](data/Vrinda_Store_Raw_Data.xlsx) — unchanged source workbook for reproducibility.

- [Excel workbook](Vrinda_Store_Data_Analysis.xlsx) — source data, calculations, PivotTables and interactive dashboard.
- [Annual report (PDF)](Vrinda_Store_Annual_Report_2022.pdf) — static dashboard and insights; missing exported KPI values restored from workbook.
- `images/` — dashboard, insights and business questions previews.

## How to use

Download the workbook and open in desktop Microsoft Excel. Use the dashboard slicers to explore the charts. The PDF and images represent the annual view. The workbook is preserved as supplied; KPI slicer synchronization has not been live-tested and the insights are static.

## Acknowledgements

This is a learning portfolio project based on the Vrinda Store dataset and a tutorial. Original dataset and tutorial attribution links should be added when confirmed; verify redistribution permission before publishing. The raw and analysis workbooks contain customer IDs and shipping location fields; confirm that these are safe to publish or anonymize them before making the repository public.
