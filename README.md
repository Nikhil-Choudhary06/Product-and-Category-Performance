# 📊 Product & Category Performance Analysis (Excel Dashboard)

## 📌 Project Overview
This project presents an interactive **Product & Category Performance Dashboard** built in Microsoft Excel. The objective is to analyze retail sales across outdoor and fitness product categories, track gross profitability, identify top-performing SKUs, and uncover seasonal monthly revenue trends using a fully cleaned and structured dataset.

---

## 🎯 Key KPIs & Metrics Tracked
* **Total Revenue:** $645,223
* **Total Gross Profit:** $296,384 (~45.9% Gross Margin)
* **Total COGS (Cost of Goods Sold):** $348,839
* **Total Units Sold:** 6,698
* **Total Orders:** 2,707

---

## 🛠️ Data Cleaning & Feature Engineering
Before building the visual layer, the raw transactional data was cleaned and enriched with time-intelligence helper columns to enable granular trend analysis:
* **Data Standardization:** Verified data types, formatted currency/numeric fields, and checked for duplicates or missing entries.
* **Custom Time Columns Added:** Extracted `Year`, `Quarter (Qtr)`, `Month No.`, and `Month` from order dates to support chronological sorting and seasonal slicing.

---

## 📈 Dashboard Features & Visuals
* **Executive KPI Cards:** Instant high-level summary of Revenue, Gross Profit, COGS, Units Sold, and Order Volume.
* **Revenue by Category (Bar Chart):** Compares total revenue across 5 core categories (*Camping, Hiking, Travel, Cycling, Fitness*).
* **Gross Profit by Category (Column Chart):** Highlights profitability contribution by category.
* **Monthly Revenue by Category (Multi-Line Trend Chart):** Tracks month-over-month seasonal performance across categories.
* **Top Products by Gross Profit (Horizontal Bar Chart):** Ranks individual products (e.g., *Summit Backpack 45L, Trail Tent 2P, Trail Boots*) by profit contribution.
* **Interactive Slicers & Navigation:** Dynamic slicers for **Product Category** and **Product**, paired with custom navigation buttons (`PIVOT TABLE` and `DATA` hyperlinks) for seamless workbook exploration.

---

## 💡 Key Business Insights
1. **Top Revenue & Profit Drivers:** **Camping** ($199k revenue / $85k gross profit) and **Hiking** ($180k revenue / $81k gross profit) are the primary revenue engines, together generating nearly **59% of total revenue**.
2. **Star Products:** **Summit Backpack 45L** ($30k gross profit), **Trail Tent 2P** ($27k), and **Trail Boots** ($25k) lead individual product profitability.
3. **Seasonality:** Sales peak during mid-year summer months (**June–July**) and see a secondary surge in **November**, while **February** experiences the lowest seasonal volume.
4. **Growth Opportunity:** **Fitness** generates the lowest revenue ($56k) and gross profit ($28k), indicating potential for targeted bundling or promotional campaigns.

---

## 📂 Repository Structure
* `Product & Category Data.xlsx` – Complete Excel workbook containing the Cleaned Data, Pivot Tables, and Interactive Dashboard.
* `Dashboard.png` – High-resolution preview of the final dashboard.
* `README.md` – Project documentation and analytical summary.

---

## 🚀 How to Use
1. Download `Product & Category Data.xlsx`.
2. Open the file in Microsoft Excel (Enable Editing/Content if prompted).
3. Use the **Product Category** and **Product** slicers on the right panel to filter all KPIs and charts dynamically.
4. Click the **PIVOT TABLE** or **DATA** navigation buttons at the top right to jump directly to the underlying calculations or raw cleaned dataset.
