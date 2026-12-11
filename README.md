# Supply Chain & Inventory Analytics Dashboard

An end-to-end Business Intelligence and inventory optimization project built using **Power BI**, **SQL**, and **Python** to monitor stock health, supplier lead times, warehouse fulfillment rates, and working capital efficiency across supply chain operations.

## 📌 Project Overview
Inefficient inventory control leads to costly stockouts, excess holding expenses, and delayed customer shipments. This project transforms raw procurement, warehouse movement, and order fulfillment data into an interactive Power BI reporting suite that highlights slow-moving inventory, flags SKUs approaching reorder thresholds, and benchmarks supplier delivery reliability.

## 📊 Key Metrics & Analytical Focus
* **Inventory Turnover & Days of Supply (DOS):** Measures stock velocity, holding costs, and inventory aging across product categories and warehouse locations.
* **ABC-XYZ Inventory Classification:** Segments SKUs by revenue contribution (ABC) and demand volatility (XYZ) to prioritize replenishment policies.
* **Stockout & Reorder Point Alerts:** Tracks safety stock buffers, reorder points (ROP), and dead-stock ratios to prevent fulfillment bottlenecks.
* **Supplier Lead Time & OTIF Performance:** Evaluates vendor reliability using On-Time In-Full (OTIF) delivery rates and lead-time variance.

## 🛠️ Tech Stack
* **Business Intelligence & Visualization:** Microsoft Power BI (`.pbix`), DAX, Power Query
* **Database & Querying:** SQL / PostgreSQL
* **Data Processing & Analysis:** Python (Pandas, NumPy)

## 📁 Repository Structure
* `*.pbix` — Main interactive Power BI dashboard containing the relational star schema, custom DAX measures, and executive report pages.
* `data/` — Cleaned supply chain, SKU master, and warehouse shipment datasets.
* `sql/` — SQL queries for inventory aging cohorts, supplier OTIF aggregations, and stockout risk flags.
* `scripts/` — Python scripts for data preprocessing, ABC-XYZ segmentation, and safety stock calculations.
* `assets/` — Exported dashboard screenshots and PDF summaries for quick visual preview.

## 🚀 How to Use
1. Clone the repository:
   ```bash
   git clone [https://github.com/Shashwat-Nake/supply-chain-inventory-analytics.git](https://github.com/Shashwat-Nake/supply-chain-inventory-analytics.git)
