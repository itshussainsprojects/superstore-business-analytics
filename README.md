# Superstore Business Analytics

A Python and Power BI case study on **where sales translate into profit, and where discounts or slow processing need a closer look**.

![Original Power BI screenshot showing sales, profit, shipping cost, and margin](images/executive-overview.png)

## Problem identification

A single sales total hides differences between product categories, regions, and fulfilment choices. The project separates revenue, profit, shipping, and processing so an analyst can see which segments to investigate first.

## How it was solved

1. The [Python notebook](superstore_analysis.ipynb) prepares the sales data and derives fields for analysis, including processing time and a profitability indicator.
2. Exploratory comparisons break sales and profit down by category and market. The notebook includes an exploratory classification model for profitability.
3. The Power BI views group findings into an executive overview and a deeper operational analysis, with filters for year, region, market, segment, and product category.

## What the saved dashboard shows

In the saved view, the dashboard reports **$2.40M sales**, **$283.64K profit**, and **11.81% margin**. The second page lets a reviewer investigate where that margin comes from, including discount levels, sales versus profit by subcategory, and processing time by shipping mode. These are historical dashboard values for the view shown, not live figures or evidence that discounting changes profit by itself.

![Original Power BI screenshot of discounts, processing time, product performance, and customer segments](images/product-operational-analysis.png)

## Files and reproduction

- [Analysis source notebook](superstore_analysis.ipynb)
- [Original dashboard captures](images/)

The notebook expects a compatible workbook named `superstore_input.xlsx`. The source dataset, coursework paper, saved notebook outputs, and Power BI model are not included.
