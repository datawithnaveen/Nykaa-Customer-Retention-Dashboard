# Nykaa Customer Retention & CAC Analytics Dashboard (Power BI)

## Project Overview
An end-to-end Business Intelligence dashboard built in **Microsoft Power BI** to analyze customer acquisition efficiency, repeat purchase behavior, and category-level retention for Nykaa (June–August 2026).

![Nykaa Dashboard Preview](Nykaa_Dashboard.png)

---

## Key KPIs Tracked
* **Total Sales:** ₹2.18M
* **New Customers Acquired:** 2,000
* **Repeat Customers:** 603
* **Overall Repeat Rate:** 30.15%
* **Customer Acquisition Cost (CAC):** ₹298.73

---

## Data Model & DAX Measures
* **Data Modeling:** Star-schema relationship connecting `Orders` (Fact table) with `Customers`, `Products`, and `Channels` (Dimension tables).
* **Key DAX Formulas:**
  * `New Customers = DISTINCTCOUNT(Customers[Customer ID])`
  * `Repeat Customers = CALCULATE(DISTINCTCOUNT(Orders[Customer ID]), Orders[Order Type] = "Repeat Order")`
  * `Repeat Rate = DIVIDE([Repeat Customers], [New Customers])`
  * `Ad Spend = SUM(Channels[Spend Jun-Aug (₹)])`
  * `CAC = DIVIDE([Ad Spend], [New Customers])`

---

## Key Business Insights
1. **Channel Efficiency:** **Referral** (~40%) and **Organic** (~35%) deliver the highest repeat rates at the lowest CAC, whereas **Instagram Influencer** and **Google Ads** have the highest CAC but the lowest retention.
2. **Discount Paradox:** Customers acquired with **No Offer** show the highest repeat rate (~46%), while heavy discounts (**40% Off**) attract one-time bargain hunters (~16% repeat rate).
3. **Category Retention:** **Skincare** and **Haircare** drive the strongest repeat order share, while **Fragrance** and **Makeup** are heavily skewed toward first-time orders.
4. **Geographic Performance:** Tier-2 cities like **Lucknow** and **Raipur** outperform metro cities in customer repeat rate.

---

## Files Included
* `Nykaa_Dashboard.pbix` – Interactive Power BI report file
* `Nykaa_Dashboard.pdf` – Static PDF export of the dashboard
* `Nykaa_Dashboard.png` – High-resolution preview
