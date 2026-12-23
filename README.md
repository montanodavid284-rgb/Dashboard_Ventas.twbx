# 📊 Sales Dashboard - Tableau

Interactive sales & rentals dashboard built in **Tableau Desktop** for a Colombian real estate business.

![Dashboard Preview](dashboard-preview.png)

## 📈 Overview

This dashboard analyzes sales and rental performance across multiple Colombian cities, helping to identify top-performing locations and revenue trends.

**Key Metrics:**
- **Total Sales:** $44,580,000
- **Top City by Sales:** Cali
- **Coverage:** Sales & Rentals across Colombia

## ✨ Features

- **Total Sales KPI:** Overall revenue at a glance
- **Sales by City:** Breakdown showing Cali leading in sales
- **Sales vs Rentals:** Comparison of transaction types
- **Interactive Filters:** Filter by city, property type, and transaction type
- **Property Details:** Drill down into individual properties

## 🗂️ Data Model

Built with Tableau Desktop using relationships between 3 tables:

| Table | Description |
| :--- | :--- |
| **Sales** | Sales & rental transactions, amounts, dates |
| **Properties** | Property details, ID, type, city |
| **Cities** | City reference table |

**Relationships:**
`Sales` → `Properties` → `Cities`

## 🛠️ Tech Stack

- **Tableau Desktop** - Dashboard & Visualization
- **Tableau Relationships** - Data Modeling
- **Calculated Fields** - KPIs and Aggregations

## 🚀 How to Open

1. Download `Dashboard_Ventas.twb`
2. Open it with **Tableau Desktop** (or Tableau Public)
3. If asked, reconnect the data source (Excel / CSV files)
4. Interact with filters and explore the dashboard

> **Note:** `.twb` file requires the original data source to display data. For a quick preview, check the screenshot above.

## 💡 Key Insights

- **Cali** is the top-performing city in total sales
- Sales are concentrated in major cities: Cali, Barranquilla, Bogotá, Medellín
- Clear performance gap between top cities and smaller markets

## 👤 Author

**Gabriel Montaño** - Data Analyst | Barranquilla, Colombia

- GitHub: [@montanodavid284-rgb](https://github.com/montanodavid284-rgb)
