# Order Fulfillment Dashboard

An interactive Excel dashboard created to analyze sales and order performance using transactional sales data.

![Dashboard](screenshot/dashboard.png.png)

## Objective
To analyze order volume, revenue, product performance and daily sales trends through an interactive dashboard.

## Tools Used
- Microsoft Excel
- PivotTables and PivotCharts
- KPI Cards
- Slicers
- Data Formatting

## Dataset
The `Orders` sheet contains 794 orders with these columns: Order ID, Product ID, Sale Date, Product Name, Order Type (Online / Physical Visit), Price of One Product, Agent, No of Products in one Sale and Discount. Revenue was calculated for each order after applying the discount.

## Dashboard Features
- Total Orders
- Total Revenue
- Average Revenue
- Average Discount
- Most Ordered Products
- Revenue by Product
- Daily Sales Trend
- Daily Revenue Trend
- Online vs Physical Visit analysis using a slicer

## Key Insights
- 794 orders were analyzed between 13 June and 6 September 2022
- Total revenue was about Rs 2.38 lakh, with an average of about Rs 300 per order
- Average discount given was about 46%
- Crispy Chole Pizzabun had the highest quantity ordered (1,422 units)
- Paneer Tikka Pizzabun generated the highest product-wise revenue (about Rs 54.5k)
- July was the strongest month (about Rs 1.01 lakh revenue); September has only a few days of data

## Project Structure
```
Order-Fulilment-Analysis-Project/
├── Order_Fulfillment_Dashboard.xlsx
├── screenshots/
│   └── dashboard.png
└── README.md
```

## How to Use
1. Download the Excel file and open it in Microsoft Excel (slicers work best in desktop Excel).
2. Open the `order dashboard` sheet and use the Order Type slicer to filter Online vs Physical Visit orders.
3. The raw data is in the `Orders` sheet and the PivotTables are in the `Pivot Orders` sheet.

## What I Learned
This project helped me improve my skills in Excel data analysis, PivotTables, PivotCharts, dashboard design, KPI creation and interactive filtering using slicers.

## Future Scope
The dashboard can be further enhanced with profit analysis, monthly performance tracking and Power BI implementation.
