# E-Commerce Sales Dashboard (Power BI)

An interactive Power BI report analysing one year of e-commerce sales (2023): revenue, orders, products, regions and order cancellations.

> **Learning project.** The main goal of this project was to **learn the basics of Power BI**: Power Query, data modelling, DAX measures and report design. I built this dashboard by following a Power BI tutorial on YouTube, then reviewed and improved it on my own (see [My improvements](#my-improvements)). The dataset is **synthetic** (simulated data), so the results are an analysis exercise, not real market conclusions.

---

## 🖼️ Dashboard

### Page 1: Sales Overview
![Sales Overview](images/sales_overview.png)

### Page 2: Cancelled Orders Analysis
![Cancelled Orders Analysis](images/cancelled_orders.png)

---

## 📁 Dataset

| | |
|---|---|
| **Source** | Synthetic dataset provided in a Power BI tutorial |
| **Period** | January to December 2023 |
| **Size** | 500 orders, 1,043 order lines |
| **Content** | 8 customers, 8 products (2 categories), 4 regions, 4 order statuses |

Each row is one product line of an order: order ID, date, customer, product, category, region, quantity, unit price, total price and status (Delivered, Shipped, Pending, Cancelled).

---

## What I did

### 1. Data preparation (Power Query)

- Imported the CSV file and checked data types.
- Split the flat file into a **star schema**: one fact table and three dimension tables.

### 2. Data model

```
            Customers
                │
Products ── Sales (fact) ── Regions
```

- `Sales`: one row per order line (fact table)
- `Customers`, `Products`, `Regions`: dimension tables
- One-to-many relationships from each dimension to `Sales`

### 3. DAX measures

| Measure | Formula |
|---|---|
| Total Sales | `SUM(Sales[TotalPrice])` |
| Net Sales | `CALCULATE([Total Sales], Sales[OrderStatus] <> "Cancelled")` |
| Total Orders | `DISTINCTCOUNT(Sales[OrderID])` |
| Quantity Sold | `SUM(Sales[Quantity])` |
| Average Order Value | `DIVIDE([Total Sales], [Total Orders])` |
| Cancelled Orders | `CALCULATE(DISTINCTCOUNT(Sales[OrderID]), Sales[OrderStatus] = "Cancelled")` |
| Cancelled Sales Amount | `CALCULATE(SUM(Sales[TotalPrice]), Sales[OrderStatus] = "Cancelled")` |
| Cancellation Rate | `DIVIDE([Cancelled Orders], [Total Orders])` |

### 4. Report (2 pages)

- **Sales Overview**: KPI cards, monthly revenue trend, revenue by region and by product category, detailed order table.
- **Cancelled Orders Analysis**: cancellation KPIs, cancellations over time, cancellation rate by region, cancelled sales by category and by product.
- Interactive filters: region, order status and date range.

---

## Key Insights

- **Net sales: €1.85M** from 500 orders (3,109 units sold).
- **High cancellation rate: 24.6%** of orders (123 orders) were cancelled, representing **€550K** of lost revenue (23% of total sales).
- **East** has the highest cancellation rate (**28.8%**) and the lowest net sales. **North** has the lowest cancellation rate (**18.6%**).
- **West** generates the highest net sales (€495K), closely followed by South (€481K).
- **Electronics** represent **61%** of net sales. This category also has more products (5 vs 3).
- Best month: **June** (€196K net sales). Weakest month: **November** (€108K).

---

## My improvements

After following the tutorial, I reviewed the report and made these changes myself:

- **Added a `Net Sales` measure**: the original revenue KPI included cancelled orders, which overstated revenue by 23%.
- **Fixed chart titles** that did not match the data shown, and replaced a chart that repeated page 1 with a **cancelled sales by category** view.
- **Translated the whole report into English**: tables, columns, measures, titles and axes.
- Improved readability: axis titles, legend and colours.

---

## Next Steps

- Create a dedicated **date table** in DAX instead of Power BI's automatic date hierarchy.
- Apply the same skills to a **real-world dataset** in an end-to-end project: Python (data cleaning), SQL (analysis) and Power BI (dashboard).

---

## Repository structure

```
powerbi-ecommerce-analysis/
├── ecommerce_sales_dashboard.pdf 
├── ecommerce_sales_dashboard.pbix   # Power BI report
├── data/
│   └── sales_data.csv               # Dataset
├── images/
│   ├── sales_overview.png
│   └── cancelled_orders.png
└── README.md
```

**To view the report:** open the [PDF export](ecommerce_sales_dashboard.pdf) directly on GitHub, or download the `.pbix` file and open it with [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) 

---

## Tools

Power BI Desktop · Power Query · DAX · Data modelling (star schema)

---

👤 **Arnold Tegoumtsop Piata**: [GitHub profile](https://github.com/arnoldpiata67-stack) · [arnoldpiata67@gmail.com](mailto:arnoldpiata67@gmail.com)






