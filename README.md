# 📊 Amazon Sales Performance Analysis | Microsoft Excel

An Excel-based sales analysis project that explores order-level Amazon sales data and presents business-focused insights through summary sheets and a dashboard.

## 🎯 Project Objective

Analyze sales performance across product categories, products, customer locations, payment methods, order statuses, and customers. The goal is to turn raw order data into clear summaries that can support business decisions.

## 📁 Repository Contents

| File | Description |
|---|---|
| `Amazon_Sales__Analysis_Final.xlsx` | Main Excel workbook containing the dashboard, raw and cleaned data, and analysis summary sheets |
| `amazon_sales_raw.csv` | Source dataset |
| `amazon_sales_cleaned.csv` | Cleaned dataset with additional analysis fields |
| `Dashboard_Top.png` | Upper section of the dashboard |
| `Dashboard_bottom.png` | Lower section of the dashboard |

## 📌 Dataset Overview

The supplied source dataset contains **250 order records** and **11 original columns**.

**Original fields:** Order ID, Date, Product, Category, Price, Quantity, Total Sales, Customer Name, Customer Location, Payment Method, and Status.

The cleaned dataset contains **14 columns**. In addition to the original fields, it includes:
- `Month`
- `Day of Week`
- `Order Status Flag`

The order dates in the dataset range from **February 2, 2025 to April 2, 2025**.

## 🛠️ Tools and Excel Skills

- Microsoft Excel
- Data cleaning and date formatting
- Excel formulas
- Summary and analysis worksheets
- KPI reporting
- Dashboard design and data visualization

## 🔎 Analysis Areas

The workbook includes separate analysis sheets for:

1. **Category Summary** — sales, order count, and average order value by category.
2. **Product Summary** — product-level sales performance.
3. **City Summary** — sales by customer location.
4. **Payment Summary** — order count, sales, and order share by payment method.
5. **Status Summary** — order count, sales, and order share by order status.
6. **Top Customers** — customers ranked by total spending.
7. **Dashboard** — key performance indicators and visual summaries.

## 📈 Dashboard Preview

### Dashboard — Top Section

![Amazon Sales Dashboard - Top](Dashboard_Top.png)

### Dashboard — Bottom Section

![Amazon Sales Dashboard - Bottom](Dashboard_bottom.png)

## 💡 Dataset Highlights

The following figures are calculated from the included cleaned CSV file:

| Metric | Result |
|---|---:|
| Total orders | 250 |
| Total sales | 243,845 |
| Average order value | 975.38 |
| Total quantity | 714 |
| Unique products | 10 |
| Unique customers | 10 |

### Observations

- **Electronics** is the highest-sales category in the dataset, with sales of **129,950**.
- **Home Appliances** is the second-highest category, with sales of **105,000**.
- **Refrigerator** is the top product by sales, generating **78,000**.
- **PayPal** is the most frequently used payment method, with **60 orders**.
- The order-status values in the supplied data are **Completed (88)**, **Pending (85)**, and **Cancelled (77)**.

*These are descriptive results from this dataset and should not be interpreted as trends for all Amazon sales.*

## 🔄 Project Workflow

1. Load and review the raw sales data.
2. Clean and prepare the data in Excel.
3. Add derived date and order-status fields.
4. Build category, product, location, payment, status, and customer summaries.
5. Create KPI reporting and dashboard visualizations.
6. Review the results to identify key sales patterns.

## 🚀 Skills Demonstrated

- Data preparation and cleaning
- Exploratory sales analysis
- Excel formulas and summary reporting
- KPI analysis
- Data visualization and dashboard development
- Communicating business observations from data

## 👨‍💻 Author

**Samarth Amale**  
B.Tech — Data Science  
Aspiring Data Analyst

- GitHub: [samarthamle](https://github.com/samarthamle)
- LinkedIn: [Samarth Amale](https://www.linkedin.com/in/samarth-amale-744a7325a/)

---

If you find this project useful, feel free to ⭐ the repository.
