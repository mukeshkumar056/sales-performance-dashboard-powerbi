# Sales Performance Dashboard (Power BI)

An interactive 3-page Power BI dashboard that analyzes retail sales, profit, product performance, payment modes and discounts for 2024 and 2025.

**LinkedIn post:** [Read the project write-up](https://lnkd.in/p/d6XTbWVG)

## Dashboard Pages

### 1. Overview
![Overview](images/overview.png)

### 2. Product Performance
![Product Performance](images/product-performance.png)

### 3. Payment & Discount
![Payment and Discount](images/payment-discount.png)

## Business Questions Answered
- What are the total sales, profit, quantity sold and number of orders?
- How do sales and profit change by month and by year?
- Which product categories and individual products sell the most (top 10) and the least (bottom 5)?
- Which categories bring the most profit?
- How do customers pay (cash vs. online), and which sale types (direct, online, wholesale) bring the most revenue?
- How much discount is given each month and on which products?

## Dashboard Features
- **Overview page:** KPI cards (Total Selling Value, Total Profit, Total Quantity Sold, Total Orders), sales by category, payment mode split, total sales and profit by month and year, quantity trend
- **Product Performance page:** category contribution treemap, top 10 and bottom 5 products, quantity and profit by category, sales by unit of measure (UOM), product detail table
- **Payment & Discount page:** sale type split, sale type vs. payment mode, average discount by month and by product
- **Slicers (filters):** Year, Month, Category, Product, Sale Type, Payment Mode
- **Navigation buttons** to move between pages
- 1920 x 1080 canvas with a dark navy theme

## Data
- **Period covered:** 1 Jan 2024 to 31 Dec 2025
- **Sheet1 (sales transactions):** 527 rows with date, product ID, quantity, sale type, payment mode, discount %, buying and selling values
- **Sheet2 (product master):** 45 products with category, unit of measure, buying price and selling price
- **Categories:** Personal Care, Household, Beverages, Grocery, Furnishing
- **Total Selling Value** = quantity x selling price x (1 - discount %)

## Tools Used
Power BI Desktop, DAX, Power Query, Excel

## Data Model
The `Sheet1` (sales) table connects to the `Sheet2` (product master) table through the Product ID column. Measures such as Total Profit, Total Orders and Total Quantity Sold are created with DAX.

## Key Insights
- **Sales grew in 2025:** total selling value rose from about 170,600 in 2024 to about 196,000 in 2025 (around +15%).
- **Profit margin is thin:** overall profit is about 9% of sales. Profit in 2025 was about 20,400 compared to about 13,700 in 2024.
- **Three categories lead:** Personal Care, Household and Beverages contribute about 23-24% of sales each. Grocery adds 17% and Furnishing is the smallest at 13%.
- **Top 3 products:** Plastic Mat (about 21,500), Carpet Roll (about 20,900) and Rubber Mat (about 18,400) have the highest sales. The lowest sellers are Dish Wash Bar, Detergent Bar, Match Box, Notebook and Table Salt, which are the products shown in the Bottom 5 chart.
- **Payment is evenly split:** cash (49.5%) and online (50.5%) bring almost equal revenue.
- **Direct sales dominate:** direct sales bring about 52% of revenue, online sales about 34% and wholesalers about 15%.
- **January is the strongest month overall**, and sales are lowest in March and April.

## Files
- `dashboard/Sales_Dashboard.pbix`: the Power BI file (open with the free Power BI Desktop app)
- `data/Sales_Data.xlsx`: the dataset used in the dashboard

## Repository Structure
```
sales-performance-dashboard-powerbi/
├── README.md
├── dashboard/
│   └── Sales_Dashboard.pbix
├── data/
│   └── Sales_Data.xlsx
└── images/
    ├── overview.png
    ├── product-performance.png
    └── payment-discount.png
```

## Author
Mukesh Kumar | Aspiring Data Analyst | [LinkedIn](https://www.linkedin.com/in/mukesh-kumar-a56023362) | [GitHub](https://github.com/mukeshkumar056)
