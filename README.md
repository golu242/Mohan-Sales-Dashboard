# E-commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard that tracks sales, profit and customer buying patterns for an e-commerce store.

![Dashboard preview](https://github.com/golu242/Mohan-Sales-Dashboard/blob/f413376db5a0ba8fdf97ce8845b988f2182594ac/MOHAN_SALES_DASHBOARD_page-0001.jpg)

## Business questions

- How much are we selling, and how much of it is profit?
- Which states, customers and sub-categories contribute the most?
- Which months make a loss?
- Which categories and payment modes do customers prefer?

## Key metrics

| Metric | Value |
|---|---|
| Total Sales | 438K |
| Total Profit | 37K |
| Profit Margin | about 8.4% |
| Total Orders | 500 |
| Total Quantity | about 6K units |
| Average Order Value | 876 |

## Key insights

- **Sales depend on two states.** Maharashtra and Madhya Pradesh bring in about 43% of total sales.
- **Four months made a loss:** May, July, September and December. May had the largest loss.
- **Profit is seasonal.** November, January, February and March were the strongest months.
- **Printers earn the most profit** of all sub-categories, followed by Bookcases.
- **Clothing leads on volume,** with 63% of units sold.
- **COD is the most used payment mode,** with 44% of units sold, followed by UPI at 21%.

## Recommendations

- Review pricing, discounts and costs in the four loss-making months, starting with May.
- Grow sales in other states to depend less on Maharashtra and Madhya Pradesh.
- Encourage prepaid orders through UPI or card offers, since COD usually adds handling and return costs.

## Dashboard features

- KPI cards for sales, profit, quantity and average order value
- Filters for quarter and state
- Monthly profit chart with loss-making months highlighted
- Top 5 states and customers by sales, and top 5 sub-categories by profit
- Quantity split by category and payment mode

## DAX measures

```dax
Total Sales = SUM(Orders[Amount])

Total Profit = SUM(Orders[Profit])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Average Order Value = DIVIDE([Total Sales], [Total Orders])

Profit Margin % = DIVIDE([Total Profit], [Total Sales])
```

Average Order Value is a measure, not a calculated column, so it recalculates correctly for each quarter and state. It counts distinct order IDs because one order can contain several products.

## Tools used

- Power BI Desktop
- DAX

## How to use

1. Download the `.pbix` file from this repository.
2. Open it in Power BI Desktop.
3. Use the quarter and state filters to explore the data.

## Author

**Golu Gaurav**, Product / Data Analyst

- LinkedIn: [golu-gaurav-a33862211](https://www.linkedin.com/in/golu-gaurav-a33862211)
- GitHub: [golu242](https://github.com/golu242)
