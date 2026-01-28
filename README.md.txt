# 📦 Supply Chain Performance & Profitability Analysis Dashboard

![Dashboard Preview](images/dashboard_main.jpg)

---

## 📌 Project Overview

This project focuses on building an **Executive-Level Supply Chain Dashboard** to transform complex logistics and operational data into actionable business insights.

The dashboard provides an end-to-end view of:

- Shipment performance across plants  
- Warehouse throughput and operational efficiency  
- Freight cost structure and profitability drivers  
- Carrier-level contribution to logistics spending  

The goal is to support data-driven decision-making for improving supply chain efficiency and maximizing company profitability.

---

## 🎯 Business Objectives

✔ Monitor logistics KPIs in real-time  
✔ Identify high-cost shipment routes and carriers  
✔ Evaluate warehouse workload distribution  
✔ Measure net profitability after logistics and operational expenses  

---

## 🛠️ Tools & Technologies

| Category | Tools Used |
|---------|------------|
| BI Platform | Microsoft Power BI Desktop |
| Data Transformation | Power Query (M Language) |
| Data Modeling | Star Schema Design |
| Measures & KPIs | DAX (Advanced Expressions) |
| Reporting Style | Executive KPI Dashboard Layout |

---

## 🏗️ Technical Implementation

### 1. Data Engineering & Preparation

- Performed data cleaning, type validation, and missing value handling  
- Implemented temporal data distribution to enable realistic monthly trend analysis  
- Ensured dataset integrity for accurate KPI reporting  

---

### 2. Data Modeling Approach

- Designed a scalable **Star Schema** model for optimized performance  
- Built a custom **Composite Key (Key_Link)** combining:

  - Carrier  
  - Origin Port  
  - Destination Port  

This key enabled accurate freight rate mapping between fact and dimension tables.

---

### 3. Advanced DAX Calculations

Key measures developed include:

- **Dynamic Freight Cost Calculation**  
  Using `SUMX` + `RELATED` for variable shipment cost estimation  

- **Clean KPI Display**  
  Implemented `COALESCE` to handle null values professionally  

- **Profitability Logic**  
  Net Estimated Profit calculated by integrating:

  - Revenue  
  - Freight Cost  
  - Operational & Warehouse Expenses  

---

## 📊 Dashboard Key Insights

### Executive Summary KPIs

- Total Shipment Volume  
- Total Logistics Spending  
- Net Estimated Profit  

### Operational Efficiency

- Warehouse Throughput by Plant  
- Distribution workload comparison across locations  

### Carrier Performance Analysis

- Interactive carrier filtering  
- Cost contribution evaluation by logistics partner  

---

## 📂 Repository Structure

```text
├── data/                       # Raw & Cleaned Dataset
├── docs/                       # PDF Export & Documentation
├── images/                     # Dashboard Screenshots & Model View
└── Supply_Chain_Analysis.pbix   # Main Power BI Dashboard File

