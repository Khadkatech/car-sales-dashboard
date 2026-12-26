# Car Sales Dashboard (Power BI)

An interactive, two-page Power BI dashboard that tracks sales, average price and cars sold for a car dealership, compares each with the previous year, and shows what drives sales.

**Business problem:** a dealership wants one place to monitor sales performance over time and see which body styles, colours, makers and regions matter most, so managers can make better decisions.

I built this from a project brief, using the sample sales data that came with it: **23,906 sales from 2022 and 2023**, covering 30 car makers, 154 models, 28 dealers and 7 dealer regions. The brief listed the KPIs and charts it wanted, and I built them.

## Dashboard

### Overview page
![Overview page](car-sales-analysis/dashboard-overview.png)

### Details page
![Details page](car-sales-analysis/details-overview.png)

## What the dashboard includes

**Overview page**
- 12 KPI cards: year-to-date (YTD), month-to-date (MTD), year-over-year (YoY) growth and difference for total sales, average price and cars sold
- Weekly YTD sales trend, with the peak week marked
- Sales by body style and by colour
- Cars sold by dealer region, on a map
- Company-wise sales table
- Filters for body style, dealer, transmission and engine

**Details page**
- The same KPI cards and filters, with page navigation
- A table of individual sales: date, dealer, company, model, body style, colour, dealer region and price

## Key figures, 2023 against 2022

| Measure | 2023 (YTD) | 2022 (same period) | Change |
|---|---|---|---|
| Total sales | $371.2M | $300.3M | +23.6% |
| Average price | $27,991 | $28,214 | -0.8% |
| Cars sold | 13,261 | 10,645 | +24.6% |

I checked these headline figures against the raw data in Python, and they match the dashboard.

## What the data shows

1. **Growth came from volume, not price.** Cars sold rose 24.6% while the average price slipped 0.8%.
2. **Sales are seasonal.** September, November and December brought in about 42% of 2023 sales. January and February were the weakest months. 2022 followed the same pattern.
3. **Body styles did not grow evenly.** SUV sales rose 41.2% and Hardtop 46.0%, while Hatchback was flat (-0.8%) even though it was the second biggest style.
4. **Growth was broad across regions.** All seven dealer regions grew by 20 to 26%.
5. **Chevrolet led the makers** with 7.3% of sales and 32% growth.
6. **One colour dominates.** Pale White made up 47.0% of sales.

## Questions I would investigate next

- Why did the average price fall while volume rose: discounting, or a different mix of cars?
- Why did Hatchback sales stall?
- Is the autumn peak driven by promotions or by demand?

## Limitations

- This is sample data covering two years, so I can't tell whether the seasonal pattern is real or a coincidence.
- The data has sale prices but no costs, so it shows sales, not profit.
- A dashboard shows what happened. It doesn't explain why.

## Files in this repository

| File | What it is |
|---|---|
| `car_sales_dashboard.pbix` | The Power BI report. Open it in Power BI Desktop. |
| `car_sales_sample_no_personal_data.csv` | The sales data, with customer names, phone numbers, gender and income removed |
| `dashboard_overview.png`, `dashboard_details.png` | Screenshots of the two pages |

## Data

Sample sales data that came with the project brief. 

## Tools

Power BI Desktop (DAX measures, slicers, map and table visuals, page navigation) and Python with pandas, used to check the figures.

## Author

Bijay Khadka, MRes AI in Business | [LinkedIn](https://www.linkedin.com/in/bijaykhadka-ai) | [GitHub](https://github.com/Khadkatech)
