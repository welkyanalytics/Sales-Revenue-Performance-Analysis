# Sales & Revenue Performance Analysis Dashboard

## 🎯 Project Overview
This project analyzes product sales, regional distribution, and profit margins for an automotive parts distribution business covering **November – December 2026**. Using **MySQL** for relational data aggregation and **Microsoft Excel (Power Query & Power Pivot)** for dynamic modeling and visualization, this dashboard provides management with real-time visibility into revenue growth, target achievement, and product profitability.

---

## 💼 Business Problem
To drive sustainable revenue growth across multiple regions in Bali (Denpasar, Gianyar, Singaraja, Bangli, Klungkung, etc.), the sales management team needed answers to key operational questions:
*   Are overall sales meeting the assigned monthly targets (`Target Achieved %`)?
*   How does current monthly revenue compare to the previous month (`MoM Growth`)?
*   Which regions generate the highest revenue, and which product categories contribute the most to net profit?
*   How can product sales targets be accurately evaluated without data duplication across multiple stock batches?

---

## 🛠️ Tech Stack & Methodology
*   **Database Management:** MySQL 8.0 (Subqueries, Aggregations, Date Formatting, and Proportional Target Allocation).
*   **ETL & Data Modeling:** Excel Power Query (Locale decimal standardization & data type cleansing) and Power Pivot (DAX Measures).
*   **Interactive Visualization:** Microsoft Excel Pivot Tables, Dynamic KPI Cards, and Synchronized Slicers (`Month`, `Category`, `Region`).

---

## 💻 SQL Data Preparation & Anti-Duplication Logic
A key technical challenge in the raw database was that the `stok` (inventory) table contained multiple batch entries per product ID, which would cause transactional records to multiply during a standard join. Additionally, monthly product targets needed to be distributed proportionally across regional orders to ensure accurate aggregations in Excel Pivot Tables.

Below is the MySQL query engineered to solve both challenges cleanly:

```sql
SELECT 
    DATE_FORMAT(p.tanggal_transaksi, '%Y-%m') AS sales_month,
    s.product,
    s.category,
    p.wilayah AS region,
    COUNT(p.id_penjualan) AS total_order,
    SUM(p.jumlah_jual) AS total_qty_sold,
    SUM(p.jumlah_jual * s.harga_jual) AS total_revenue,
    SUM(p.jumlah_jual * (s.harga_jual - s.harga_modal)) AS total_profit,
    ROUND(
        (s.target_sales / t.total_transaksi_barang) * COUNT(p.id_penjualan), 
        2
    ) AS proportional_target
FROM transaksi_bisnis_w10.penjualan p
INNER JOIN (
    SELECT 
        id_barang,
        MAX(nama_barang) AS product,
        MAX(category) AS category,
        MAX(harga_jual) AS harga_jual,
        MAX(harga_modal) AS harga_modal,
        MAX(target_sales) AS target_sales
    FROM transaksi_bisnis_w10.stok
    GROUP BY id_barang
) s ON p.id_barang = s.id_barang
INNER JOIN (
    SELECT 
        id_barang,
        DATE_FORMAT(tanggal_transaksi, '%Y-%m') AS bln,
        COUNT(id_penjualan) AS total_transaksi_barang
    FROM transaksi_bisnis_w10.penjualan
    GROUP BY id_barang, DATE_FORMAT(tanggal_transaksi, '%Y-%m')
) t ON p.id_barang = t.id_barang AND DATE_FORMAT(p.tanggal_transaksi, '%Y-%m') = t.bln
GROUP BY 
    DATE_FORMAT(p.tanggal_transaksi, '%Y-%m'),
    s.product,
    s.category,
    p.wilayah,
    s.target_sales,
    t.total_transaksi_barang
ORDER BY 
    sales_month, 
    s.product, 
    p.wilayah;
```

---

## 🧮 Power Pivot DAX Measures
To prevent mathematical inaccuracies when slicing across dimensions, core ratios were built as dynamic DAX measures inside Excel Power Pivot:
*   **Average Order Value (AOV):** `AOV := SUM(totalrevenue12Result[total_revenue]) / SUM(totalrevenue12Result[total_order])`
*   **Target Achieved (%):** `Target Achieved := SUM(totalrevenue12Result[total_revenue]) / SUM(totalrevenue12Result[proportional_target])`

---

## 📈 Excel Dashboard & Key Insights
*(Replace the link below with your uploaded dashboard screenshot filename in GitHub)*
![Sales & Revenue Performance Dashboard](sales_dashboard_preview.png)


### Key Highlights:
1.  **Strong Overall Performance:** Total revenue reached **IDR 244.65 Million** across **90 orders**, achieving **108.53%** of the overall sales target and generating **IDR 67.16 Million** in net profit.
2.  **Positive Month-over-Month Growth:** December revenue surged by **+37.7%** compared to November, driven by higher order volume across core automotive parts.
3.  **Regional Leaders:** **Denpasar** and **Gianyar** emerged as the top revenue-generating territories, anchoring the company's distribution footprint.

### Actionable Recommendations:
*   **Scale High-Margin Categories:** Allocate additional promotional stock to the top profit-contributing product categories identified in the Donut Chart.
*   **Replicate Regional Playbook:** Apply the sales and distribution strategy used in Denpasar to boost order frequency in underperforming regions.
