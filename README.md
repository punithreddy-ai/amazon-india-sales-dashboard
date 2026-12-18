# Amazon India Sales Dashboard

<<<<<<< HEAD
**Student:** PUNITHREDDY K R  
**Tool Used:** Microsoft Excel
=======
**Student:** [PUNITHREDDY K R]   |   **Tool Used:** [Microsoft Excel]
>>>>>>> 0f4537d4962120962804aec63bdcff22ec3e9593

## 1. Project Overview

The Amazon India Sales Dashboard is an Excel-based business intelligence project designed to analyze and visualize the company's sales performance. The dashboard helps business managers understand important business metrics without having to analyze raw data or perform manual calculations.

It provides a clear overview of sales, profit, product performance, order status, returns, cancellations, payment methods, fulfilment methods, and state-wise performance through interactive KPI cards, charts, and filters.

## 2. Dataset

<<<<<<< HEAD
- **Dataset File:** `Amazon_Sales_Data_India.xlsx`
- **Sheet Name:** `Amazon Sales Data India`
- **Total Records:** 10,000 orders
- **Total Columns:** 13 original columns
- **Time Period:** January 2024 – August 2026
- **Categories:** 5
- **Products:** 25
- **States:** 10

### The dataset contains the following information

- **Order details:** Order ID and Order Date
- **Product details:** Category, Product and Quantity
- **Financial details:** Unit Price, Discount, Total Sales and Profit
- **Payment details:** Payment Method
- **Delivery details:** Fulfilment Method and Order Status
- **Geographic details:** Shipping State

### Business requirements covered

- **Overall Sales & Profit Performance:** Total sales, profit, orders, units sold, average order value, profit margin and monthly trends.
- **Category & Product Performance:** Category-wise sales, profit, units sold and top 10 products.
- **Order Status & Revenue Loss:** Delivered, shipped, returned and cancelled orders, return rate, cancellation rate and revenue loss.
- **Payment, Fulfilment & Geographic Performance:** Payment methods, fulfilment methods and state-wise sales, profit and orders.
=======
Dataset File: Amazon_Sales_Data_India.xlsx

Sheet Name: Amazon Sales Data India

Total Records: 10,000 orders

Total Columns: 13 original columns

Time Period: January 2024 – August 2026

Categories: 5

Products: 25

States: 10

#### The dataset contains the following information:

- Order details: Order ID and Order Date

- Product details: Category, Product and Quantity

- Financial details: Unit Price, Discount, Total Sales and Profit

- Payment details: Payment Method

- Delivery details: Fulfilment Method and Order Status

- Geographic details: Shipping State

#### The dashboard addresses four major business requirements:

- Overall Sales & Profit Performance: Total sales, profit, orders, units sold, average order value, profit margin and monthly trends.

- Category & Product Performance: Category-wise sales, profit, units sold and top 10 products.

- Order Status & Revenue Loss: Delivered, shipped, returned and cancelled orders, return rate, cancellation rate and revenue loss.

- Payment, Fulfilment & Geographic Performance: Payment methods, fulfilment methods and state-wise sales, profit and orders.
>>>>>>> 0f4537d4962120962804aec63bdcff22ec3e9593

## 3. Data Preparation

Before building the dashboard, the dataset was explored and prepared to ensure accurate calculations and meaningful visualizations.

<<<<<<< HEAD
### Checks performed

- Checked all 10,000 records for missing values.
- Verified the dataset structure and column names.
- Checked order dates and converted them into appropriate date formats.
- Reviewed product categories, payment methods, fulfilment methods and order statuses.
- Verified the numerical columns used for sales, profit and quantity calculations.
- Checked the order records and `Order_ID` uniqueness.

### Helper fields created

- **Year:** Extracted from `Order_Date`.
- **Month:** Extracted from `Order_Date` for monthly sales and profit analysis.

### Treatment of cancelled and returned orders

