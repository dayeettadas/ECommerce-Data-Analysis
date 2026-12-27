# 🛒 E-Commerce Data Analysis | Power BI

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-742774?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📌 Project Overview

This project focuses on analysing e-commerce data using **Microsoft Power BI** to understand revenue trends, customer behaviour, product performance, pricing and promotions.

The objective is to transform raw data into meaningful business insights through interactive dashboards and support data-driven decision-making.

---

## 🎯 Project Objectives

- Analyse overall e-commerce business performance.
- Identify revenue trends across different time periods.
- Understand customer engagement and purchasing behaviour.
- Evaluate product and category performance.
- Analyse pricing, discounts and promotional performance.
- Identify potential product recommendation opportunities.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
| :--- | :--- |
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and business KPIs |
| Microsoft Excel | Source data handling |
| Git & GitHub | Version control and project hosting |

---

## 📂 Dataset Description

The project uses two datasets:

### 📊 Sales Dataset

Contains approximately **160,000 customer interaction records**, including:

- User and product IDs
- Product categories and brands
- Product prices
- Views, cart events and purchases
- Event dates and times
- App and Browser channels
- Customer scores and geographic information

### 🏷️ Promotion Dataset

Contains product-level promotional information:

- Promotion ID
- Product ID
- Promotion Date
- Discount Percentage

---

## 🧹 Data Cleaning & Transformation

The following steps were performed using Power Query:

- Corrected column data types.
- Standardized date and time formats.
- Removed blank rows from the promotion dataset.
- Cleaned and standardized text fields.
- Merged Sales and Promotion datasets using Product ID and Date.
- Handled missing promotion information.
- Created derived columns for additional analysis.
- Disabled the separate Promotion table load after merging.

---

## 🧩 Derived Columns

| Column | Purpose |
| :--- | :--- |
| `PriceBand` | Groups products into different price segments |
| `TimeOfDay` | Categorizes events by time of day |
| `PromotionFlag` | Identifies promoted and non-promoted products |
| `YearMonth` | Supports monthly trend analysis |
| `WeekStart` | Supports weekly trend analysis |
| `DaySort` | Sorts weekdays in chronological order |

---

## 📐 DAX Measures

The following measures were created to calculate business performance:

| Measure | Purpose |
| :--- | :--- |
| `Total_Revenue` | Revenue from purchase events |
| `Total_Users` | Number of unique users |
| `Total_Customers` | Number of unique purchasing users |
| `Total_Sessions` | Number of unique sessions |
| `Total_Views` | Number of product view events |
| `Total_Cart` | Number of cart events |
| `Total_Purchases` | Number of purchase events |
| `Purchasing_Sessions` | Sessions containing purchases |
| `Conversion_Rate` | Percentage of sessions containing purchases |
| `Avg_Purchase_Value` | Average revenue per purchase event |
| `Total_Events` | Total customer interaction events |

### Sample DAX Calculations

**Total Revenue**

```dax
Total_Revenue =
CALCULATE(
    SUM('Sales'[price]),
    'Sales'[event_type] = "purchase"
)
```

**Conversion Rate**

```dax
Conversion_Rate =
DIVIDE(
    [Purchasing_Sessions],
    [Total_Sessions],
    0
)
```

**Total Events**

```dax
Total_Events = COUNTROWS('Sales')
```

---

## 📊 Key Performance Indicators

| KPI | Value |
| :--- | ---: |
| 💰 Total Revenue | **5.65M** |
| 👥 Total Users | **144K** |
| 🛍️ Total Customers | **14K** |
| 🌐 Total Sessions | **158K** |
| 👁️ Total Views | **125.93K** |
| 🛒 Total Cart Events | **19.43K** |
| 📦 Total Purchases | **14.65K** |
| 📈 Session Conversion Rate | **9.24%** |
| 💳 Average Purchase Value | **~386** |

---

## 📑 Dashboard Pages

### 1️⃣ KPI Overview

Provides a high-level summary of overall business performance.

- Revenue and customer KPIs
- Session and purchase metrics
- Conversion rate
- Centralized interactive slicers

### 2️⃣ Trends by Time

Identifies revenue patterns across different time periods.

- Daily Revenue Trend
- Weekly Revenue Trend
- Monthly Revenue Trend
- Revenue by Day of Week
- Revenue by Hour

