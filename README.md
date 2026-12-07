# Fragrance Retail Sales Analysis

At Bisou Mémoire, I adjust my fragrance recommendations based on the season and what customers are looking for. That made me curious about how buying patterns change from month to month, so I built a Python project using simulated sales data to explore which fragrances a retailer might prioritize for restocking.

## What I analyzed

I used a simulated fragrance sales dataset covering September through November. In Google Colab, I used pandas to correct a missing price, remove duplicate rows, and group sales by fragrance and month. I compared units sold and revenue by product and created a bar chart to visualize monthly revenue.

## Key findings

- Vanilla Cloud was the top seller by units in September, with 17 units sold.
- Citrus Grove led in October and November, with 22 and 18 units sold, respectively.
- Based on those sales patterns, I would prioritize checking stock levels for Citrus Grove and Vanilla Cloud before placing the next restock order.

## Tools and files

- **Tools:** Python, pandas, and Google Colab
- **Notebook (`.ipynb`):** Contains the data cleaning, analysis, and chart.
- **`fragrance_sales.csv`:** Contains the simulated sales data used in the analysis.
