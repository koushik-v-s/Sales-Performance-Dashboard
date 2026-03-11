<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=250&section=header&text=Superstore%20Sales%20Analysis&fontSize=50&animation=fadeIn&fontAlignY=38&desc=SQL%20%2B%20Power%20BI%20Dashboarding&descAlignY=51&descAlign=62" />
  
  <br>

  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=F7118B&center=true&vCenter=true&width=600&lines=Data+Cleaning+and+Preprocessing+with+SQL;Advanced+Analytics+%E2%80%94+RFM%2C+Cohort%2C+CLV%2C+Pareto;Interactive+Dashboards+with+Power+BI;Actionable+Business+Insights" alt="Typing SVG" /></a>
  
  <br>
  
  <img src="https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL"> 
  <img src="https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Data_Analysis-FF6F00?style=for-the-badge&logo=google-analytics&logoColor=white" alt="Data Analysis">
  <img src="https://img.shields.io/badge/Window_Functions-8B5CF6?style=for-the-badge&logo=databricks&logoColor=white" alt="Window Functions">
</div>

---

## 🌟 Project Overview

Welcome to the **Superstore Sales Performance Analysis** repository! 🚀
This project is a comprehensive, end-to-end data analytics case study that transforms raw retail transaction data into **actionable business insights**. By leveraging **SQL Server** for robust data manipulation and advanced analytics, and **Power BI** for stunning interactive visualizations, we uncover deep insights into customer behavior, dynamic profit margins, regional performance, and discount strategy effectiveness.

<div align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.gif" width="100%" />
</div>

---

## 🏗️ Project Architecture

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌────────────────┐
│              │     │                  │     │                  │     │                │
│  Excel Data  │────▶│   SQL Server     │────▶│    Power BI      │────▶│   Actionable   │
│  (Raw .xlsx) │     │  (30+ Queries)   │     │  (Dashboard)     │     │   Insights     │
│              │     │                  │     │                  │     │                │
└──────────────┘     └─────────┬────────┘     └──────────────────┘     └───────▲────────┘
                      ├─ Data Cleaning         ├─ 12+ Visuals                  │         
                      ├─ Aggregations          ├─ KPI Cards                    │         
                      ├─ Window Functions      ├─ Slicers/Filters              │         
                      ├─ RFM Segmentation      └─ Drill-Down                   │         
                      ├─ Cohort Analysis                                       │         
                      ├─ Pareto (80/20)       ┌──────────────────┐             │         
                      └─ CLV Computation      │                  │             │         
                               └─────────────▶│      Python      │─────────────┘         
                                              │  (Data Science)  │                       
                                              └──────────────────┘                       
                                               ├─ K-Means Clustering                     
                                               ├─ Time-Series Decomposition              
                                               └─ Hypothesis Testing                     
