# 🚚 Delhivery Logistics Performance & Delivery Efficiency Analysis

## 📌 Project Overview
This project analyzes logistics and delivery performance using Power BI. The dashboard provides insights into delivery efficiency, delay patterns, and route performance, helping identify areas for optimization in supply chain operations.

---

## 🎯 Objectives
- Analyze delivery performance and efficiency
- Identify delay patterns and contributing factors
- Compare route types (FTL vs Carting)
- Visualize logistics operations interactively
- Enable data-driven decision making

---

## 📊 Dataset
- Source: Kaggle (Delhivery Logistics Dataset)
- Type: CSV
- Granularity: Trip-level data

### Key Columns:
- `trip_uuid` – Unique trip ID
- `source_name`, `destination_name`
- `trip_creation_time`
- `actual_time`, `osrm_time`
- `actual_distance_to_destination`
- `route_type`

---

## 🧹 Data Cleaning & Transformation
- Removed null and inconsistent values
- Converted data types (Date, Numeric)
- Created calculated fields:
  - **Delay = actual_time - osrm_time**
  - **Delay Status (On Time / Delayed)**
  - **Speed**
  - **Trip Duration**
- Created bins for delay distribution

---

## 📐 Key Metrics (DAX)
- **Total Trips**
- **Average Delay**
- **On-Time %**
- **Total Distance**
- **Average Speed**
- **Max Delay**

---

## 📊 Dashboard Pages

---

### 📄 1. Overview Dashboard

![Overview Dashboard](./screenshot1.png)

#### Features:
- KPI Cards:
  - Total Trips
  - Avg Delay
  - On-Time %
  - Total Distance
- Line Chart → Trip trends over time
- Bar Chart → Avg Delay by route type
- Pie Chart → On-Time vs Delayed
- Map → Trips by source location
- Slicers:
  - Route Type
  - Source & Destination
  - Date

---

### 📄 2. Delay Analysis Dashboard

![Delay Analysis Dashboard](./screenshot2.png)

#### Features:
- KPI Cards:
  - Avg Delay
  - Max Delay
  - On-Time %
- Bar Chart → Delay by trip
- Bar Chart → Avg Delay by source
- Scatter Plot → Distance vs Delay
- Line Chart → Delay trend over time
- Interactive slicers for filtering

---

## 🎨 Dashboard Design
- Theme inspired by **Delhivery branding**
  - 🔴 Red (#E31E24)
  - ⚫ Dark background
  - ⚪ White text
- Consistent layout across pages
- Interactive slicers and filters
- Clean and professional UI

---

## 🔍 Key Insights
- Majority of deliveries fall within moderate delay ranges
- Certain routes consistently show higher delays
- Distance impacts delay variability
- Route type influences delivery performance
- Peak time periods show higher delivery activity

---

## 🧠 Conclusion
The dashboard effectively transforms raw logistics data into actionable insights. It helps identify inefficiencies, optimize routes, and improve delivery performance using visual analytics.

---

## 🚀 Future Scope
- Real-time data integration
- Predictive delay forecasting
- Machine learning for route optimization
- Advanced supply chain analytics

---

## 🛠️ Tools & Technologies
- Power BI
- DAX (Data Analysis Expressions)
- CSV Dataset (Kaggle)

---

## 📁 Project Files
- `Delhivery Logistics Performance & Delivery Efficiency Analysis.pbix`
- `delhivery_data.csv`
- `README.md`

---

## 👨‍💻 Author
- Swasti Suman

---