- Cancelled orders were retained because they are important for understanding business losses.
- Returned orders were retained to calculate return rates and revenue loss.
- Returned and cancelled orders have ₹0 profit in the dataset.
- Their sales values were included when calculating gross order sales and revenue loss, rather than treating them as successful completed sales.
=======
#### Checks performed:

- Checked all 10,000 records for missing values.

- Verified the dataset structure and column names.

- Checked order dates and converted them into appropriate date formats.

- Reviewed product categories, payment methods, fulfilment methods and order statuses.

- Verified the numerical columns used for sales, profit and quantity calculations.

- Checked the order records and Order_ID uniqueness.

#### Helper fields created:

- Year – Extracted from Order_Date.

- Month – Extracted from Order_Date for monthly sales and profit analysis.

#### Treatment of cancelled and returned orders:

- Cancelled orders were retained because they are important for understanding business losses.

- Returned orders were retained to calculate return rates and revenue loss.

- Returned and cancelled orders have ₹0 profit in the dataset.

- Their sales values were included when calculating gross order sales and revenue loss, rather than treating them as successful completed sales.

>>>>>>> 0f4537d4962120962804aec63bdcff22ec3e9593
- This approach allows management to understand both the business generated and the revenue affected by returns and cancellations.

## 4. KPI Definitions

<<<<<<< HEAD
The dashboard uses Excel formulas such as `SUMIFS`, `COUNTIFS`, `INDEX` and `MATCH` to calculate KPIs dynamically based on the selected filters.

| KPI | Calculation |
|---|---|
| Total Sales | Sum of `Total_Sales_INR` |
| Total Profit | Sum of `Profit_INR` |
| Total Orders | Count of `Order_ID` |
| Units Sold | Sum of `Quantity` |
| Average Order Value | Total Sales ÷ Total Orders |
| Profit Margin % | (Total Profit ÷ Total Sales) × 100 |
| Return Rate % | (Returned Orders ÷ Total Orders) × 100 |
| Cancellation Rate % | (Cancelled Orders ÷ Total Orders) × 100 |
| Revenue Lost | Sales value of returned + cancelled orders |

### Key dashboard metrics

- **Total Sales:** ₹15.58 Crore
- **Total Profit:** ₹3.32 Crore
- **Total Orders:** 10,000
- **Total Units Sold:** 24,926
- **Average Order Value:** Approximately ₹15,579
- **Profit Margin:** 21.3%

## 5. Dashboard Preview

The Amazon India Sales Dashboard provides a comprehensive, interactive view of business performance through KPI cards, charts, and dropdown filters.

### Overall Sales & Category Performance

![Amazon India Dashboard - Overall Sales and Category Performance](screenshots/dashboard-overview.webp)

This section includes:

- Overall sales, profit, orders, units sold and profit margin.
- Monthly sales and profit trends.
- Category-wise sales, profit and units sold.
- Top 10 products by sales.

### Order Status & Revenue Loss Analysis

![Amazon India Dashboard - Order Status and Revenue Loss](screenshots/order-status-analysis.webp)

This section includes:

- Delivered, shipped, returned and cancelled orders.
- Return rate and cancellation rate.
- Revenue lost due to returns and cancellations.
- Category-wise returns and cancellations.

### Payment, Fulfilment & Geographic Performance

![Amazon India Dashboard - Payment, Fulfilment and State Performance](screenshots/payment-fulfilment-geography.webp)

This section includes:

- Sales and profit by payment method.
- Sales and profit by fulfilment method.
- State-wise sales and profit.
- State-wise order distribution.
- State summary table with sales, profit, orders, margin and sales share.

### Interactive Dashboard Filters

The dashboard provides three dropdown filters:

- **Year:** Filter business performance by year.
- **Category:** Analyze a particular product category.
- **State:** View performance for a particular state.

All relevant KPI cards, charts and summary values update automatically based on the selected filters.

## 6. Key Findings

