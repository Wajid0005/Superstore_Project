# 📊 Sales Data Analysis - Sample Superstore

## 🧠 Project Overview
This project analyzes the Sample Superstore dataset to understand sales and profit trends across different regions, categories, and time periods. Using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn, the project performs data cleaning, exploratory data analysis, and data visualization to uncover key business insights and answer questions related to sales performance, profitability, and customer segments. The goal is to provide a clear picture of the superstore's performance to support strategic decision-making and identify areas for improvement or focus.

## 📂 Dataset Information
The dataset used in this project is the "Sample - Superstore.csv" file. It contains detailed sales information for a fictional superstore, including data points such as Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Customer Name, Segment, Country, City, State, Postal Code, Region, Product ID, Category, Sub-Category, Product Name, Sales, Quantity, Discount, and Profit.

## 🧰 Technologies & Libraries Used
- Python
- Pandas: For data manipulation and analysis.
- NumPy: For numerical operations.
- Matplotlib: For creating static, interactive, and animated visualizations.
- Seaborn: For creating informative statistical graphics.

## ⚙️ Workflow Summary
- **Data Loading and Inspection:** Loaded the dataset and inspected the first few rows, checked for duplicate entries and missing values.
- **Data Cleaning and Preparation:** Converted 'Order Date' and 'Ship Date' columns to datetime objects, extracted 'Year' and 'Month', and standardized the format of 'Region', 'Category', and 'Sub-Category' columns.
- **Key Performance Indicators (KPIs):** Calculated overall total sales, total profit, total quantity sold, and profit margin to get a high-level overview of the business performance.
- **Regional and Category Analysis:** Analyzed sales and profit performance aggregated by region and product category.
- **Sub-Category Analysis:** Identified the top and bottom performing sub-categories based on profit.
- **Temporal Analysis:** Analyzed monthly sales trends over the years to identify seasonality or growth patterns.
- **Segment Analysis:** Examined sales performance across different customer segments.
- **Data Visualization:** Created various plots including bar charts, pie charts, line plots, and heatmaps to visualize the findings and make them easily understandable.
