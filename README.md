# 📊 Business Sales Overview Dashboard (Power BI)

An interactive **Power BI dashboard** designed to analyze sales performance, customer distribution, and operational metrics to support data-driven business decisions.

!["dashbord"](p1.png)
---

## 📌 Project Overview

This project focuses on transforming raw sales data into meaningful insights through **data modeling, DAX measures, and visualization techniques**.

The dashboard provides a clear view of:
- Revenue performance  
- Customer behavior  
- Order status  
- Sales trends over time  

---

## 📂 Data Model
!["Data Modling"](p2.png)
The project follows a **star schema model**:

- **Fact Table:**
  - `Fact Sales` (orders, revenue, quantities)

- **Dimension Tables:**
  - `Dim Product`
  - `Dim Customer / Territory`
  - `Dim Date`
  - `Dim Status`
  - `Dim Ship Method`

- **Measures (DAX):**
  - Net Sales  
  - Total Revenue  
  - Tax Amount  
  - Shipping Cost  

---

## 📊 Dashboard Features

### 🔷 Key Metrics (KPIs)
- Total Customers  
- Total Orders  
- Total Revenue  
- Total Tax Collected  
- Shipping Cost  
- Net Sales  

---

### 📈 Visual Insights

- **Revenue Contribution by Product Category**  
  → Identifies top-performing product categories  

- **Order Status Overview**  
  → Tracks order pipeline (Approved, Shipped, Cancelled, etc.)  

- **Customer Distribution by Product Category**  
  → Shows customer engagement across categories  

- **Customer Distribution by Region**  
  → Highlights geographic performance  

- **Sales Trend Over Time**  
  → Analyzes sales growth and seasonal patterns  

---

## 🛠 Tools & Technologies

- Power BI  
- DAX (Data Analysis Expressions)  
- Data Modeling (Star Schema)  
- Data Visualization  

---

## 🎯 Business Insights

- Bikes category generates the highest revenue  
- Certain regions (e.g., Canada, Northwest) have the most customers  
- Sales show strong growth trends over time  
- Order status tracking helps identify operational bottlenecks  

---

## 🚀 How to Use

1. Open the `.pbix` file in **Power BI Desktop**  
2. Explore dashboard using filters and slicers  
3. Analyze KPIs and trends interactively  

---

## 📌 Key Learning Outcomes

- Building a **star schema data model**  
- Writing **DAX measures** for business KPIs  
- Designing **interactive dashboards**  
- Translating data into **business insights**  

---

## 👨‍💻 Author

**Moaz Asharf**  
Data Analyst | Power BI Developer  

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share your feedback!
