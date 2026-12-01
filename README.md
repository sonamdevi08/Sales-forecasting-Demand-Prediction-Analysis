# 📊 Sales Forecasting & Demand Prediction Analysis

An Excel-based analysis of 3 years (2023–2025) of retail sales data to understand historical sales patterns, identify seasonality, and forecast demand for the next 6 months.

## 📁 Files

| File | Description |
|------|-------------|
| `raw_sales_data.xlsx` | Original raw transaction data |
| `cleaned_sales_data.csv` | Cleaned dataset used for analysis |
| `Sales_Analysis_Dashboard.xlsx` | Analysis sheets, seasonal index, forecast and dashboard |
| `Insights_and_Recommendations.docx` | Final report with insights and business recommendations |

## 🗂️ Dataset
- Self-generated (synthetic) retail transactions, Jan 2023 – Dec 2025
- **21,735 cleaned records** | 25 products | 5 categories | 4 regions
- Columns: Order_ID, Date, Region, Store, Product_Category, Product_Name, Units_Sold, Unit_Price, Revenue, Customer_Type

## 🛠️ Methodology
1. **Data Cleaning** – removed 317 duplicate rows, 900 rows with missing critical fields, 24 rows with invalid unit counts; standardized text and recomputed revenue
2. **Analysis** – monthly & yearly aggregation using SUMIFS / COUNTIFS, category and product-level breakdowns
3. **Seasonality** – seasonal index (average revenue by calendar month across 3 years)
4. **Forecasting** – linear trend (SLOPE / INTERCEPT) to project the next 6 months

## 🔍 Key Findings
- 📈 Revenue grew from **₹25.05M (2023) to ₹32.72M (2025)** — about **14% growth per year**
- 🎉 **October** is the peak month every year; Oct–Dec festive season runs ~55% above the yearly average
- ❄️ **January** is consistently the weakest month
- 🏆 **Electronics (36.6%)** and **Apparel (29.4%)** contribute two-thirds of total revenue
- ⭐ Top products: Smartwatch, Winter Jacket, Mixer Grinder, Running Shoes, Bluetooth Speaker
- 🔮 Forecast: monthly revenue expected to rise from ~₹3.17M (Jan 2026) to ~₹3.38M (Jun 2026)

## 💡 Recommendations
- Build inventory for top products by Aug–Sep, ahead of the Oct–Dec peak
- Run promotions in Jan–Feb to smooth the post-festive dip
- Apply the seasonal index on top of the linear trend for more accurate Q4 planning
- Use bundling/upselling to grow Grocery and Beauty & Personal Care

## ⚠️ Limitations
- Dataset is synthetic, built to reflect realistic retail seasonality
- Linear trend captures overall growth but underestimates festive-season peaks (R² ≈ 0.34)

## 🧰 Tools Used
Microsoft Excel (SUMIFS, COUNTIFS, SLOPE, INTERCEPT, Pivot analysis, Charts)
