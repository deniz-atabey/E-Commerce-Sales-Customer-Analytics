# E-Commerce Sales & Customer Analytics

## Business Intelligence Case Study

This project presents a comprehensive Business Intelligence and Customer Analytics study based on 30,000 e-commerce orders from 8,683 unique customer IDs (January 2023 to December 2026).

The objective is to transform raw transactional data into actionable business insights through exploratory data analysis (EDA), KPI reporting, customer analytics, profitability analysis, return analysis, and strategic business recommendations.

---

## Executive KPI Dashboard

![Executive KPI Dashboard](images/kpi_dashboard.png)


---

## Project Objectives

This analysis focuses on answering the following business questions:

* Which product categories generate the highest revenue?
* Which categories generate the highest profit?
* How does customer behavior affect profitability?
* How do discounts impact profit margins?
* Which customer segments are most valuable?
* Which product categories experience the highest return rates?
* What strategic actions can improve overall business performance?

---

## Dataset

### Source

This project uses the publicly available **E-Commerce Orders Dataset 2026** published on Kaggle.

Dataset Source:
E-Commerce Orders Dataset 2026 (Kaggle)

https://www.kaggle.com/datasets/mmumairkhattak/e-commerce-orders-dataset-2026-scra

License: MIT

> **Note:** the dataset appears to be synthetic. Cities do not always match their country, and the same `Customer_ID` can appear with a different gender, country or segment on different orders. The project demonstrates the analysis workflow; the figures do not describe a real business.

### Dataset Characteristics

* 30,000 orders (8,683 unique customer IDs)
* 41 business-related features
* Customer demographics
* Product information
* Revenue and profit indicators
* Discount and shipping information
* Return behavior metrics
* No missing values

The dataset is used solely for educational and portfolio purposes.

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab
* Jupyter Notebook

The notebook loads the CSV through Colab's file upload cell. To run it locally, skip that cell; the CSV is already in the repository.

---

# Revenue Analysis

### Revenue by Product Category

![Revenue by Category](images/revenue_category.png)

### Revenue by Country

![Revenue by Country](images/revenue_country.png)

### Monthly Revenue Trend

![Monthly Revenue Trend](images/monthly_revenue.png)

### Revenue Insights

* Electronics generated the highest revenue.
* Revenue distribution across countries was relatively balanced.
* Revenue is the sum of `Order_Amount` for all 30,000 orders (about $11.37M), which includes 1,771 cancelled and 3,033 returned orders. Excluding cancelled orders it is about $10.67M.
* The monthly chart adds up each calendar month across 2023 to 2026, so it shows seasonality, not a trend over time. In that pooled view August is the strongest month and October the weakest.

---

# Customer Analytics

### Customer Segment Distribution

![Customer Segments](images/customer_segments.png)

### Customer Age Distribution

![Customer Age Distribution](images/customer_age_distribution.png)

### Customer Gender Distribution

![Customer Gender Distribution](images/customer_gender_distribution.png)

### Customer Lifetime Value Distribution

![Customer Lifetime Value](images/clv_distribution.png)

### Customer Insights

* About 40% of orders are tagged as Returning customers. The segment, age and gender charts count orders, not unique customers, because the same customer ID can carry different values on different orders.
* The average customer age across orders was approximately 36 years.
* Gender distribution was nearly balanced.
* Customer Lifetime Value was highly right-skewed, indicating a valuable high-spending customer segment.

---

# Profitability Analysis

### Profit by Product Category

![Profit by Category](images/profit_by_category.png)

### Profit Margin by Product Category

![Profit Margin](images/profit_margin.png)

### Impact of Discounts on Profitability

![Discount Impact](images/discount_impact.png)

### Profitability Insights

* Electronics generated the highest absolute profit.
* Beauty and Fashion achieved the highest profit margins.
* Higher discount levels consistently reduced profit margins.
* Overall profit margin (total profit divided by total revenue) is 19.5%. The 21.97% shown in the KPI dashboard is the simple average of per-order margins.
* Profitability remained healthy across most categories.

---

# Return Analysis

### Return Rate by Product Category

![Return Rate](images/return_rate.png)

### Return Insights

* Overall return rate was approximately 10.1%.
* Fashion products experienced the highest return rates.
* Electronics maintained moderate return rates despite strong sales volume.
* Return management presents a significant opportunity for cost optimization.

---

# Key Findings

### Revenue Performance
- Total revenue reached approximately **USD 11.37 million**.
- Electronics was the largest revenue-generating category.
- Pooled by calendar month across 2023 to 2026, revenue was relatively stable, with August the strongest month.

### Customer Analytics
- Orders from Returning customers made up approximately **40%** of all orders.
- The average customer age was approximately **36 years**.
- Gender distribution was nearly balanced between male and female customers.
- Customer Lifetime Value distribution was highly skewed, indicating the presence of valuable high-spending customer segments.

### Profitability
- Total profit exceeded **USD 2.21 million** (overall margin 19.5%).
- Electronics generated the highest absolute profit.
- Beauty and Fashion achieved the highest profit margins.
- Higher discount levels were consistently associated with lower profit margins.

### Returns
- The overall return rate was approximately **10.1%**.
- Fashion products experienced the highest return rates.
- Electronics maintained relatively moderate return rates despite strong sales volume.


---

# Business Recommendations

![Business Recommendations](images/images_13.png)


---

## Repository Structure

```text
E-Commerce-Sales-Customer-Analytics/
│
├── images/
│   ├── .gitkeep
│   ├── kpi_dashboard.png
│   ├── revenue_category.png
│   ├── revenue_country.png
│   ├── monthly_revenue.png
│   ├── customer_segments.png
│   ├── customer_age_distribution.png
│   ├── customer_gender_distribution.png
│   ├── clv_distribution.png
│   ├── profit_by_category.png
│   ├── profit_margin.png
│   ├── discount_impact.png
│   ├── return_rate.png
│   └── images_13.png        # business recommendations
│
├── ecommerce_orders_dataset.csv
├── E_Commerce_Sales_&_Customer_Analytics_Business_Intelligence_Case_Study.ipynb
├── README.md
└── LICENSE
```

---

## Author

CoreLogic Labs

Business Intelligence | Data Analytics | Customer Analytics | Python

GitHub:
https://github.com/CoreLogicLabs
