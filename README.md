# Zippto "Night Owl" — Post-Launch Analytics & CFO Decision Readout

**Live Interactive Dashboard (No Login Required):** [Open Zippto Night Owl Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNmE2ZmFkYWYtYzZhZC00ZWIwLTgxOTUtYjVlYmFlY2RjMTEwIiwidCI6Ijg3ZmM5NjI5LWE2MzYtNGMwMy1hYmU5LWE3NmNkMGFiZWI1OSJ9)

![Zippto Night Owl Dashboard Overview](images/dashboard_overview.png)

---

## Executive Decision (M6)
**End blanket free delivery immediately and restructure the Night Owl dark-store footprint.**
* Retain the standard **₹25 delivery fee** and introduce a **₹599 minimum basket threshold** for free overnight delivery to protect AOV and offset fixed hub costs.
* Consolidate low-utilization overnight hubs in **Gurugram** and **Hyderabad** (cutting ₹2,300/store/night in fixed burn) while maintaining selective overnight operations in stronger **Bengaluru** and **Mumbai** zones.

---

## Key Post-Launch Findings (Weeks 9–16)

| Metric | Post-Launch Result | Business Implication |
| :--- | :--- | :--- |
| **Delivered Orders / Net GMV** | **174K orders** / **₹95.12M** | Bengaluru (₹32.12M) & Mumbai (₹29.16M) generate 64% of Net GMV |
| **AOV / Repeat Rate / On-Time** | **₹558.37** / **84.40%** / **68.90%** | Strong basket size & repeat behavior, but delivery SLA lags target |
| **Contribution Margin / Order** | **+₹77.13 overall** | **Night (00–04 IST): −₹21.52** vs. **Daytime: +₹97.17** — night is structurally margin-negative |
| **City Blended CM / Order** | **₹72.48 – ₹80.06** | Gurugram (₹72.57) & Hyderabad (₹72.48) trail Bengaluru (₹80.06) & Mumbai (₹79.21) |
| **Free Delivery A/B Test** | **SRM p = 0.34** · **Pre p = 0.83** | Night lift decayed from **+36.6%** (W9) to **−0.03%** (W16); **−30.96%** margin burn/user |

---

## Repository Structure

| File | Coverage | Description |
| :--- | :--- | :--- |
| [`Zippto_Night_Owl_Report.pdf`](Zippto_Night_Owl_Report.pdf) | **M1–M7** | Complete executive report: 1-page CFO Memo (Page 1), Data Audit (M1), Unit Economics (M2), Q1–Q12 Summary (M3), Experiment Readout (M4), Dashboard Guide (M5), and AI Judgment Log (M7). |
| [`zippto_bigquery.sql`](zippto_bigquery.sql) | **M1–M4** | End-to-end Google Cloud BigQuery SQL script: raw audit checks, cleaned `Delivered_Orders` view (dedup, UTC→IST, `-R` refunds), `Night_store_cost` table, and `Q1–Q12` analytical queries. |
| [`Zippto_Dashboard.pbix`](Zippto_Dashboard.pbix) | **M5** | Power BI Desktop source file with City→Store drill-down, dynamic margin health alert banner, dropdown slicers, and `Clear all slicers` reset button. |
| [`images/dashboard_overview.png`](images/dashboard_overview.png) | **M5** | Static preview of the published Power BI dashboard (`All` post-launch view). |

---

## Tech Stack & Methodology
* **Data Warehouse & Cleaning:** Google Cloud BigQuery (Standard SQL) — deduplicated `3,702` duplicate `order_id` rows from `340,249` raw records, standardized city aliases, normalized mixed ISO/UTC/`DD-MM-YYYY` timestamps to `Asia/Kolkata` (IST), excluded test orders, and matched `10,005/10,005` `-R` refund pairs.
* **Unit Economics & Modeling:** Computed per-order net revenue (`22% × (GMV − Discount) + Delivery Fee`), subtracted hourly rider costs and ₹7 packaging cost, and allocated fixed night store operating costs (`₹2,300/store/night` across 56 post-launch nights) without row fan-out.
* **BI & Visualization:** Microsoft Power BI Desktop & Power BI Service (Publish to Web).

---

## Author
**Vishal Gaurav** — Data Analytics Case Study (December 2026)
