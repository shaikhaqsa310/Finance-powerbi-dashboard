# Finance Report Dashboard (Power BI)

An interactive two-page Power BI dashboard analyzing **2023 financial sales, profitability, branch/product performance, and customer demographics** across India.

## 📌 Key Performance Indicators (KPIs)

| Metric | Value |
| :--- | :--- |
| **Total Sales** | ₹202K |
| **Total Profit** | ₹81K |
| **Total Cost** | ₹121K |
| **Profit Margin** | 40% |
| **Total Customers** | 30 |
| **Total Transactions** | 60 |
| **Avg Revenue / Customer** | ₹7.1K |

---

## 📊 Dashboard Pages

### 1. Sales Overview
![Sales Overview](sales_overview.png)
- **Top KPIs:** Total Sales, Total Profit, Total Cost, and Profit Margin.
- **Visuals:**
  - **Sales by Region:** West (40%), South (30%), North (25%), East (6%).
  - **Branch Sales:** Pune Main Branch (₹22K), Chennai Branch (₹21K), Ahmedabad Branch (₹20K), Surat Branch (₹18K), Hyderabad Branch (₹16K).
  - **Product Profit:** Top products led by Credit Card Platinum, Equity Investment Plan (₹5.9K), Life Insurance Premium (₹5.8K), Home Loan Standard (₹5.2K), and Mutual Fund SIP Basic (₹5.0K).
  - **Payment Mode:** Donut breakdown showing UPI (16), Credit Card (14), Debit Card (11), Cash (10), and Net Banking (9).
  - **YTD & MTD Revenue by Month:** Trend comparison across Jan–Dec.
  - **Top Customers Table:** Revenue breakdown totaling ₹64,100 across the displayed customers (led by Ritu Sharma at ₹15,750).
- **Interactive Slicers:** Year (`2023`) and Region.

### 2. Customer Insights
![Customer Insights](customer_insights.png)
- **Top KPIs:** Total Sales, Total Profit, Total Customers, Total Transactions, and Avg Revenue / Customer.
- **Visuals:**
  - **Total Profit by Gender:** Female (52.34%) vs. Male (47.66%).
  - **Gender Sales Contribution:** Female (50.7%) vs. Male (49.3%).
  - **Total Sales by Customer Name:** Top 5 customers (Ritu Sharma, Diya Patel, Pooja Yadav, Vikram Rao, Rahul Gupta).
  - **Customers by Region & Category:** Regional distribution and product category counts (Loan, Investment, Credit Card, Insurance, Banking).
  - **Customer by State:** Geographic distribution map across India.
- **Interactive Slicers:** Year and Month.

---

## 🧮 Key DAX Measures

```dax
Total Sales = SUM('Sales'[Sales])

Total Profit = SUM('Sales'[Profit])

Total Cost = [Total Sales] - [Total Profit]

Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)

Total Customers = DISTINCTCOUNT('Sales'[Customer_ID])

Total Transactions = COUNTROWS('Sales')

Avg Revenue / Customer = DIVIDE([Total Sales], [Total Customers], 0)

YTD Revenue = TOTALYTD([Total Sales], 'Calendar'[Date])

MTD Revenue = TOTALMTD([Total Sales], 'Calendar'[Date])

```
---

## 🛠️ Tools & Skills Used
- *Power BI Desktop* (Data Modeling, Interactive Visuals, Custom Theme)
- *Power Query* (Data Cleaning & Transformation)
- *DAX* (KPI Calculations & Time Intelligence)

## 🚀 How to Use
1. Clone or download this repository.
2. Open the .pbix file in *Power BI Desktop*.
3. Use the *Year, **Region, and **Month* slicers to filter the report interactively.

---
## 👩‍💻 Author

**Aqsa Shaikh**

* 💼 Aspiring Data Analyst | Python • SQL • Excel • Power BI

* 🔗 [LinkedIn](https://www.linkedin.com/in/aqsashaikh06) | [GitHub](https://github.com/shaikhaqsa310)


