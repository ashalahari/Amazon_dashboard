# Amazon India Sales Dashboard

**Student:** Chandaka Asha Lahari  
**Tool Used:** Microsoft Excel  
**Project Type:** Data Analysis and Dashboard Development

## 1. Project Overview

The Amazon India Sales Dashboard is an Excel-based data analysis project designed to understand and monitor e-commerce sales performance.

The dashboard provides a clear overview of business performance, including total sales, profit, order status, revenue loss, monthly sales trends, product performance, payment methods, fulfilment and state-wise sales.

The main objective is to transform raw sales data into meaningful insights that help businesses make better decisions.

## 2. Dataset

The project uses an Amazon India sales dataset containing information about customer orders and sales transactions.

The dataset includes the following columns:

- Order ID
- Order Date
- Category
- Product
- Quantity
- Unit Price
- Discount Percentage
- Total Sales
- Profit
- Payment Method
- Fulfilment
- Order Status
- Shipping State

The original dataset is maintained separately from the cleaned data to preserve the source information.

## 3. Tools and Technologies

- Microsoft Excel
- Excel Formulas
- Pivot Tables
- Charts and Graphs
- Conditional Formatting
- Git and GitHub

## 4. Data Preparation

The dataset was prepared for analysis using Excel.

The data preparation process included:

- Reviewing the dataset structure.
- Checking for missing and duplicate values.
- Organising sales and order information.
- Creating monthly analysis using date information.
- Preparing Pivot Tables for summarising sales and profit.
- Keeping the original dataset separate from the cleaned dataset.

## 5. Key Performance Indicators (KPIs)

The dashboard includes the following performance indicators:

| KPI | Description |
|---|---|
| Total Sales | Sum of total sales amount |
| Total Profit | Sum of profit amount |
| Total Orders | Count of order records |
| Units Sold | Total quantity of products sold |
| Average Order Value | Total Sales / Total Orders |
| Profit Margin | (Total Profit / Total Sales) × 100 |

## 6. Dashboard Features

### A. Overall Performance

Displays the major business performance indicators:

- Total Sales
- Total Profit
- Total Orders
- Units Sold
- Average Order Value
- Profit Margin

### B. Order Status and Revenue Loss

Provides an overview of order fulfilment and unsuccessful orders.

It includes:

- Delivered Orders
- Shipped Orders
- Returned Orders
- Cancelled Orders
- Return Rate
- Cancellation Rate
- Returned Order Value
- Cancelled Order Value

**Revenue Loss Treatment:**

Cancelled and returned orders carry ₹0 profit in the source data. Their order values are displayed as value not realised, not as actual refund amounts.

### C. Monthly Sales and Profit Trend

Analyses sales and profit performance over different months.

- Monthly sales comparison.
- Monthly profit comparison.
- Pivot Table-based monthly analysis.
- Line chart to visualise sales and profit trends.

### D. Category and Product Analysis

Helps identify product categories and individual products based on their sales performance.

- Category-wise Sales
- Top 10 Products by Sales
- Category-wise Profit

### E. Payment and Fulfilment Analysis

Provides insights into payment preferences and order fulfilment.

- Payment Method Distribution
- Fulfilment Status Analysis

### F. State-wise Sales Analysis

Displays sales performance across different Indian states to understand geographical sales distribution.

## 7. Data Analysis Methods

The following Excel features and methods were used:

- SUM and SUMIF for calculating sales and profit.
- COUNTIF and COUNTA for order counts.
- SUMIFS for monthly sales and profit calculations.
- Pivot Tables for summarising and analysing data.
- Charts for presenting business performance visually.
- Conditional Formatting for highlighting important information.

## 8. Business Insights

The dashboard helps identify:

1. Overall sales and profit performance.
2. Monthly changes in sales and profitability.
3. Product categories and products contributing to sales.
4. Order cancellations and returns.
5. Customer payment preferences.
6. Fulfilment and geographical sales performance.

## 9. Business Recommendations

1. Monitor returned and cancelled orders to identify possible reasons for unsuccessful transactions.
2. Focus on high-performing products and categories to improve sales.
3. Analyse monthly sales and profit trends to support better business planning.

## 10. Project Structure

```text
Amazon-Sales-Dashboard/
│
├── README.md
│
├── data/
│   └── Original Dataset.xlsx
│
├── dashboard/
│   └── Amazon_India_Dashboard.xlsx
│
├── screenshots/
│   ├── dashboard.png
│   └── dashboard.pdf
│
└── Amazon Dashboard Report.docx
```

## 11. Conclusion

The Amazon India Sales Dashboard demonstrates how Microsoft Excel can be used for data cleaning, analysis and visualisation.

By using formulas, Pivot Tables and charts, raw sales data is converted into meaningful business information.

This project helped develop practical knowledge of data analysis, Excel dashboard creation and business performance reporting.

## 12. Author

**Chandaka Asha Lahari**

GitHub: https://github.com/ashalahari