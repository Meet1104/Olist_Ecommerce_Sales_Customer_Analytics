# 🛒 Olist E-Commerce Sales & Customer Analytics

An end-to-end **E-Commerce Data Analytics and Business Intelligence Project** using MySQL and Microsoft Power BI to analyze sales performance, customer behaviour, product performance, seller performance, delivery operations, and payment trends.

---

## 📌 Project Overview

This project analyzes the Brazilian Olist E-Commerce public dataset to understand business performance and generate meaningful business insights.

The project uses MySQL for data management and analytical data preparation, and Microsoft Power BI for interactive dashboards and data visualization.

The main objective is to transform raw e-commerce data into meaningful insights that help businesses make better data-driven decisions.

## 🎯 Business Objectives

- Analyze overall sales and order performance.
- Understand customer purchasing and repeat purchase behaviour.
- Identify top-performing product categories.
- Evaluate seller performance and sales contribution.
- Monitor delivery performance and late deliveries.
- Analyze payment methods and installment behaviour.
- Build interactive dashboards for business stakeholders.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL | Database management and data analysis |
| Microsoft Power BI | Interactive dashboards and visualizations |
| DAX | KPI calculations and analytical measures |
| Power Query | Data transformation and preparation |
| Excel / CSV | Dataset storage and inspection |
| Git & GitHub | Version control and project documentation |

## 📂 Project Structure

```text
Olist_Ecommerce_Sales_Customer_Analytics/
│
├── Main Dataset/
│   ├── olist_customers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   └── product_category_name_translation.csv
│
├── Cleaned Dataset/
│   ├── vw_customer_intelligence.txt
│   ├── vw_delivery_performance.txt
│   ├── vw_monthly_sales(1).txt
│   ├── vw_payment_performance.txt
│   ├── vw_product_performance.txt
│   └── vw_seller_performance.txt
│
├── Olist_ECommerce_Analytics.pbix
│
├── Dashboard Screenshots/
│   ├── Executive_Overview.png
│   ├── Customer_Intelligence.png
│   ├── Product_Seller_Performance.png
│   └── Delivery_Payment_Analytics.png
│
└── README.md
```

## 📊 Dataset Information

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

The dataset contains real-world e-commerce transaction information, including:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Payments
- Reviews
- Geolocation
- Product Category Translation

### Dataset Record Counts

| Dataset Table | Total Records |
|---|---:|
| Customers | 99,441 |
| Orders | 99,441 |
| Order Items | 112,650 |
| Products | 32,951 |
| Sellers | 3,095 |
| Payments | 103,886 |
| Reviews | 99,223 |
| Geolocation | 1,000,163 |
| Category Translation | 71 |

## 📈 Power BI Dashboard

The Power BI dashboard consists of four interactive pages, each designed to analyze a different area of e-commerce business performance.

### 1. Executive Overview

**Objective:** Provide a high-level overview of overall business performance.

**Key KPIs:**
- Total Sales
- Total Orders
- Average Order Value
- Total Items Sold

**Visualizations:**
- Monthly Sales Trend
- Top 10 Seller Cities
- Top 10 Product Categories
- Product Category Contribution
- Payment Method Analysis

<img width="434" height="243" alt="Screenshot 2026-12-27 104108" src="https://github.com/user-attachments/assets/119776c1-5b08-4eb9-bb02-ed94d174a59d" />

### 2. Customer Intelligence

**Objective:** Understand customer purchasing behaviour and spending patterns.

**Key KPIs:**
- Total Customers
- Repeat Customers
- Average Customer Spending
- Repeat Purchase Rate

**Visualizations:**
- One-time vs Repeat Customers
- Customer Purchase Frequency
- Top 10 Customers by Total Spending
- Monthly Sales and Average Order Value Analysis

<img width="428" height="243" alt="Screenshot 2026-12-27 104315" src="https://github.com/user-attachments/assets/cfef64d9-4dd6-4fa8-9057-11e7bb5d2123" />

### 3. Product & Seller Performance

**Objective:** Evaluate product category performance and seller contribution.

**Key KPIs:**
- Total Product Sales
- Total Sellers
- Top Category Sales
- Average Sales per Seller

**Visualizations:**
- Seller Performance Matrix
- Top 10 Sellers by Sales
- Product Category Sales Distribution

<img width="572" height="320" alt="Screenshot 2026-12-27 104400" src="https://github.com/user-attachments/assets/33426909-83a8-4fbf-8e1c-b2039abc0023" />

### 4. Delivery & Payment Analytics

**Objective:** Analyze logistics performance and customer payment behaviour.

**Key KPIs:**
- On-Time Delivery Rate
- Average Delivery Days
- Late Deliveries
- Total Payment

**Visualizations:**
- Payment Transaction Volume
- Delivery Status Analysis
- Delivery Time Distribution
- Payment Method Analysis
- Average Installments by Payment Method

<img width="575" height="323" alt="Screenshot 2026-12-27 104421" src="https://github.com/user-attachments/assets/5bf32180-29cc-4632-a9cf-0a20ff2469ae" />

## 📌 Key Business Insights

Based on the project analysis:

1. **Sales Performance:** Total delivered merchandise sales were approximately R$13.22 million.
2. **Order Performance:** The analysis includes 96,478 delivered orders.
3. **Customer Retention:** 2,801 customers made repeat purchases, representing approximately 3% of unique customers.
4. **Product Performance:** Health & Beauty was the leading product category by sales, generating approximately R$1.23 million.
5. **Delivery Performance:** Approximately 91.89% of delivered orders were classified as on time.
6. **Delivery Challenges:** 7,826 delivered orders were classified as late.
7. **Payment Behaviour:** Credit card was the leading payment method by transaction volume.

*Note: Sales and delivery insights use delivered-order analysis, whereas payment insights use the payment analysis dataset.*

## 💡 Business Value

This project demonstrates how raw e-commerce data can be transformed into meaningful business intelligence.

It helps businesses:

- Monitor sales and business performance.
- Identify valuable customers.
- Understand product and seller contributions.
- Evaluate delivery efficiency.
- Understand customer payment preferences.
- Identify opportunities for business improvement.

## 🚀 Future Improvements

- Develop advanced customer segmentation.
- Add customer retention and cohort analysis.
- Implement more advanced time-intelligence measures.
- Improve the data model for cross-dashboard filtering.
- Publish the dashboard using Power BI Service.

## 👨‍💻 Author

**Meet Golakiya**

Aspiring Data Analyst | SQL | Power BI | Excel | Python

- GitHub: [Meet1104](https://github.com/Meet1104)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/meetgolakiya1494/)

---

⭐ If you find this project useful, consider giving this repository a star!