1. **Overall Performance:** The business generated ₹15.58 Crore in sales and ₹3.32 Crore in profit from 10,000 orders, with a profit margin of 21.3%.
2. **Sales Growth:** Sales increased by 7.5% and profit increased by 9.6% during January–August 2026 compared with the same period in 2025. In 2025, sales were nearly flat compared with 2024, increasing by only 0.7%.
3. **Category Performance:** Electronics & Mobiles is the leading category in terms of sales and profit, making it the biggest contributor to business performance.
4. **Top Products:** Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds and Smartwatch are among the leading products by sales.
5. **Order Status:** Out of 10,000 orders, 8,147 were delivered, 868 were shipped, 485 were returned and 500 were cancelled.
6. **Revenue Loss:** Returns and cancellations together account for approximately ₹1.56 Crore in affected sales value, representing around 10% of total sales.
7. **Payment Methods:** UPI is the most frequently used payment method, accounting for approximately half of all orders.
8. **Fulfilment Performance:** Amazon Fulfilment (FBA) handles approximately 70% of orders.
9. **Geographic Performance:** Maharashtra, Karnataka and Delhi are the largest markets, while Kerala and Rajasthan have comparatively lower sales.

## 7. Recommendations

1. **Focus on High-Performing Categories:** Expand inventory and promotional activities for Electronics & Mobiles because it contributes the highest sales and profit.
2. **Reduce Returns and Cancellations:** Analyze categories with higher return and cancellation rates. Improve product descriptions, sizing information and delivery reliability to reduce revenue loss.
3. **Encourage Digital Payments:** Promote UPI and other prepaid payment options to reduce dependency on Cash on Delivery and potentially lower cancellation rates.
4. **Improve Fulfilment Efficiency:** Strengthen Amazon Fulfilment (FBA) operations and encourage suitable sellers to use reliable fulfilment methods.
5. **Expand Geographic Reach:** Maintain strong business performance in Maharashtra, Karnataka and Delhi while introducing targeted offers and marketing campaigns in Kerala and Rajasthan.

## 8. How to Use the Dashboard

1. Download and open `Amazon_India_Dashboard.xlsx` in Microsoft Excel.
2. Navigate to the **Dashboard** worksheet.
3. Use the three dropdown filters available at the top:
   - **Year:** Select a particular year or All.
   - **Category:** Select a product category or All.
   - **State:** Select a state or All.
4. The KPI cards, charts and business summary automatically update based on the selected filters.
5. Select **All** in all three filters to restore the complete business overview.

**Note:** Category comparison charts always display all five categories to make comparisons easier. Year-on-year comparisons use January–August data to ensure a fair comparison because 2026 data is available only until August.

## 9. Limitations

- The dataset contains only 10,000 order records and may not represent the complete Amazon India business.
- Data is available only from January 2024 to August 2026.
- The dashboard is based on historical data and does not provide real-time sales updates.
- Customer-level analysis, customer segmentation and repeat purchase behaviour are not included.
- Product return reasons and customer feedback are not available in the dataset.
- Delivery performance is analyzed through fulfilment methods, but detailed delivery times and logistics costs are not available.
- The dashboard uses Excel formulas and charts; it does not include predictive analytics or machine learning models.
=======
The dashboard uses Excel formulas such as SUMIFS, COUNTIFS, INDEX and MATCH to calculate KPIs dynamically based on the selected filters.

KPI Calculation

- Total Sales = Sum of Total_Sales_INR

- Total Profit = Sum of Profit_INR

- Total Orders = Count of Order_ID

- Units Sold = Sum of Quantity

- Average Order Value = Total Sales ÷ Total Orders

- Profit Margin % = (Total Profit ÷ Total Sales) × 100

- Return Rate % = (Returned Orders ÷ Total Orders) × 100

- Cancellation Rate % = (Cancelled Orders ÷ Total Orders) × 100

- Revenue Lost = Sales value of returned + cancelled orders

