# 📊 Global Sales Analytics & Forecasting Dashboard using Power BI

## 🚀 Project Overview

This project presents an interactive Power BI dashboard developed to analyze global sales performance and forecast future business trends. The dashboard transforms raw sales data into meaningful insights by visualizing sales trends, product performance, customer demand, geographical distribution, and salesperson contributions.

The project also includes a forecasting module that predicts future sales and customer demand for the next three months using Power BI's built-in forecasting capabilities.

---

## 🎯 Business Objectives

* Monitor overall sales performance.
* Analyze monthly sales trends.
* Evaluate salesperson performance.
* Understand customer demand across product categories.
* Identify top-performing product categories.
* Compare sales performance across countries.
* Forecast future sales and customer demand.
* Support data-driven business decision making.

---

## 🛠️ Tools & Technologies Used

* Microsoft Power BI Desktop
* Power Query
* DAX (Data Analysis Expressions)
* Data Modeling
* Data Visualization
* Forecast Analytics

---

## 📂 Dataset Description

The dataset consists of sales transactions, product details, salesperson information, and geographical sales data.

### Table: Sales

| Column       | Description                               |
| ------------ | ----------------------------------------- |
| Amount       | Revenue generated from sales              |
| Boxes        | Number of units/boxes sold                |
| Customers    | Number of customers served                |
| Date         | Transaction date                          |
| Month        | Month of transaction                      |
| Year         | Year of transaction                       |
| Product      | Product sold                              |
| Sales Person | Sales representative responsible for sale |
| Geography    | Country/market location                   |

### Table: Products

| Column   | Description      |
| -------- | ---------------- |
| Product  | Product name     |
| Category | Product category |
| Size     | Product size     |

### Table: People

| Column       | Description                  |
| ------------ | ---------------------------- |
| Sales Person | Name of sales representative |
| Team         | Team assignment              |
| Picture      | Salesperson profile image    |

### Table: Locations

| Column          | Description             |
| --------------- | ----------------------- |
| Geo             | Country location        |
| Region          | Sales region            |
| Total Amount    | Total sales amount      |
| Total Boxes     | Total units sold        |
| Total Customers | Total customers served  |
| Amount Per Box  | Average revenue per box |

---

# 📈 Dashboard 1: Sales Performance Report

The Sales Performance Dashboard provides a complete overview of sales activities through KPI cards, trend analysis, product insights, and geographical comparisons.

---

## 🔹 KPI Metrics

### Total Sales

* Displays overall sales revenue generated.
* Total Sales Recorded: **5 Million**

### Total Boxes Sold

* Displays total product units sold.
* Total Units Sold: **310K**

---

## 🔹 Salesperson Performance Analysis

### Visualization Type

Table Visual

### Metrics Included

* Salesperson Image
* Salesperson Name
* Total Sales Amount
* Total Boxes Sold
* Amount Per Box

### Purpose

This visual helps identify high-performing sales representatives and compare their contribution to overall sales.

### Insight

The dashboard ranks salespersons according to total sales generated, allowing management to evaluate individual performance effectively.

---

## 🔹 Monthly Sales Trend Analysis

### Visualization Type

Line Chart

### Measures

* Month
* Sales Amount

### Purpose

Tracks monthly fluctuations in sales performance throughout the year.

### Key Insights

* Strong sales growth observed towards the end of the year.
* Highest sales recorded in **December**.
* Lower sales observed during mid-year and early autumn periods.
* Useful for identifying seasonality and sales patterns.

---

## 🔹 Customer Demand Across Product Categories

### Visualization Type

Column Chart

### Measures

* Product Category
* Total Customers

### Purpose

Shows customer demand distribution across different product categories.

### Key Insights

* **Bars** category has the highest customer demand.
* **Bites** category follows.
* **Beverages** category has comparatively lower demand.

This information can assist businesses in inventory planning and marketing strategy.

---

## 🔹 Product Category Distribution

### Visualization Type

Donut Chart

### Measures

* Product Category
* Total Boxes Sold

### Key Insights

| Category  | Units Sold | Contribution |
| --------- | ---------- | ------------ |
| Bars      | 161K       | 51.86%       |
| Bites     | 106K       | 34.30%       |
| Beverages | 43K        | 13.84%       |

### Business Value

The chart highlights product categories contributing the most to overall sales volume.

---

## 🔹 Global Sales Distribution

### Visualization Type

Bar Chart

### Measures

* Country
* Sales Amount

### Countries Included

* Canada
* Australia
* USA
* UK
* India
* New Zealand

### Purpose

Compares sales performance across different geographical markets.

### Insights

Sales are relatively well distributed across all countries, indicating a balanced global market presence.

---

# 🔮 Dashboard 2: Sales Trend and Forecasting

The forecasting dashboard predicts future business performance using historical sales and customer data.

---

## 🔹 Customer Demand Forecast

### Visualization Type

Forecast Line Chart

### Measures

* Total Customers
* Date Hierarchy

### Features

* Historical trend visualization
* Future demand prediction
* Confidence interval estimation

### Purpose

Helps businesses anticipate future customer demand and plan resources accordingly.

---

## 🔹 Sales Forecast

### Visualization Type

Forecast Line Chart

### Measures

* Total Sales Amount
* Date Hierarchy

### Forecast Configuration

* Forecast Horizon: 3 Months
* Confidence Interval: 95%

### Purpose

Predicts future sales performance based on historical trends.

### Business Benefits

* Better inventory planning
* Improved budgeting
* Strategic decision making
* Demand forecasting
---

# 📊 Key Business Insights

* Total revenue generated reached **5 Million**.
* More than **310K units** were sold.
* Product category **Bars** contributes the highest sales volume.
* Customer demand is strongest for Bars products.
* Sales show seasonal fluctuations throughout the year.
* December recorded the highest sales performance.
* Global sales are distributed across six countries.
* Forecasting predicts future trends and supports proactive business planning.
---

# 📁 Repository Structure

```text

Sales-Performance-Dashboard/
│
├── Dataset/          # Power BI semantic model and dataset files
├── Report/           # Report layout and visualization definitions
├── Screenshots/      # Dashboard screenshots
├── README.md         # Project documentation
├── .gitignore        # Git ignore configuration
└── Global-Sales-Analytics.pbip
```
---

# 🚀 Future Enhancements

* Profitability Analysis Dashboard
* Customer Segmentation
* Advanced Forecasting Models
* Interactive Drill-through Reports
* Real-time Data Integration

---

# 📌 Conclusion

This Power BI project demonstrates end-to-end business intelligence development, including data modeling, trend analysis, geographical analysis, product performance evaluation, and forecasting. The dashboard provides actionable insights that can help organizations improve operational efficiency and make informed business decisions.
