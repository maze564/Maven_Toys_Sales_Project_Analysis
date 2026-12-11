# 💡 Power Bi Project by Abdul Muiz

# Maven Toys Sales Project Analysis
A Power BI project analyzing Maven Toys sales and profit trends across products, stores, and categories to uncover key business insights.

## 🔗 Project Link :

[Maven_Toys_Sales_Analysis](Maven_Toys_Sales_Analysis.pbix)

---

## 📌 Project Overview

This project is an **end-to-end Power BI business intelligence solution** built on the **Maven Toys Sales dataset**. It analyzes toy sales performance across **products, categories, stores, locations, cities, and time (2022–2023)**, with a strong focus on **revenue, profit, inventory efficiency, and store performance**.

The goal of this project is to demonstrate **data modeling, DAX, dashboard design, and business storytelling** skills suitable for a **Data Analyst / Power BI Developer portfolio**.

---

## 🎯 Business Objectives

* Identify **top-performing products and categories**
* Analyze **store and location-wise revenue contribution**
* Track **sales trends over time (Year → Quarter → Month)**
* Evaluate **profitability and margins**
* Monitor **inventory health and turnover**
* Enable **data-driven decisions** for product planning and store optimization

---

## 🧩 Data Model

The project uses a **star-schema-inspired relational model** optimized for Power BI performance.

### Tables Used:

* **Sales (Fact Table)**

  * Sale_ID
  * Date
  * Year
  * Product_ID
  * Store_ID
  * Units

* **Products (Dimension)**

  * Product_ID
  * Product_Name
  * Product_Category
  * Product_Price
  * Product_Cost

* **Stores (Dimension)**

  * Store_ID
  * Store_Name
  * Store_City
  * Store_Location

* **Inventory (Bridge / Fact-like Table)**

  * Product_ID
  * Store_ID
  * Stock_On_Hand

### Relationships:

* Products (1) → Sales (*)
* Stores (1) → Sales (*)
* Products (1) → Inventory (*)
* Stores (1) → Inventory (*)

This model supports **accurate aggregation, filtering, and time-based analysis**.

<img width="1128" height="649" alt="image" src="https://github.com/user-attachments/assets/a05086f7-380f-4ccd-9399-0c66c7446d8e" />

---

## 🧮 DAX (Data Analysis Expressions)  Measures

Some important DAX measures created for the analysis :
```
Total_Revenue = SUMX(sales,sales[Units] * RELATED(products[Product_Price]))
Total_Profit = SUMX(sales,sales[Units] * (RELATED(products[Product_Price]) - RELATED(products[Product_Cost])))
Profit_Margin_% = DIVIDE([Total_Profit],[Total_Revenue],0)
Order_Count = DISTINCTCOUNT(sales[Sale_ID])
Highest_Revenue_ProductName = 
VAR ProductRevenue =
    SUMMARIZE (
        Products,
        Products[Product_Name],
        "TotalRevenue",
            CALCULATE (SUMX (Sales,Sales[Units] * RELATED(Products[Product_Price])))
    )
VAR TopProduct =
    TOPN (
        1,
        ProductRevenue,
        [TotalRevenue],
        DESC
    )
RETURN
    MAXX ( TopProduct, Products[Product_Name])
```

---

## 📊 Dashboards Included

### 1️⃣ Maven Toy Sales Analysis Dashboard (Executive View)

**Purpose:** High-level performance tracking for management

**Key KPIs:**

* Total Revenue: **$14.44M**
* Total Profit: **$4.01M**
* Total Units Sold: **1.09M**
* Profit Margin: **27.79%**
* Total Orders: **829K**

**Visuals & Insights:**

* Revenue trend by **Year / Quarter / Month**
* Revenue share by **Store Location** (Downtown, Commercial, Residential, Airport)
* Revenue by **Product Category**
* Geographic distribution of sales by **Store City (Map visual)**

**Business Insights:**

* Downtown stores contribute the **largest share of revenue (~57%)**
* Toys category is the **top revenue driver**
* Clear seasonal patterns visible in monthly revenue

<img width="1576" height="906" alt="image" src="https://github.com/user-attachments/assets/e2f4d6a4-7802-4e7e-806e-59fdce86b808" />

---

### 2️⃣ Category & Store Sales Analysis Dashboard (Detailed View)

**Purpose:** Deep-dive analysis for category managers and operations teams

**Key Metrics:**

* Total Products: **35**
* Highest Revenue Product: **Lego Bricks**
* Total Stores: **50**
* Sales per Store
* Inventory Turnover
* Average Inventory

**Visuals & Insights:**

* Revenue trends by **Product Category over time**
* Revenue trends by **Store Location over time**
* Product-level table with:

  * Revenue
  * Profit
  * Profit Margin
  * Order Count
  * Cost
* Store-level table with:

  * Orders
  * Units Sold
  * Average Order Value
  * Store Location

**Business Insights:**

* Lego Bricks is the **highest revenue-generating product**
* Certain stores show **high order volume but lower AOV**, indicating upsell opportunities
* Inventory turnover highlights **fast- vs slow-moving products**

<img width="1383" height="909" alt="image" src="https://github.com/user-attachments/assets/a5164fff-11e9-4f12-bf39-9a70d5acd6bf" />

---

## 🎛️ Interactivity & Filters

* Year slicer (2022, 2023)
* Product Category slicer
* Store Location slicer
* Cross-filtering enabled across all visuals

This allows users to perform **dynamic, self-service analysis**.

---

## 🛠 Tools & Technologies

* **Power BI Desktop**
* **DAX (Data Analysis Expressions)**
* **Data Modeling & Relationships**
* **Power BI Maps (Bing)**
* **Maven Analytics Dataset**

---

## 📈 Key Business Takeaways

* Focus inventory and promotions on **high-margin products**
* Expand or optimize **Downtown store operations**
* Improve performance of **low-revenue store locations**
* Use inventory turnover to **reduce holding costs**
* Leverage time trends for **seasonal planning**

---

## 📂 File Information

* `Maven_Toys_Sales_Analysis.pbix` – Power BI report file
* Dashboards include **Executive Summary** and **Detailed Analysis** views
