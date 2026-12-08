# Chocolate Sales Analysis (Excel)

A chocolate sales workbook cleaned and analysed in Excel. It covers 315 orders placed between January and November 2023, with the order data tidied, a few calculated columns added, and a set of business questions answered on a separate sheet.

## Files

- [Download the project workbook (xlsx)](https://github.com/roaaashraf77/Chocolate-Sales-Analysis/releases/download/v1.0/Chocolate_Sales_Analysis.xlsx) - the Excel file itself, attached to the [v1.0 release](https://github.com/roaaashraf77/Chocolate-Sales-Analysis/releases/tag/v1.0) rather than committed into this repository.

## The data

The `Data` sheet holds one row per order: order ID, salesperson, location, product, unit price, units sold, order date and total sales. There are 315 orders, 22 products, 10 salespeople and 6 locations. The workbook does not record where the original sales file came from.

## Questions and findings

- **What are total sales?** 203,538,699 across 47,964 units, with an average order value of 646,155.
- **Which location sells the most?** Sharm (46.8M), then Al Sharqia (43.9M), Alex (33.6M), Cairo (30.2M), Al Gharbia (27.3M) and Giza (21.7M).
- **Which products sell the most?** Caramel Stuffed Bars (15.5M), Choco Coated Almonds (15.4M) and Orange Choco (14.1M) lead the 22 products.
- **Which month is strongest?** January (28.1M), then June (22.6M) and March (22.5M). November is partial because the data stops on 11 November.
- **Who sells the most?** Sara Khaled (24.6M) and Rahma Mostafa (22.8M), out of 10 salespeople.
- **How many orders are above average?** 106 of the 315 orders, using the Sales Level flag.

## Steps taken

- Cleaned the location column (`Al gharbia` / `Al Gharbia`, `Al sharqia` / `Al Sharqia`) and trimmed salesperson names.
- Split the order date into day, month and year, and calculated total sales as unit price × units.
- Added a Sales Level flag (1 when an order is above the overall average order value) and a zero-value check column.
- Answered the questions on a `Questions` sheet and added a `Sales Performance` chart sheet.
- Turned the `Data` range into an Excel table called `Sales_Data`, so every formula uses table column names instead of cell ranges.

## Tools

Microsoft Excel: formulas, calculated columns, a formatted table and charts.

## Next

Move the same questions into a Power BI dashboard with a month-by-month trend, once a full year of data is available.
