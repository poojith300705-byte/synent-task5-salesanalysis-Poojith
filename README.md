# 📈 Synent Task 5 — Superstore Sales Analysis

**Synent Technologies — Data Science Internship Program**
**Level:** Intermediate | **Task:** 5 — Sales Data Analysis

## 📌 Problem Statement
Analyze retail business performance using order-level sales data — identifying
monthly revenue trends, top-selling products/categories, and profitability drivers
(including the impact of discounting) to produce an actionable business insights report.

## 📂 Dataset Details
- **Name:** Superstore Sales Dataset
- **Source / Note:** The real Kaggle "Superstore Sales Dataset" requires an internet
  download, which wasn't available in the build environment. A **synthetic dataset with
  the identical column schema** (Order ID, Order Date, Category, Sub-Category, Sales,
  Profit, Discount, Region, etc.) was generated instead, with realistic seasonality,
  a year-over-year growth trend, and category-based profit margins baked in.
  **To use the real dataset:** download it from Kaggle and drop it in as
  `data/superstore_sales.csv` — no code changes needed, column names match exactly.
- **Rows:** ~4,200 orders across 2022–2023
- File: `data/superstore_sales.csv`

## 🛠️ Approach
1. Loaded the dataset, checked for missing values and duplicates, cleaned both.
2. **Monthly revenue trend** — aggregated sales by month, plotted the trend line, computed YoY growth.
3. **Top-selling products & categories** — ranked products and sub-categories by revenue.
4. **Profit analysis** — profit by category, profit vs. discount relationship, profit by region.
5. Summarized findings into a business insights report.

## 📊 Results / Key Insights
- Revenue is strongly seasonal, peaking in **November–December** (holiday season), with
  healthy year-over-year growth.
- **Office Supplies** drives the most orders; **Technology** drives the highest revenue per order.
- **Furniture is the least profitable category** and frequently runs at a loss due to heavy discounting.
- **Discounts above ~25–30% reliably push profit negative**, regardless of category.
- Profit performance varies meaningfully by region — worth a deeper, state-level follow-up.
- **Recommendation:** capping Furniture discounts at 15–20% would likely have the single
  largest positive impact on overall profitability.

## 🚀 How to Run
```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook notebooks/sales_analysis.ipynb
```
Or open directly in VS Code with the Jupyter / Python extension installed.

## 📁 Project Structure
```
task5_sales_analysis/
├── data/
│   └── superstore_sales.csv
├── notebooks/
│   └── sales_analysis.ipynb
├── requirements.txt
└── README.md
```

---
*Submitted as part of the Synent Technologies Data Science Internship.*
