# Sample Superstore Sales Analysis – Python

## Project Overview
This project focuses on analyzing the Sample Superstore dataset using Python. The analysis covers sales and profit performance across different months, product categories, sub-categories, and customer segments.

The main objective is to understand sales distribution, identify profitable and loss-making product categories, and compare business performance across customer segments.

## Dataset Information
- **Dataset Name:** Sample Superstore
- **Total Records:** 9,994
- **Total Columns:** 21
- **File Format:** CSV

The dataset contains information about orders, customers, shipping, products, sales, quantity, discount, and profit.

## Tools & Technologies
- Python
- Pandas
- Plotly
- Jupyter Notebook

## Data Preparation
- Loaded the dataset using Pandas.
- Checked the dataset using `head()`, `describe()`, and `info()`.
- Converted Order Date and Ship Date columns into datetime format.
- Extracted Order Month, Order Year, and Order Day of Week from the Order Date column.
- Checked the dataset for missing values. No missing values were found.

## Exploratory Data Analysis

The following analysis was performed:

- **Monthly Sales Analysis:** Examined how sales change across different months.
- **Sales by Category:** Compared sales across Furniture, Office Supplies, and Technology.
- **Sales by Sub-Category:** Analyzed sales performance across individual product sub-categories.
- **Monthly Profit Analysis:** Compared profit across all 12 months.
- **Profit by Category:** Examined the contribution of each product category to total profit.
- **Profit by Sub-Category:** Identified sub-categories generating positive and negative profit.
- **Sales-to-Profit Ratio:** Compared the sales-to-profit ratio across Consumer, Corporate, and Home Office segments.

## Key Insights

- Technology generated the highest sales, approximately 836K, followed by Furniture and Office Supplies.
- Technology contributed around 50.8% of total profit, while Furniture contributed only around 6.44%.
- Furniture generated approximately 742K in sales but only around 18.5K in profit.
- December recorded the highest monthly profit of approximately 43.4K.
- Tables, Supplies, and Bookcases recorded negative profits.
- Consumer had the highest sales-to-profit ratio (8.66), followed by Corporate (7.68) and Home Office (7.13).

## Visualizations

The project includes the following visualizations created using Plotly:

1. Monthly Sales Analysis ![Monthly Sales Analysis Visualization](Images/Monthly%20Sales%20Analysis.png)
2. Sales Analysis by Category ![Sales Analysis by Category Visualization](Images/Sales%20Analysis%20by%20Category.png)
3. Sales Analysis by Sub-Category ![Sales Analysis by Sub-Category Visualization](Images/Sales%20Analysis%20by%20Sub-Category.png)
4. Monthly Profit Analysis ![Monthly Profit Analysis Visualization](Images/Monthly%20Profit%20Analysis.png)
5. Profit Analysis by Category ![Profit Analysis by Category Visualization](Images/Profit%20Analysis%20by%20Category.png)
6. Profit Analysis by Sub-Category ![Profit Analysis by Sub-Category Visualization](Images/Profit%20Analysis%20by%20Sub-Category.png)

## Conclusion

This project helped me analyze sales and profit performance across different product categories, sub-categories, months, and customer segments. It also helped identify products and categories with low or negative profitability using Python and data visualization.