### 3️⃣ Categorical Breakdown

Evaluates business performance across different categories and channels.

- Customer Event Funnel
- Revenue by Category
- Revenue by Channel
- Product and geographic performance

### 4️⃣ Customer Behaviour Analysis

Provides insights into customer engagement and purchasing behaviour.

- Customer conversion by channel
- Customer activity by time of day
- Customer score analysis
- Customer distribution by state
- Views vs Cart vs Purchases
- Average purchase value by channel

### 5️⃣ Pricing & Promotion Analysis

Evaluates product pricing and promotional performance.

- Revenue by Price Band
- Purchases by Price Band
- Promoted vs Non-Promoted Revenue
- Conversion Rate by Promotion Status
- Discount Analysis
- Promotion Performance

### 6️⃣ Search & Recommendations Analysis

Identifies popular products and potential improvement opportunities.

- Top 10 Most Viewed Products
- Top 10 Most Purchased Products
- Brand Popularity Analysis
- Product Interest by Category
- Top 10 Product Purchase Performance
- Product Views vs Purchases Scatter Chart

---

## 💡 Key Business Insights

- 📈 November revenue increased by approximately **20%** compared with October.
- 🏆 The week starting **November 11** recorded the highest weekly revenue.
- 📱 Electronics is the highest revenue-generating product category.
- 🌐 Browser contributes approximately **50.89%** of total revenue.
- 📲 App contributes approximately **49.11%** of total revenue.
- 🎯 Approximately **9.24%** of customer sessions contain a purchase event.
- 🛒 The difference between view, cart and purchase event volumes highlights opportunities to investigate customer conversion.
- 🔍 Products with high views but low purchases can be investigated for potential purchase barriers.

---

## ✨ Dashboard Features

- Interactive Power BI dashboards
- Synchronized slicers across all report pages
- Centralized filtering through the KPI Overview page
- Dynamic DAX measures
- Top N product analysis
- Customer event funnel
- Product-level scatter chart analysis
- Consistent dashboard formatting

---

## 👥 Business Users

| Stakeholder | Business Value |
| :--- | :--- |
| Business Managers | Monitor overall business performance |
| Marketing Teams | Evaluate promotional performance |
| Product Managers | Identify popular and underperforming products |
| Sales Teams | Analyse revenue and purchasing patterns |
| Customer Experience Teams | Identify customer engagement opportunities |
| Data Analysts | Support data-driven business decisions |

---

## ⚠️ Limitations & Future Scope

### Current Limitations

- Direct search keywords and recommendation interaction data are unavailable.
- Product views and purchases are used as proxy indicators for product interest.
- Promotion comparisons do not establish causal impact.
- Purchase events may not represent distinct orders.
- Revenue is estimated using recorded purchase-event prices.

### Future Improvements

Additional datasets could improve the analysis:

- Customer demographic information
- Search keywords and search history
- Product recommendation click data
- Order IDs and transaction details
- Product costs and profit margins
- Customer reviews and ratings
- Returns and cancellation information

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Solution_2.pbix` using Microsoft Power BI Desktop.
3. Explore the six interactive dashboard pages.
4. Use the slicers on the KPI Overview page to filter the entire report.
5. Refer to the project documentation for detailed methodology and business objectives.

### Clone the Repository

```bash
git clone https://github.com/dayeettadas/ECommerce-Data-Analysis.git
```

---

## 📝 Project Documentation

The detailed project report includes:

- Project objectives
- Data cleaning methodology
- Derived columns
- DAX measures and KPIs
- Dashboard descriptions
- Business insights and recommendations

📄 [View Project Documentation](Ecommerce_Analytics_Report.docx)

📊 [Download Power BI Dashboard](Solution_2.pbix)

---

## 🏁 Conclusion

This project demonstrates the practical application of **data cleaning, data transformation, DAX, data visualization and business intelligence** to solve real-world e-commerce business problems.

The interactive dashboards provide actionable insights into revenue, customer behaviour, product performance and promotional activities.

---

## 👩‍💻 Author

**Dayeetta Das**

[![GitHub](https://img.shields.io/badge/GitHub-dayeettadas-181717?style=for-the-badge&logo=github)](https://github.com/dayeettadas)

---

⭐ If you find this project useful, consider giving the repository a star!