#### Key dashboard metrics:
Total Sales: ₹15.58 Crore

Total Profit: ₹3.32 Crore

Total Orders: 10,000

Total Units Sold: 24,926

Average Order Value: Approximately ₹15,579

Profit Margin: 21.3%

## 5. Dashboard Preview

The dashboard provides a single-page view of Amazon India's business performance.

Dashboard features:
Interactive Year filter
Interactive Category filter
Interactive State filter
KPI cards for overall business performance
Monthly sales and profit trend charts
Category-wise sales, profit and quantity analysis
Top 10 products by sales
Order status and revenue loss analysis
Payment and fulfilment performance
State-wise sales, profit and order analysis
Automatic business summary
All dashboard calculations and charts update automatically when filters are changed.

## 6. Key Findings
1. Overall Performance: The business generated ₹15.58 Crore in sales and ₹3.32 Crore in profit from 10,000 orders, with a profit margin of 21.3%.
2. Sales Growth: Sales increased by 7.5% and profit increased by 9.6% during January–August 2026 compared with the same period in 2025. In 2025, sales were nearly flat compared with 2024, increasing by only 0.7%.
3. Category Performance: Electronics & Mobiles is the leading category in terms of sales and profit, making it the biggest contributor to business performance.
4. Top Products: Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds and Smartwatch are among the leading products by sales.
5. Order Status: Out of 10,000 orders, 8,147 were delivered, 868 were shipped, 485 were returned and 500 were cancelled.
6. Revenue Loss: Returns and cancellations together account for approximately ₹1.56 Crore in affected sales value, representing around 10% of total sales.
7. Payment Methods: UPI is the most frequently used payment method, accounting for approximately half of all orders.
8. Fulfilment Performance: Amazon Fulfilment (FBA) handles approximately 70% of orders.
9. Geographic Performance: Maharashtra, Karnataka and Delhi are the largest markets, while Kerala and Rajasthan have comparatively lower sales.

## 7. Recommendations
1. Focus on High-Performing Categories: Expand inventory and promotional activities for Electronics & Mobiles because it contributes the highest sales and profit.
2. Reduce Returns and Cancellations: Analyze categories with higher return and cancellation rates. Improve product descriptions, sizing information and delivery reliability to reduce revenue loss.
3. Encourage Digital Payments: Promote UPI and other prepaid payment options to reduce dependency on Cash on Delivery and potentially lower cancellation rates.
4. Improve Fulfilment Efficiency: Strengthen Amazon Fulfilment (FBA) operations and encourage suitable sellers to use reliable fulfilment methods.
5. Expand Geographic Reach: Maintain strong business performance in Maharashtra, Karnataka and Delhi while introducing targeted offers and marketing campaigns in Kerala and Rajasthan.

## 8. How to Use the Dashboard
Download and open Amazon_India_Dashboard.xlsx in Microsoft Excel.
Navigate to the Dashboard worksheet.
Use the three dropdown filters available at the top:
Year: Select a particular year or All.
Category: Select a product category or All.
State: Select a state or All.
The KPI cards, charts and business summary automatically update based on the selected filters.
Select All in all three filters to restore the complete business overview.

Note: Category comparison charts always display all five categories to make comparisons easier. Year-on-year comparisons use January–August data to ensure a fair comparison because 2026 data is available only until August.

## 9. Limitations
The dataset contains only 10,000 order records and may not represent the complete Amazon India business.
Data is available only from January 2024 to August 2026.
The dashboard is based on historical data and does not provide real-time sales updates.
Customer-level analysis, customer segmentation and repeat purchase behaviour are not included.
Product return reasons and customer feedback are not available in the dataset.
Delivery performance is analyzed through fulfilment methods, but detailed delivery times and logistics costs are not available.
The dashboard uses Excel formulas and charts; it does not include predictive analytics or machine learning models.
>>>>>>> 0f4537d4962120962804aec63bdcff22ec3e9593
