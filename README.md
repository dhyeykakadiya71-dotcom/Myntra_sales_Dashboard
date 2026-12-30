<div align="center">

# 🛍️ Myntra E-Commerce Sales & Product Analysis Dashboard
### *Interactive Business Intelligence Dashboard for E-Commerce Sales, Revenue and Product Performance Analysis*

<br/>

> *"Good decisions start with data you can actually see."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [📁 Project Structure](#-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [📸 Screenshots](#-screenshots)
- [📊 Part A: Sales Overview](#-part-a-sales-overview)
- [📦 Part B: Product Analysis](#-part-b-product-analysis)
- [🎥 Project Explanation Video](#-project-explanation-video)
- [🧰 Technology Stack](#-technology-stack)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [🚀 How to View the Project](#-how-to-view-the-project)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

This project is a **Power BI business intelligence dashboard** that analyses Myntra e-commerce sales and product data. It turns order and product records into two interactive report pages: **Sales Overview** and **Product Analysis**.

The dashboard helps you understand:

- Overall order volume and revenue
- How orders are spread across product categories
- How brands compare on orders and revenue
- How sales are distributed across Tier 1, Tier 2 and Tier 3 cities
- Inventory held in each size
- How many orders are shipped, cancelled, delivered or returned

You can click on visuals and use filters to focus on a particular brand, category or city tier, with no coding needed.

---

## 🎯 Problem Statement

> **Objective:** Bring sales, product and order status information into one interactive dashboard so that business performance is easy to monitor.

An e-commerce business handles a large number of orders across many brands, categories and cities. Reading this information as raw rows makes it hard to answer everyday questions.

| 📂 Area | ❓ Why it needs monitoring |
|---|---|
| Sales and revenue | To know how the business is performing overall and over time |
| Brand performance | To compare which brands bring in more orders and revenue |
| Product categories | To see what customers order most |
| City tiers | To understand where demand comes from |
| Inventory | To check how stock is spread across sizes |
| Order statuses | To keep track of cancellations and returns alongside deliveries |

A centralised Power BI dashboard organises these areas into charts, cards and tables, so patterns can be compared in one place.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🖱️ **Interactive Dashboard** | Two report pages with page navigation buttons |
| 📊 **Sales Performance Monitoring** | Total Orders card and a quantity trend chart |
| 💰 **Revenue Analysis** | Total Revenue card, revenue trend and revenue by brand and city tier |
| 🏷️ **Brand Performance Comparison** | Brands ranked by orders and by revenue |
| 🗂️ **Category-wise Order Analysis** | Top categories by order count |
| 🏙️ **City Tier Analysis** | Orders and revenue split across three city tiers |
| 🧩 **Product Distribution** | Total product count and order share of top categories |
| 📏 **Size-wise Inventory Analysis** | Inventory units for XS, S, M, L and XL |
| 🚚 **Product Status Monitoring** | Shipped, Cancelled, Delivered and Returned orders |
| 🔎 **Detailed Product Information** | Product-level table with orders and revenue |
| 🎛️ **Slicers and Filters** | Brand, Category and City Tier slicers on Sales Overview |
| 🎨 **Data Visualization** | Cards, donut, column, bar and area charts, and a table |

---

## 📁 Project Structure

```
📦 Myntra_sales_Dashboard/
│
├── 📂 Project_Overview/            ← Project overview material
│
├── 📂 assets/                      ← Images used in the documentation
│   ├── 🖼️ Sales_overview_page.png
│   └── 🖼️ Product_analysis_page.png
│
├── 📂 dataset/                     ← Data files for the project
│
├── 📊 Myntra_dashboard.pbix        ← Power BI report
│
└── 📄 README.md                    ← Project documentation
```

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[Data Source] --> B[Data Model in Power BI]
    B --> C[DAX Measures]
    C --> D[Power BI Visualizations]
    D --> E[Interactive Dashboard]
    E --> F[Business Insights]
```

The data model includes these tables:

| Table | Role in the report |
|---|---|
| `myntra_orders_master` | Main source for orders, products, brands, categories, city tiers and statuses |
| `Inventory_Unpivot` | Size and inventory values for the inventory chart |
| `Brand_Group` | Brand labels for the revenue chart |
| `DimDate` | Date hierarchy for the trend charts |
| `MeasuresTable` | Holds the DAX measures |
| `myntra_product_catalog` | Product catalog table in the model |
| `myntra_web_catalog` | Web catalog table in the model |

**Measures used in visuals:** `Total Orders`, `Total Revenue`, `Revenue Display`, `Revenue Cr`, `Revenue Rs`, `Orders Count`, `Total Products`

---

## 📸 Screenshots

### 1. Sales Overview

![Sales Overview page showing KPI cards, trends, category, brand and city tier charts](Project_Overview/Sales_overview_page.png)

*Orders and revenue at a glance, with Brand, Category and City Tier slicers.*

### 2. Product Analysis

![Product Analysis page showing product distribution, inventory, brand revenue, product table and order status](Project_overview/Product_analysis_page.png)

*Product distribution, inventory, revenue comparison and order status.*

---

## 📊 Part A: Sales Overview

### 🔢 1. KPI Cards

| KPI | Value | What it shows |
|---|---|---|
| 🛒 **Total Orders** | 180,000 | Overall order count |
| 💰 **Total Revenue** | ₹29.75 Cr | Overall revenue |

### 📈 2. Order and Revenue Trends

| Visual | Type | Purpose |
|---|---|---|
| Total Orders Trend | Area chart | Shows the **sum of quantity** by month and day |
| Total Revenue Trend | Area chart | Shows total revenue by month |

These charts help you spot rises and dips over time.

### 🗂️ 3. Orders by Category

A column chart of the **top 6 categories** by orders. It makes popular categories easy to compare.

### 🏷️ 4. Orders by Brand

A horizontal bar chart of the **top 7 brands**, ranked from highest to lowest.

### 🏙️ 5. Orders by City Tier

A donut chart showing how orders are divided between Tier 1, Tier 2 and Tier 3 cities.

### 🎛️ 6. Interactive Filters

| Slicer | Use it to |
|---|---|
| **Brand** | Study one brand or compare a selected group |
| **Category** | Focus on particular product categories |
| **City Tier** | Compare customer demand between tiers |

Selecting a value updates the related visuals on the page.

---

## 📦 Part B: Product Analysis

### 🧩 1. Product Distribution

A card shows **2,500 total products**. The donut chart beside it shows **order counts** for the top 5 categories, so its values are orders and not numbers of products.

### 📏 2. Size-wise Inventory

A column chart of inventory units by size. It helps identify sizes with higher or lower stock.

### 💰 3. Brand Performance (Revenue)

A horizontal bar chart comparing brand revenue in ₹ crore. The `Others` group is filtered out.

### 🏙️ 4. City Tier Analysis (Revenue)

A column chart comparing revenue in ₹ crore across the three city tiers.

### 🔎 5. Product Details Table

| Column | Meaning |
|---|---|
| Product Name | Name of the product |
| Brand Name | Brand of the product |
| Category | Product category |
| Orders Count | Number of orders |
| Revenue Rs | Revenue in rupees |

The table is sorted by category and can be scrolled to look up individual products.

### 🚚 6. Product Status Distribution

A donut chart of orders that are **Shipped, Cancelled, Delivered or Returned**. It is limited to the **top 10 categories** by orders, so its total (150K) is lower than the overall 180K.

---

## 🎥 Project Explanation Video

This video contains my presentation and explanation of the Myntra dashboard project. It opens in Google Drive.

<div align="center">

[![Watch the project explanation](https://img.shields.io/badge/▶_Watch-Project_Explanation_Video-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/12dbr7EUBRE3B_WE8Ps9MVKzGOzMjlLy7/view?usp=sharing)

</div>

---

## 🧰 Technology Stack

| Tool | Purpose |
|---|---|
| 📊 **Microsoft Power BI** | Dashboard development and visualization |
| 🧮 **DAX** | Measures for orders, revenue and product counts |
| 🔗 **Power BI Data Model** | Organises the tables and date hierarchy used by the report |

---

## 📈 Results & Insights

*Values are taken from the unfiltered dashboard view. K means thousand.*

**Sales and city tiers**

| City Tier | Orders | Revenue |
|---|---|---|
| Tier 2 | 90K | ₹14.82 Cr |
| Tier 1 | 67K | ₹11.17 Cr |
| Tier 3 | 23K | ₹3.76 Cr |

Tier 2 cities lead in both orders and revenue.

**Leading brands**

| Rank | By Orders | By Revenue |
|---|---|---|
| 1 | Nike (19.6K) | Nike (₹3.34 Cr) |
| 2 | HRX (18.9K) | HRX (₹3.13 Cr) |
| 3 | Zara (18.3K) | US Polo (₹3.12 Cr) |

**Popular categories:** Kids Wear (23.9K orders) and School Shoes (21.8K) are ahead of Face Wash (15.9K), Lipstick (14.0K), Jeans (13.2K) and Perfume (13.1K).

**Inventory by size**

| Size | M | L | S | XS | XL |
|---|---|---|---|---|---|
| Units | 497K | 377K | 372K | 250K | 249K |

**Order status (top 10 categories):** Shipped 38K, Cancelled 38K, Delivered 37K and Returned 37K. The four statuses are almost evenly split.

---

## 🏆 Advantages

| Advantage | Detail |
|---|---|
| 🗃️ **Centralized Data Visualization** | Sales, product and status information in one report |
| ⚡ **Easy Performance Monitoring** | KPI cards give a quick summary |
| 🖱️ **Interactive Data Exploration** | Slicers and clickable visuals narrow the view |
| 💡 **Better Business Understanding** | Connects categories, brands and city tiers |
| 🔎 **Product-Level Analysis** | Table lists orders and revenue for each product |
| 🏷️ **Brand Comparison** | Brands ranked by orders and revenue |
| 📏 **Inventory Monitoring** | Stock levels compared across sizes |
| 🎨 **Clear Visual Representation** | Consistent layout with labelled charts |

---

## 🚀 How to View the Project

1. Download the repository as a ZIP, or clone it:
   ```bash
   git clone https://github.com/dhyeykakadiya71-dotcom/Myntra_sales_Dashboard.git
   ```
2. Locate `Myntra_dashboard.pbix` in the main folder.
3. Open it with **Microsoft Power BI Desktop**.
4. Move between **Sales Overview** and **Product Analysis** using the side navigation or page tabs. In Power BI Desktop, use `Ctrl + Click` on navigation buttons.
5. Explore the data with the slicers and visuals.

---

## 👤 Author

<div align="center">

### Dhyey Kakadiya

[![GitHub](https://img.shields.io/badge/GitHub-dhyeykakadiya71--dotcom-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dhyeykakadiya71-dotcom)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dhyey_Kakadiya-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhyey-kakadiya-a892a1454)

</div>

---

## 🙏 Acknowledgements

- 📊 [Microsoft Power BI](https://powerbi.microsoft.com/): the platform used to build this dashboard
- 📚 [Power BI Documentation](https://learn.microsoft.com/power-bi/): reference for Power BI features
- 🧮 [DAX Reference](https://learn.microsoft.com/dax/): reference for DAX functions

---

<div align="center">

*Thank you for exploring this project!* ⭐

</div>