```

---

## 🛠️ Tech Stack & Resources

| Technology | Purpose | Link |
| :---: | :--- | :---: |
| <img src="https://cdn-icons-png.flaticon.com/512/28/28813.png" width="30"/> | **SQL Server**: Querying, Aggregation, Window Functions, CTEs | [SQL Code](./Superstore_Sales_Analysis.sql) |
| <img src="https://upload.wikimedia.org/wikipedia/commons/c/cf/New_Power_BI_Logo.svg" width="30"/> | **Power BI**: Interactive Data Visualization & Dashboarding | [Dashboard](./Superstore_Sales_Data_Analysis.png) |
| <img src="https://upload.wikimedia.org/wikipedia/commons/c/c3/Python-logo-notext.svg" width="30"/> | **Python**: Scikit-Learn (K-Means), Statsmodels (Time-Series), Seaborn | [Python Script](./python_analytics.py) |
| <img src="https://upload.wikimedia.org/wikipedia/commons/3/34/Microsoft_Office_Excel_%282019%E2%80%93present%29.svg" width="30"/> | **Excel**: Raw Dataset Source (9,994 records, 21 columns) | [Dataset](./DataSet/Superstore_Orders_Data.xlsx) |

---

## 🎨 Interactive Power BI Dashboard

Behold the final result of our data journey! An interactive, dynamic dashboard allowing for deep-dives into quarterly trends, regional performance, and top/bottom product analysis.

<div align="center">
  <img src="./Superstore_Sales_Data_Analysis.png" alt="Power BI Dashboard" width="800" style="border-radius: 10px; box-shadow: 0 4px 8px 0 rgba(0,0,0,0.2), 0 6px 20px 0 rgba(0,0,0,0.19);"/>
</div>

---

## 🧠 SQL Queries: The Brains Behind the Operation

We formulated **30+ powerful SQL queries** organized in three tiers to answer critical business questions.

### 🟢 Basic Explorations
- Total sales, profit, and overall quantities sold
- Identifying unique values across segments and shipping modes
- Monthly and annual aggregates

### 🟡 Intermediate Analytics
- Slicing sales and profit by region, category, and customer segment
- Analyzing the harsh impact of discounts on profitability
- Favorite shipping methods & subcategory-level breakdowns

### 🔴 Advanced Deep-Dives
- 📈 **Month-over-month growth rate** leveraging `LAG()` window functions
- 🏆 **Ranking the most profitable products per region** using `RANK() OVER(PARTITION BY)`
- 📉 Identifying the bottom 10 loss-making products

### 🟣 Advanced Analytics (New!)

| Technique | SQL Features Used | Business Value |
|:---|:---|:---|
| **Customer Lifetime Value (CLV)** | `COUNT(DISTINCT)`, `DATEDIFF`, `ROUND` | Identifies highest-value customers for targeted marketing |
| **RFM Segmentation** | `NTILE(4)`, CTEs, `CASE WHEN` | Classifies 793 customers into 5 actionable segments |
| **Cohort Retention** | `MIN()`, `DATEDIFF(MONTH)`, CTEs, JOINs | Measures month-over-month customer retention rates |
| **Year-over-Year Growth** | `LAG() OVER()`, `YEAR()` | Compares annual metrics with % change calculations |
| **Pareto Analysis (80/20)** | `SUM() OVER(ROWS BETWEEN)`, `ROW_NUMBER()` | Identifies which 20% of products drive 80% of revenue |
| **Discount Elasticity** | `CASE WHEN` buckets, `NULLIF`, aggregates | Proves discounts >30% yield net negative profit |
| **3-Month Rolling Average** | `AVG() OVER(ROWS BETWEEN 2 PRECEDING)` | Smooths seasonal noise to reveal true trends |

---

### 🐍 Python: Machine Learning & Statistical Validation
- **K-Means Clustering (`scikit-learn`)**: Validated the RFM model with unsupervised machine learning to group customers by purchasing behavior
- **Time-Series Decomposition (`statsmodels`)**: Extracted underlying trend and yearly seasonality multipliers
- **Correlation Heatmap & Testing (`seaborn`, `pandas`)**: Statistically proved the disastrous impact of high discounts on profitability

## 💡 Key Business Takeaways

1. 💻 **Technology** is the king of revenue at $836K (36.4%), but **Office Supplies** has the highest profit margin (~17%)
2. 🌄 The **West** region dominates both sales ($725K) and profitability
3. 🚢 **Standard Class** reigns supreme for shipping, handling ~59% of orders
4. ❄️ The **Holiday Season (Nov-Dec)** drives 28% of annual revenue
5. ⚠️ **Discounts above 30% destroy profitability** — each 10% increment drops margin by ~8 points
6. 👥 The **Consumer segment** (50.6%) leads in volume, but **Corporate has higher AOV** — a B2B growth opportunity

---

## 📂 Folder Structure

```
Sales-performance-sql-powerbi/
├── 📁 DataSet/
│   └── Superstore_Orders_Data.xlsx      # Raw dataset (9,994 records)
├── 📁 Python_Visuals/                   # Output folder for Python plots
│   ├── 1_Correlation_Heatmap.png
│   ├── 2_KMeans_Clusters.png
│   ├── 3_Sales_Trend_Seasonality.png
│   └── 4_Hypothesis_Test_Result.txt
├── 📄 python_analytics.py               # Python Data Science & ML script
├── 📄 Superstore_Sales_Analysis.sql     # 30+ SQL queries (basic → advanced)
├── 📊 Superstore_Sales_Data_Analysis.pbix  # Power BI dashboard file
├── 🖼️ Superstore_Sales_Data_Analysis.png  # Dashboard screenshot
├── 🎬 presentation.html                 # Professional slide deck (open in browser)
├── 🎙️ presentation_script.md            # Voice-over narration script
├── 🎥 PRESENTATION.mp4                  # Project walk-through video
└── 📄 README.md                         # This file
```

---

## 📬 Let's Connect!

<div align="center">
  <p>Engineered with 💡 and ☕ by <b>Koushik V S</b></p>
  <a href="https://github.com/koushik-v-s"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</div>

<br>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" />
</div>
