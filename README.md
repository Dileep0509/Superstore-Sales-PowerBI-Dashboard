# 📊 Superstore Sales & Profit Performance Dashboard

An interactive Business Intelligence solution built in Power BI to analyze retail operational performance, optimize fulfillment logistics, and identify high-value revenue drivers based on a multi-region transactional dataset.

---

## 📌 Project Overview
This project transforms a complex dataset of **5,901 transactional rows** from a retail Superstore into an executive-level performance dashboard. Spanning data across a two-year operational timeline (2019–2020), this business intelligence tool tracks critical commerce health indicators, evaluates regional dynamics, assesses inventory sub-categories, and provides granular visibility into profitability trends over time.

### 🖼️ Dashboard Preview
<img width="1212" height="672" alt="Dashboard_Preview" src="https://github.com/user-attachments/assets/ae0db386-913b-4b29-bcca-b99a3adcdf9a" />


---

## 💡 Key Business Insights (Data-Verified)

* **Financial Health Summary:** The enterprise recorded an exact total of **$1,565,804 in sales** across **22,317 unit quantities**, securing **$175,262 in net profit**. 
* **Logistics & Fulfillment Efficiency:** Using custom logical columns, the operational pipeline was calculated to maintain an average fulfillment metric of **3.93 days** per shipment.
* **Temporal & Seasonal Trends:** Performance charts reveal distinct seasonal acceleration. Both revenue and profitability experience steep expansions in Q4 (surging through October to December), highlighting critical holiday-quarter reliance.
* **Category and Inventory Performance:** **Office Supplies** generated the largest baseline revenue channel at **$643,707**, followed by Technology ($470,587) and Furniture ($451,508). **Phones ($196,563)** and **Chairs ($181,945)** emerged as the two highest-grossing sub-categories.
* **Customer Segment & Logistics Behavior:** Market demand is overwhelmingly driven by individual **Consumers (50.8%)**, outperforming Corporate (30.1%) and Home Office (19.1%) buyers. Operations rely heavily on **Cash on Delivery (COD)** as the preferred billing method (**41.6%**), closely followed by digital channels (**Online 36.7%**, **Cards 21.7%**).

---

## ⚡ DAX & Metrics Engineering Deep-Dive

To bypass limitations in the raw transactional database, custom analytics measures were implemented directly into the tabular model using **Data Analysis Expressions (DAX)**.

A prominent execution includes the calculation of order-to-shipment duration logic using the `DATEDIFF` utility function:

```dax
AvgDelivery = DATEDIFF('SuperStore Sales_DataSet'[Order Date], 'SuperStore Sales_DataSet'[Ship Date], DAY)
```
* **Impact:** This programmatic row-level evaluation allowed the business to dynamically track distribution pipeline friction across different regional dimensions, categories, and freight methods without modifying the underlying backend Excel spreadsheet structure.

---

## 🛠️ Technical Stack & Skills Executed

* **Data Engineering & Analysis:** Processed, cleaned, and structurally parsed **5,901 rows** of transactional and calendar dimensions inside Power BI Desktop.
* **DAX & Metrics Engineering:** Programmed custom **DAX calculated columns** (`AvgDelivery`) utilizing time-intelligence capabilities to track logistics throughput and business KPIs.
* **Advanced Data Visualization (UI/UX):** Architected a customized corporate dark-theme interface using custom color palettes, modern typography scaling, and smooth time-series area gradient styling.
* **Interactive Architecture:** Configured advanced interactive slicers, cross-filtering matrices, Top-N visual thresholds, and dynamic geographical bubble maps to maximize analyst drill-down capabilities.

---

## 📂 Repository Contents
* `Superstore_Sales_Dashboard.pbix`: The source Power BI workbook file including data models and visualizations.
* `Dashboard_Preview.jpg`: High-resolution preview image of the final reporting layout.
* `README.md`: Project documentation and portfolio brief.

