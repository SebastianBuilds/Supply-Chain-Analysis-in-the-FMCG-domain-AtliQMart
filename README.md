# 📦 Supply Chain Analysis – AtliQ Mart

![AtliQ Mart Logo](./Atliq_logo_for_dashboard.png)

## 📊 Project Overview

**AtliQ Mart** is a growing FMCG manufacturer headquartered in Gujarat, India, currently operating in **Surat, Ahmedabad, and Vadodara**.

The company plans to expand into other metropolitan and Tier-1 cities within the next two years. However, several key customers have not renewed their annual contracts due to **service-level issues**, particularly delayed and incomplete deliveries.

This project focuses on analyzing supply-chain performance using **Power BI** and identifying the major factors affecting customer service and order fulfillment.

The analysis tracks:

* **On-Time Delivery (OT%)**
* **In-Full Delivery (IF%)**
* **On-Time In-Full (OTIF%)**
* **Line Fill Rate (LIFR%)**
* Delivery delays
* Customer-level performance
* Product-level performance
* Category-wise performance
* Target vs. actual performance

---

## 🎯 Business Problem

AtliQ Mart was experiencing customer dissatisfaction because some essential products were:

* ❌ Not delivered on time
* ❌ Not delivered in full
* ❌ Frequently delayed
* ❌ Unavailable when required

Management wanted the Supply Chain Analytics team to monitor delivery performance on a **daily basis** and identify customers, products, and categories that were underperforming.

The objective was to build a Power BI dashboard that would help management:

1. Monitor supply-chain KPIs.
2. Compare actual performance against targets.
3. Identify customers with poor service levels.
4. Identify frequently delayed products.
5. Understand the reasons behind delivery issues.
6. Take corrective actions before expanding into new markets.

---

# 🛠️ Tools & Technologies

| Tool              | Purpose                               |
| ----------------- | ------------------------------------- |
| **Power BI**      | Dashboard development & visualization |
| **DAX**           | KPI and metric calculations           |
| **Power Query**   | Data cleaning & transformation        |
| **Excel**         | Metrics and business requirements     |
| **CSV**           | Source datasets                       |
| **Data Modeling** | Connecting fact and dimension tables  |

---

# 📁 Dataset & Repository Structure

```text
Supply-Chain-Analysis-in-the-FMCG-domain-AtliQMart/
│
├── Atliq_logo_for_dashboard.png
├── C2 Business Knowledge.pdf
├── README.md
│
├── Supply Chain Insights - Atliq Mart.pbix
│
├── dim_customers.csv
├── dim_date.csv
├── dim_products.csv
├── dim_targets_orders.csv
│
├── fact_order_lines.csv
├── fact_orders_aggregate.csv
│
├── meta_data.txt
└── metrics_list.xlsx
```

### Dataset Description

* `dim_customers.csv` – Customer master data
* `dim_date.csv` – Date/calendar information
* `dim_products.csv` – Product information
* `dim_targets_orders.csv` – Customer-level target metrics
* `fact_order_lines.csv` – Order-line level data
* `fact_orders_aggregate.csv` – Aggregated order information
* `metrics_list.xlsx` – Required business metrics
* `C2 Business Knowledge.pdf` – Stakeholder/business requirements
* `Supply Chain Insights - Atliq Mart.pbix` – Power BI dashboard
* `Atliq_logo_for_dashboard.png` – Project branding/logo

---

# 📈 Key KPIs

### 1. On-Time Delivery (OT%)

Measures the percentage of orders delivered on or before the expected delivery date.

### 2. In-Full Delivery (IF%)

Measures the percentage of orders where the complete quantity requested by the customer was delivered.

### 3. On-Time In-Full (OTIF%)

Measures the percentage of orders that were delivered **both on time and in full**.

### 4. Line Fill Rate (LIFR%)

Measures the percentage of ordered product lines that were successfully fulfilled.

### 5. Average Delay

Measures the average number of days by which orders were delivered after the expected delivery date.

---

# 📊 Power BI Dashboard

The dashboard provides an interactive view of AtliQ Mart's supply-chain performance.

### Dashboard Preview

> 📌 Upload a screenshot of your Power BI dashboard to the repository as `dashboard.png`.

Then use:

![AtliQ Mart Supply Chain Dashboard](./dashboard.png)

### Dashboard Analysis Includes

* KPI cards
* Actual vs. target performance
* Monthly trends
* Customer-level analysis
* Product-level analysis
* Category-level analysis
* Delivery delay analysis
* OT%, IF%, and OTIF% performance
* Line Fill Rate analysis

