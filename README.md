# E-Commerce Sales Intelligence Dashboard

A Power BI project that turns Superstore retail transactions into a one-page view of sales, profit, discounts, customers, and product categories.

![Power BI Superstore sales dashboard showing KPI cards, profit by sub-category, sales by customer, state, month, category and segment, and profit by discount](E-COMMERCE%20SALES%20PERFORMANCE%20DASHBOARD%20SCREENSHOT.png)

## Overview

This project analyzes a Superstore dataset to evaluate:
- total revenue and profit performance
- category and sub-category contribution to sales and profit
- customer and segment sales
- the relationship between discount level and profit
- the highest-sales months

The goal is to convert raw transactional data into a clear, executive-friendly dashboard. The README also includes regional and shipping summaries calculated directly from the CSV.

---

## Dataset Summary

The data is in `superstore.csv`. **Each row is one product line within an order, not a whole order.** An order with three products takes up three rows.

| Item | Value |
|---|---:|
| Order lines (rows) | 9,994 |
| Distinct orders | 5,009 |
| Distinct customers | 793 |
| Columns | 21 |
| Order dates | 4 Jan 2011 to 31 Dec 2014 |
| Country | United States |

The columns cover order and ship dates, ship mode, customer, segment, location, product, category, sales, quantity, discount, and profit.

---

## Key Business Metrics

| Metric | Value | How it is calculated |
|---|---:|---|
| Total sales | $2,297,200.86 | Sum of `Sales` |
| Total profit | $286,397.02 | Sum of `Profit` |
| Profit margin | 12.47% | Total profit ÷ total sales |
| Total quantity sold | 37,873 | Sum of `Quantity` |
| Average discount | 15.62% | Simple average of `Discount` across order lines |
| Average sales per order | $458.61 | Total sales ÷ 5,009 distinct orders |
| Average profit per order | $57.18 | Total profit ÷ 5,009 distinct orders |
| Average sales per order line | $229.86 | Total sales ÷ 9,994 rows |
| Average profit per order line | $28.66 | Total profit ÷ 9,994 rows |

### Category Performance

| Category | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Technology | $836,154.03 | $145,454.95 | 17.40% |
| Furniture | $741,999.80 | $18,451.27 | 2.49% |
| Office Supplies | $719,047.03 | $122,490.80 | 17.04% |

### Customer Segment Performance

| Segment | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| Consumer | $1,161,401.34 | $134,119.21 | 11.55% |
| Corporate | $706,146.37 | $91,979.13 | 13.03% |
| Home Office | $429,653.15 | $60,298.68 | 14.03% |

### Regional Performance

Calculated from the CSV; the dashboard does not have a region visual.

| Region | Sales | Profit | Profit margin |
|---|---:|---:|---:|
| West | $725,457.82 | $108,418.45 | 14.94% |
| East | $678,781.24 | $91,522.78 | 13.48% |
| Central | $501,239.89 | $39,706.36 | 7.92% |
| South | $391,721.90 | $46,749.43 | 11.93% |

### Shipping Distribution

Calculated from the CSV; the dashboard does not have a shipping visual.

| Ship Mode | Orders | Order lines |
|---|---:|---:|
| Standard Class | 2,994 | 5,968 |
| Second Class | 964 | 1,945 |
| First Class | 787 | 1,538 |
| Same Day | 264 | 543 |

---

## Dashboard Highlights

The report has one page with these visuals:

