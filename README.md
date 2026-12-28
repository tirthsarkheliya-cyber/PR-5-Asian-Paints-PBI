[README.md](https://github.com/user-attachments/files/36908503/README.md)
<p align="center"><img src="images/logo.svg" alt="Asian Paints dashboard logo" width="560"></p>

<h1 align="center">🎨 Asian Paints</h1>

<p align="center">
  <a href="https://drive.google.com/file/d/1oAxXKQjCW2qlN6PIaSKWr6CfIAhOGQb8/view?usp=sharing"><img src="https://img.shields.io/badge/🎥_Video_Recording-Watch_Now-E4002B?style=for-the-badge&logo=googledrive&logoColor=white" alt="Watch the video recording"></a>
</p>

<p align="center">🎬 <b>Video Recording:</b> <a href="https://drive.google.com/file/d/1oAxXKQjCW2qlN6PIaSKWr6CfIAhOGQb8/view?usp=sharing">▶️ Click here to watch the dashboard walkthrough</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-0072CE" alt="DAX">
  <img src="https://img.shields.io/badge/Data_Modeling-00A651" alt="Data Modeling">
</p>

---

## 📌 Problem Statement

A paint business handles hundreds of products, thousands of dealers and many regions. When sales, targets, inventory and dealer visits sit in separate tables, it is hard to see where revenue and profit come from, which areas miss targets and which products or dealers need attention.

## 🎯 Objectives

- 📈 Track revenue, profit, profit margin and orders.
- 🥅 Compare actual revenue with targets.
- 🗺️ Analyse performance by region, state and city.
- 🪣 Find top products and categories, and check inventory turnover.
- 🤝 Measure dealer revenue, dealer type and dealer visits.
- 🔮 Study monthly, year-to-date and forecast trends.

## 🛠️ Tech Stack

| Tool | Use |
|---|---|
| 📊 Power BI Desktop | Report design and interactive visuals |
| 🧮 DAX | Measures and calculated columns |
| 🧩 Data Model | Fact and dimension tables with relationships |
| 📁 `Asian_Paints.pbix` | Project file |

## 🔄 Program Flow

```mermaid
flowchart TD
    A[📥 Load data] --> B[🧹 Prepare tables]
    B --> C[🧩 Build relationships]
    C --> D[🧮 Create DAX measures]
    D --> E[📊 Design 5 report pages]
    E --> F[🎛️ Filter with slicers]
    F --> G[💡 Read insights and decide]
```

## 🗃️ Data Model

- **Fact tables:** FactSales, FactTargets, FactInventory, FactDealerVisits
- **Dimension tables:** DimDate, DimProduct, DimRegion, DimDealer, DimCustomer
- **Cost table:** ProductCostMaster

## 🌟 Key Highlights (Jan 2022 – Dec 2025, no filters)

| 💰 Revenue | 📈 Profit | 📊 Margin | 🧾 Orders | 🏪 Dealers | 🪣 Products |
|---|---|---|---|---|---|
| ₹701.7 Cr | ₹228.0 Cr | 32.5% | 3,00,000 | 5,000 | 500 |

## 🖼️ Output Images

### 1️⃣ Executive Overview
![Executive Overview](images/1_executive_overview.png)

### 2️⃣ Regional Performance
![Regional Performance](images/2_regional_performance.png)

### 3️⃣ Product Analytics
![Product Analytics](images/3_product_analytics.png)

### 4️⃣ Dealer Performance
![Dealer Performance](images/4_dealer_performance.png)

### 5️⃣ Trends & Executive Summary
![Trends and Executive Summary](images/5_trends_summary.png)

> ℹ️ These images are summary charts recreated from the data in the `.pbix` file, not screenshots of the report.

## 🚀 How to Run

1. 📥 Download or clone this repository.
2. 💻 Open `Asian_Paints.pbix` in Power BI Desktop.
3. 🎛️ Use the region and date slicers to explore.

## 👤 Author

**Tirth**

---

<p align="center">⭐ If you like this project, give it a star!</p>