---

# 🔍 Key Business Insights

## 1. Significant Performance Gap

There is a significant gap between the **actual performance and target values** for:

* OT%
* IF%
* OTIF%

This indicates that AtliQ Mart needs to improve its overall order fulfillment and delivery operations.

---

## 2. Low Line Fill Rate

The **Line Fill Rate (LIFR) is approximately 66%**, indicating that a considerable proportion of ordered product lines are not being completely fulfilled.

### Recommendation

AtliQ Mart should:

* Improve inventory planning.
* Maintain adequate safety stock.
* Identify frequently unavailable products.
* Improve demand forecasting.
* Monitor stock availability regularly.

---

## 3. OTIF Performance Gap

The **OTIF% is significantly below the target**, with a gap of approximately **30 percentage points**.

This indicates that customers are frequently experiencing orders that are either:

* Delivered late
* Delivered partially
* Or both

### Recommendation

The company should optimize:

* Warehouse operations
* Inventory availability
* Transportation planning
* Delivery routes
* Order processing
* Supplier coordination

---

## 4. Late Deliveries

Approximately **40% of orders are delivered late**, with an average delay of around **2 days**.

### Recommendation

AtliQ Mart should investigate:

* Transportation delays
* Warehouse processing time
* Inventory shortages
* Supplier delays
* Inefficient delivery routes

---

## 5. Category Performance

**Dairy products account for a significant proportion of orders**, indicating strong demand within this category.

### Recommendation

AtliQ Mart should consider:

* Improving dairy inventory availability
* Expanding high-performing products
* Maintaining sufficient safety stock
* Using demand forecasting to prevent stockouts

---

## 6. Customer-Level Performance

Customers such as:

* **Lotus Mart**
* **Coolblue**
* **Acclaimed Stores**

have a high number of orders but also experience delivery-performance challenges.

### Recommendation

AtliQ Mart should prioritize these high-volume customers and investigate the causes of their delivery issues.

---

## 7. Product-Level Performance

Products such as:

* **Butter**
* **Milk**
* **Ghee**

show frequent delivery delays.

These products should receive additional attention from the supply-chain team because they are important FMCG products with potentially high demand.

---

# 💡 Recommendations

Based on the analysis, AtliQ Mart should focus on:

### 📦 Inventory Optimization

Maintain appropriate inventory levels for high-demand products and reduce stockout situations.

### 🚚 Logistics Optimization

Optimize delivery routes and transportation schedules to reduce late deliveries.

### 📊 Demand Forecasting

Use historical order data to forecast demand and improve inventory planning.

### 🤝 Supplier Management

Regularly evaluate supplier performance and develop corrective action plans for underperforming suppliers.

### 👥 Customer Prioritization

Focus on high-volume customers where poor service levels could have a significant business impact.

### 📈 Continuous Performance Monitoring

Create a regular supply-chain review process to monitor:

**OT% → IF% → OTIF% → LIFR% → Delivery Delays**

This will allow management to identify problems early and take corrective action.

---

# 🧠 Business Impact

Improving supply-chain performance can help AtliQ Mart:

* Increase customer satisfaction
* Improve customer retention
* Reduce delivery delays
* Reduce stockouts
* Improve inventory utilization
* Increase operational efficiency
* Strengthen customer relationships
* Successfully expand into new markets

---

# 📌 Project Objective

The primary objective of this project is to transform raw supply-chain data into **actionable business insights** using Power BI.

The dashboard enables management to quickly answer questions such as:

> **Are we delivering orders on time?**

> **Are customers receiving their complete orders?**

> **Which customers are experiencing poor service?**

> **Which products are frequently delayed?**

> **Are we meeting our supply-chain targets?**

---

# 🚀 Future Improvements

Potential improvements to this project include:

* Predictive demand forecasting
* Machine-learning-based delay prediction
* Automated Power BI refresh
* Supplier performance scoring
* Inventory stockout prediction
* Real-time logistics monitoring
* Automated alerts for KPI breaches

---

# 👨‍💻 Author

**SebastianBuilds**

GitHub:
https://github.com/SebastianBuilds

---

# ⭐ If You Found This Project Useful

Feel free to **star ⭐ the repository** and explore the Power BI dashboard and datasets.

---

## 📂 Project Repository

[🔗 Supply Chain Analysis – AtliQ Mart](https://github.com/SebastianBuilds/Supply-Chain-Analysis-in-the-FMCG-domain-AtliQMart)