| Visual | What it shows |
|---|---|
| KPI cards | Total sales, total profit, average discount, and total quantity |
| Profit by Sub-Category | The five sub-categories with the highest profit |
| Sales by Customer | The ten customers with the highest sales |
| Sales by State | A treemap of sales by state, limited to the largest sales values (see [Limitations](#limitations)) |
| Profit by Discount | Total profit at each discount level |
| Sales by Month-Year | The ten highest-sales months, sorted by sales rather than by date |
| Sales and Profit by Category | Sales and profit for the three categories |
| Sales by Segment | Share of sales by customer segment |

---

## Business Insights

1. **Technology leads on both sales and profit**, with 36% of sales and 51% of profit.
2. **Furniture sells well but earns little.** It ranks second in sales, but its margin is 2.49%. Tables (-$17,725.48) and Bookcases (-$3,472.56) lost money overall.
3. **Copiers are the most profitable sub-category**, at $55,617.82, followed by Phones and Accessories.
4. **Consumer is the largest segment by sales** at 50.56%, while Home Office has the highest margin at 14.03%.
5. **Higher discounts go with losses in this data.** Every discount level of 30% or more has a negative total profit, adding up to -$135,376.06. Levels of 20% or less are all positive. This is a pattern in the data, not proof that discounts alone caused the losses.
6. **November 2014 was the highest-sales month**, at $112,326.47.
7. **The West region has the highest sales and profit.** The Central region has the lowest margin, at 7.92%.

---

## Technical Workflow

1. Import `superstore.csv` into Power BI with Power Query.
2. Promote the headers, set the data types, and remove blank rows.
3. Add `Year`, `Month No`, `Month Name`, and `Month-Year` columns from the order date.
4. Build the visuals using Power BI's built-in sum and average aggregations, with Top N filters on several charts.
5. Summarize the results as business insights.

---

## Tools and Technologies

- Power BI Desktop for the report and visuals
- Power Query for data import and preparation
- CSV as the data source
- GitHub for repository hosting

---

## Repository Structure

```text
superstore-sales-power-bi-dashboard/
├── README.md
├── LICENSE
├── superstore.csv
├── E-COMMERCE SALES PERFORMANCE DASHBOARD.pbix
└── E-COMMERCE SALES PERFORMANCE DASHBOARD SCREENSHOT.png
```

---

## How to Use

### Open the dashboard

1. Download the repository with **Code > Download ZIP** and extract it, or clone it:

   ```bash
   git clone https://github.com/SATVIK-PANDEY-MITB/superstore-sales-power-bi-dashboard.git
   ```

2. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
3. Open `E-COMMERCE SALES PERFORMANCE DASHBOARD.pbix`. The data is stored inside the file, so you can view the report without connecting to the CSV.

### Refresh the data

The report points to the CSV's location on the author's computer, so set your own path before refreshing:

1. Go to **Home > Transform data > Data source settings**.
2. Select the CSV source and click **Change Source**.
3. Browse to your copy of `superstore.csv`, then click **OK** and **Close**.
4. Click **Apply changes** if prompted, or **Refresh**.

Dates in the CSV use the day-month-year format (`DD-MM-YYYY`). If you get date errors, go to **File > Options and settings > Options > Current File > Regional Settings**, choose a day-first locale such as English (India) or English (United Kingdom), and refresh again.

---

## Limitations

- **Sales by State does not show full state totals.** The treemap has a Top 50 filter on individual sales values, so it covers only part of the data. In the full CSV, California leads with $457,687.63, followed by New York with $310,876.27.
- **Sales by Month-Year is a ranking, not a trend line.** Its months are ordered by sales, so the downward slope does not mean sales fell over time. Yearly sales rose from $484,247.50 in 2011 to $733,947.02 in 2014, with a small dip in 2012.
- The report has no slicers.
- The data covers 2011 to 2014 and describes past sales only. It does not explain why customers bought, or predict future sales.
- The original source and license of the dataset are not recorded in this repository.

---

## Conclusion

The dashboard brings $2.30M in sales and $286K in profit into a single page. It shows where revenue comes from, which products earn the most, and where discounts and low margins deserve a closer look.

---

## License

The dashboard design and documentation are available under the [MIT License](LICENSE). The license does not cover `superstore.csv` or the copy of that data inside the `.pbix` file, because the original source and license of the dataset are not recorded.

---

## Author

**Satvik Pandey**  
GitHub: [SATVIK-PANDEY-MITB](https://github.com/SATVIK-PANDEY-MITB)
