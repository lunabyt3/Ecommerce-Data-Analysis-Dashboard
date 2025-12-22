# E-Commerce Sales Data Dashboard

This project demonstrates SQL-based analysis and Power BI visualization of e-commerce sales data.  
It is designed as a practical showcase of data analysis and dashboard creation skills.

## Dataset
- File: `dataset/sales_data.csv`
- Columns: OrderID, OrderDate, CustomerName, Product, Category, Quantity, Sales
- Source: Kaggle / generated sample data

## SQL Queries
- **Total Sales by Product:** `sql_queries/total_sales_product.sql`
- **Total Sales by Category:** `sql_queries/total_sales_category.sql`
- **Monthly Sales Trend:** `sql_queries/monthly_sales_trend.sql`

## Power BI Dashboard
- File: `dashboard/Ecommerce_Sales_Dashboard.pbix`
- Visualizations:
  - Bar Chart: Total Sales by Product
  - Pie Chart: Sales by Category
  - Line Chart: Monthly Sales Trend

## Screenshots
- ![Bar Chart](screenshots/bar_chart_product.png)
- ![Pie Chart](screenshots/pie_chart_category.png)
- ![Line Chart](screenshots/line_chart_monthly.png)

## Insights
- Full-size smartphones dominate sales, suggesting strong customer preference for this category.
- As the full-size smartphones dominate sales, where the Technology category contributes the largest share of total sales.
- Based on the monthly sales trend, total sales show an overall upward pattern throughout the year, with noticeable fluctuations:
   - 📉 Lowest points: February and July
   - 📈 Strong growth: From May to June, and again from August to September
   - 🔝 Highest sales: November and December
   - 📊 Overall trend: Positive upward trend despite short-term dips

## How to Run
1. Load `sales_data.csv` into MySQL or Power BI.  
2. Run SQL queries in `sql_queries/` to analyze data.  
3. Open Power BI file `Ecommerce_Sales_Dashboard.pbix` for visual insights.  
