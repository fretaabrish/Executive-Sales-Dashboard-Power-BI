# Executive-Sales-Dashboard-Power-BI

<p align="center">
  <img src="Executive-Sales-Dashboard-Power-BI-Screenshot.png" alt="Executive-Sales-Dashboard-Power-BI-Screenshot" width="80%" />
</p>  

---

## 📌 Project Overview

The **Executive Sales Dashboard** is an interactive Power BI report designed to provide leadership with a comprehensive, high-level view of business performance across revenue, profit, orders, product performance, and return trends.

This dashboard transforms raw transactional sales data into executive-ready insights, enabling faster, data-driven decision-making and performance monitoring.

---

## 🎯 Business Objectives

This dashboard helps answer key executive questions:

- What is the total revenue, profit, and order volume?
- How is revenue trending over time?
- Which product categories drive the most orders?
- Which products generate the most revenue?
- Which products have the highest return rates?
- Where should the business focus to improve profitability?

---

## 📈 Executive KPIs

The dashboard provides instant visibility into key performance indicators:

- **Total Revenue:** $24.9M  
- **Total Profit:** $10.5M  
- **Total Orders:** 25.2K  
- **Return Rate:** 2.2%

---

## 📊 Dashboard Features

### Revenue Trend Analysis
- Monthly revenue trend visualization
- Growth trajectory and trendline forecasting
- Interactive date filtering

### Orders by Category
- Accessories
- Bikes
- Clothing

### Product Performance Analysis
- Total Orders by Product
- Revenue by Product
- Return Rate by Product

### Return Insights
- Most ordered product types
- Most returned product types

---

## 🧠 Data Model Architecture

The dashboard is built using a **star schema data model**, ensuring scalability, performance, and analytical flexibility.

### Data Model Diagram

<p align="center">
  <img src="Data Model for Sales-data-MS-Power-BI-Screenshot.png" alt="Data Model for Sales-data-MS-Power-BI-Screenshot" width="80%" />
</p>  


---

### Fact Tables

**Sales Data**
- OrderNumber
- OrderDate
- CustomerKey
- ProductKey
- OrderQuantity
- Retail Price

**Returns Data**
- ProductKey
- ReturnDate
- ReturnQuantity
- TerritoryKey

---

### Dimension Tables

**Customer Lookup**
- CustomerKey
- Full Name
- Birth Date
- Education Level
- Annual Income

**Product Lookup**
- ProductKey
- Product Name
- Product Cost
- Product Price
- Product Subcategory

**Product Subcategory**
- Subcategory Name

**Product Category**
- Category Name

**Calendar Lookup**
- Date
- Month
- Year
- Day of Week

**Territory Lookup**
- Region
- Country
- Continent

---

### Supporting Tables

**Measure Table**
- Contains centralized DAX measures

**Metric Selection Table**
- Used for dynamic metric switching

---

### Data Model Design Benefits

- Optimized query performance
- Clear separation of facts and dimensions
- Scalable for large datasets
- Supports complex business analysis
- Enables efficient DAX calculations

---

## 🛠 Tools & Technologies Used

- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling (Star Schema)
- Excel / CSV Data Sources

---

## 🧮 Key DAX Measures

```DAX
Total Revenue = SUM(Sales Data[Retail Price])

Total Orders = COUNT(Sales Data[OrderNumber])

Total Returns = SUM(Returns Data[ReturnQuantity])

Return Rate =
DIVIDE(
    [Total Returns],
    [Total Orders]
)
