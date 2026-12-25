# Zippto Night Owl — Post-Launch Analytics & CFO Decision Report

> **India AI Open — Round 2 (Data Analyst Build)**  
> End-to-end analytics case study evaluating Zippto's midnight-to-4 AM grocery delivery launch using **Google Cloud BigQuery (SQL)** and **Microsoft Power BI**.

### Quick Links
- **Full 7-Page Executive Report (PDF):** [Zippto_Night_Owl_Report.pdf](./Zippto_Night_Owl_Report.pdf)
- **Live Dashboard (Power BI):** [Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNmE2ZmFkYWYtYzZhZC00ZWIwLTgxOTUtYjVlYmFlY2RjMTEwIiwidCI6Ijg3ZmM5NjI5LWE2MzYtNGMwMy1hYmU5LWE3NmNkMGFiZWI1OSJ9)
- **BigQuery SQL Scripts:** [/sql](./sql)

---

## 1. Problem Statement & Business Context

**Zippto**, a 10-minute quick-commerce grocery app, launched **Night Owl** (00:00–04:00 IST delivery) across **4 cities** (**Bengaluru, Mumbai, Gurugram, Hyderabad**) 8 weeks ago (Week 9, starting **28 September 2026**). Alongside the launch, Growth ran a randomized experiment waiving the **₹25 night delivery fee** for 50% of the **42,000** user base (`free_delivery` vs. `control`).

* **CFO's View:** Late-night operations burn cash due to higher rider payouts, dark-store overnight fixed costs, and smaller baskets.
* **Growth's View:** Midnight delivery and waived fees build a sticky habit—and potentially lift daytime ordering as well.
* **Objective:** Reconcile the messy raw dataset (~340K rows across 16 weeks), model true order-level unit economics, rigorously evaluate the free-delivery A/B test, and deliver a clear **go / no-go / restructure** decision for the CFO.

---

## 2. Tech Stack & Repository Structure

* **Data Cleaning, Modeling & Analysis:** Google Cloud BigQuery (Standard SQL)
* **BI & Visualization:** Microsoft Power BI (Interactive dashboard with City, Hour Band, Week, and Experiment Group slicers + store-level drill-down)
* **Deliverables:** 7-page executive PDF report, reproducible BigQuery SQL scripts, and live Power BI dashboard

```text
├── README.md                          # Project overview, methodology, and executive findings
├── Zippto_Night_Owl_Report.pdf        # Complete 7-page post-launch report (M1–M7 + Bonus)
├── sql/
│   ├── 01_data_cleaning_m1.sql        # Deduplication, UTC→IST conversion, city mapping, refunds, test filter
│   ├── 02_unit_economics_m2.sql       # Contribution margin build-up by hour band, city, and store
│   ├── 03_business_questions_m3.sql   # Reproducible queries for all 12 business questions (Q1–Q12)
│   ├── 04_experiment_analysis_m4.sql  # SRM, balance checks, treatment effects, and weekly novelty decay
│   └── 05_bonus_halo_forecast.sql     # Daytime halo DiD/RCT test & W17–W20 demand forecast
└── assets/
    └── powerbi_dashboard_preview.png  # Dashboard preview screenshot
```

---

## 3. Data Quality Audit & Cleaning Funnel (M1)

Raw records in `orders.csv` (`340,249` rows over 16 weeks from 3 Aug – 22 Nov 2026) contained six planted real-world data issues. Leaving UTC timestamps unfixed was the highest-impact trap: it shifts `00:00–04:00 IST` night orders back into `18:30–22:30` and pulls `05:30–09:30 IST` morning orders into the midnight window.

| Cleaning Step | Before | Rows Affected | After | Fix Applied |
| :--- | :---: | :---: | :---: | :--- |
| **Raw Starting Table (`orders.csv`)** | 340,249 | — | 340,249 | Starting raw order log across 16 weeks |
| **Duplicate `order_id` Rows (Q10)** | 340,249 | −3,702 | 336,547 | Deduplicated via `ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY created_at) = 1` (`1,133` exact + `2,569` cross-system duplicates) |
| **Mixed UTC & IST Timestamps (Q11)** | 336,547 | 102,224 *(in place)* | 336,547 | Converted `source_system = 'legacy_pos'` (`Z` suffix) UTC timestamps to `Asia/Kolkata` (+05:30); `238,025` `app` rows were already IST |
| **Messy City Spellings** | 336,547 | 102,359 raw *(in place)* | 336,547 | Standardized aliases (`Bangalore`/`BLR` → Bengaluru, `Bombay` → Mumbai, `Gurgaon` → Gurugram, `Hyd` → Hyderabad) |
| **Internal Test Orders** | 336,547 | −900 | 335,647 | Filtered `is_test = TRUE` (`870` delivered + `30` cancelled QA records) |
| **Negative Refund Rows (`-R`)** | 335,647 | −10,005 | 325,642 | Stripped `-R` suffix and left-joined `ABS(gmv)` onto delivered base orders (`0` unmatched) to compute `net_gmv` |
| **Cancelled Orders** | 325,642 | −8,661 | **316,981** | Excluded non-test `status = 'CANCELLED'` rows |
| **Final Clean Delivered Orders (Q1)** | **340,249** | **−23,268** | **316,981** | **`143,255`** pre-launch (W1–W8) + **`173,726`** post-launch (W9–W16, 56 days) |

---

## 4. Unit Economics Analysis (M2)

Using `cost_sheet.json` and `cost_rider_by_hour.csv`:
* **Net Revenue** = `22% × (GMV − Discount) + Delivery Fee`
* **Variable Costs** = Packaging (`₹7/order`) + Hourly Rider Cost (`₹34` Day Peak `06–21`, `₹42` Shoulder `04–05 / 22–23`, `₹58` Night `00–03`)
* **Night Store Fixed Cost** = `₹2,300 / store / night` across `16` night-enabled stores × `56` nights = **`₹20,60,800`** (allocated directly from the `stores` dimension to capture store-nights with zero orders; verified `0` zero-order store-nights out of `896`).

### Post-Launch Unit Economics Summary (Weeks 9–16)

| Segment / City | Orders | Avg GMV | Net Rev | Rider + Pkg | Store / Ord | CM / Order |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **All Hours (Blended)** | 173,726 | ₹558.37 | ₹134.71 | ₹45.73 | ₹11.86 | **+₹77.13** |
| **Daytime (Non-Night)** | 144,383 | ₹575.30 | ₹138.98 | ₹41.81 | ₹0.00 | **+₹97.17** |
| **Night (00–04 IST)** | **29,343** | **₹475.08** | **₹113.71** | **₹65.00** | **₹70.23** | **−₹21.52** |
| Bengaluru (Night) | 10,070 | ₹477.32 | ₹114.39 | ₹65.00 | ₹51.16 | **−₹1.77** |
| Mumbai (Night) | 8,973 | ₹472.94 | ₹113.01 | ₹65.00 | ₹57.42 | **−₹9.41** |
| Gurugram (Night) | 5,239 | ₹471.39 | ₹112.68 | ₹65.00 | ₹98.34 | **−₹50.65** |
| Hyderabad (Night) | 5,061 | ₹478.21 | ₹114.65 | ₹65.00 | ₹101.80 | **−₹52.14** |

**Key Finding:** Night orders are **not margin-positive** (`−₹21.52/order`, burning **`−₹6.32 lakh`** over 8 weeks). Only **1 of 16** night stores (`SBEN01`, `+₹0.25/order`) broke even. **Hyderabad and Gurugram (8 stores)** generated **83.8%** (`−₹5.29 lakh`) of total night losses due to low nightly density (`~22–24 orders/store/night`, driving fixed store cost to `₹98–₹102/order`).

---

## 5. The 12 Business Questions — Verified Answer Key (M3)

| # | Business Question | Verified Answer |
| :---: | :--- | :--- |
| **Q1** | Clean delivered orders (all 16 weeks) | **316,981** (`173,726` post-launch W9–W16) |
| **Q2** | Net GMV by city since launch (ranked) | **1. Bengaluru:** ₹32.12M · **2. Mumbai:** ₹29.16M · **3. Gurugram:** ₹17.02M · **4. Hyderabad:** ₹16.82M *(Total: ₹9,51,21,024.41)* |
| **Q3** | Night share of orders since launch | **16.89%** (`29,343 / 173,726`) |
| **Q4** | AOV (GMV) — Night vs. Day | **Night:** ₹475.08 \| **Day:** ₹575.30 *(−17.4% smaller night baskets)* |
| **Q5** | On-Time % — Night vs. Day | **Night:** 80.31% *(15-min SLA, avg 12.51m)* \| **Day:** 66.58% *(10-min SLA, avg 9.12m)* \| **Overall:** 68.90% |
| **Q6** | Contribution Margin / Order — Night vs. Day | **Night:** −₹21.52 \| **Day:** +₹97.17 \| **Overall:** +₹77.13 |
| **Q7** | Most negative city (Night CM / Order) | **Hyderabad (−₹52.14 / night order)** |
| **Q8** | Night repeat rate (2+ / 1+ night buyers) | **85.72%** (`7,687 / 8,968` night customers) |
| **Q9** | Refund rate (Refunded GMV / GMV) | **Night:** 2.72% \| **Day:** 1.81% \| **Overall:** 1.94% *(+0.91 pp higher at night)* |
| **Q10** | Duplicate order rows removed | **3,702** |
| **Q11** | Raw rows with UTC timestamps | **102,224** *(100% from `legacy_pos`)* |
| **Q12** | Experiment: Night orders/user & % lift | **Free Delivery:** 0.7467 \| **Control:** 0.6501 \| **Lift:** **+14.85%** |

---

## 6. Free Delivery A/B Experiment Readout (M4)

### Randomization & Pre-Launch Balance Checks
* **Sample Ratio Mismatch (SRM):** Control `20,902` (`49.77%`) vs. Free Delivery `21,098` (`50.23%`) — `χ² = 0.91, p = 0.34` (**Pass**)
* **City Balance:** `χ² = 2.41, p = 0.49` (**Pass**)
* **Pre-Launch Balance (W1–W8):** Orders/user `3.4141` vs. `3.4076` (`p = 0.83`); GMV/user `₹1,972.91` vs. `₹1,961.78` (`p = 0.53`) (**Pass**)
* **Fee Compliance:** 100% (`₹0` on all `15,754` Free Delivery night orders; `₹25` on all `13,589` Control night orders)

### Treatment Effects (Weeks 9–16, Welch's t-Test)

| Metric | Control | Free Delivery | Diff (% Lift) | 95% CI | p-value | Verdict |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Night Conversion (%)** | 21.18% | 21.53% | +0.35 pp (+1.67%) | [−0.43, +1.14 pp] | 0.38 | Not significant |
| **Night Orders / User** | 0.6501 | 0.7467 | +0.0966 (+14.85%) | [+0.0670, +0.1262] | <0.001 | Significant *(front-loaded)* |
| **Night AOV (Order-Level)** | ₹474.54 | ₹475.54 | +₹0.99 (+0.21%) | [−₹4.19, +₹6.18] | 0.71 | Not significant |
| **Night CM / User (Pre-Store)** | ₹40.30 | ₹27.82 | **−₹12.48 (−30.96%)** | [−₹14.16, −₹10.80] | <0.001 | **Significant margin burn** |

### Weekly Novelty Decay (Weeks 9–16)

| Week | Control Orders | Free Delivery Orders | Raw Order Lift | Per-User Rate Lift |
| :---: | :---: | :---: | :---: | :---: |
| **W9** | 1,659 | 2,287 | **+37.85%** | +36.57% |
| **W10** | 1,649 | 2,117 | +28.38% | +27.19% |
| **W11** | 1,779 | 2,012 | +13.10% | +12.05% |
| **W12** | 1,652 | 1,908 | +15.50% | +14.42% |
| **W13** | 1,675 | 1,863 | +11.22% | +10.19% |
| **W14** | 1,703 | 1,934 | +13.56% | +12.51% |
| **W15** | 1,711 | 1,856 | +8.47% | +7.47% |
| **W16** | **1,761** | **1,777** | **+0.91%** | **−0.03%** |

**Takeaway:** The headline `+14.85%` order lift was almost entirely a **novelty spike** that decayed monotonically to **zero** by Week 16 (`−0.03%` per-user lift). Waiving the ₹25 fee failed to attract new night buyers (`p = 0.38`) or lift basket sizes (`p = 0.71`), while cutting pre-store night margin per user by **31%**.

---

## 7. Interactive Power BI Dashboard (M5)

The live Power BI dashboard connects directly to the cleaned BigQuery views (`Delivered_Orders` and `Night_store_cost`) and exposes:
* **Executive KPI Cards:** Delivered Orders (`174K`), Net GMV (`₹95.12M`), AOV (`₹558.37`), Contribution Margin/Order (`+₹77.13`), Repeat Rate (`84.40%`), and On-Time % (`68.90%`).
* **Interactive Slicers:** City, Hour Band (`Day Peak`, `Shoulder`, `Night`), Week (`W9–W16`), and Experiment Group (`Control`, `Free Delivery`).
* **Drill-Down Views:** City → Store-level night profitability table, weekly novelty decay trend chart, and dynamic Unit Economics Verdict banner.

---

## 8. Bonus Analyses

### Bonus 1: Do Night Users Order More During the Day? (Daytime Halo Check)
Growth's daytime-habit hypothesis is **refuted** by both quasi-experimental Difference-in-Differences (DiD) and the randomized experiment:
* **Difference-in-Differences (Night Buyers vs. Non-Night Buyers, W9–16 vs. W1–8):** Δ Day orders/user = **`−0.053`** (`95% CI: [−0.114, +0.008], p = 0.089`); Δ Day GMV/user = **`−₹31.69`** (`p = 0.110`).
* **Randomized Experiment (Free Delivery vs. Control):** Day orders/user = `3.454` vs. `3.421` (`+0.95%`, `p = 0.28`); Day CM/user = `₹336.55` vs. `₹331.54` (`+₹5.01`, `p = 0.11` — statistically insignificant and far below the `−₹12.48` night margin burn).

### Bonus 2: 4-Week Night Demand Forecast (Weeks 17–20)
Because Free Delivery novelty fully decayed by W16 while Control demand remained stationary (mean `1,699/wk`, SD `49.7`, OLS slope `p = 0.23`), scaling the Control steady-state run-rate to all 42,000 users under a restored **₹25 delivery fee** yields:
* **Weekly Demand:** **`3,413` night orders/week** (`95% PI: [3,163, 3,664]`)
* **4-Week Total (W17–W20):** **`13,653` night orders** (`95% PI: [13,074, 14,231]`)
* **Break-Even Shift:** Restoring the ₹25 fee lifts pre-store night CM/order from `₹37.26` to **`₹61.99`**, slashing per-store nightly break-even from **`61.7` → `37.1` orders/store/night**.

| City (4 Night Stores) | 4-Week Forecast | Orders / Store / Night | Projected Net CM / Order | Projected 4-Week Net CM | Action |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Bengaluru** | 4,753 | 42.4 | **+₹7.64** | **+₹36,293** | **Keep Open** |
| **Mumbai** | 4,086 | 36.5 | −₹1.11 | −₹4,540 | **Keep Open & Optimize** |
| **Hyderabad** | 2,417 | 21.6 | −₹43.29 | −₹1,04,640 | **Pause / Consolidate** |
| **Gurugram** | 2,396 | 21.4 | −₹46.43 | −₹1,11,245 | **Pause / Consolidate** |
| **Bengaluru + Mumbai Only** | **8,839** | **39.5** | **+₹3.59** | **+₹31,752** | **Profitable Immediately** |

---

## 9. Conclusion & CFO Recommendation (M6)

**Decision: End blanket ₹0 free night delivery immediately, pause night operations in Hyderabad & Gurugram, and retain Bengaluru & Mumbai at the standard ₹25 delivery fee.**

1. **Stop the Cash Burn:** Night Owl is losing **`−₹21.52/order` (`−₹6.32 lakh` in 8 weeks)**, with Hyderabad (`−₹52.14`) and Gurugram (`−₹50.65`) driving **83.8%** of total losses.
2. **Eliminate the Ineffective Subsidy:** Free delivery produced zero durable habit—lift collapsed from **`+37.85%` (W9) to `+0.91%` (W16)** (`−0.03%` per-user rate lift) with **no daytime halo** (`p = 0.28`), while burning **`−₹12.48/user`** in pre-store margin.
3. **Flip Profitable in 4 Weeks:** Operating only Bengaluru and Mumbai at the ₹25 delivery fee flips Night Owl from a `−₹1.84 lakh` projected 4-week loss (all 4 cities) to **`+₹31.8K` net profit** over Weeks 17–20.

### Key Risks & Mitigations
* **User churn when ending ₹0 delivery:** Replace blanket free delivery with a **Minimum Order Value (MOV) threshold** (e.g., free delivery above `₹599`) to pull Night AOV (`₹475`) toward Daytime (`₹575`) rather than subsidizing low-margin baskets.
* **Mumbai sitting 0.6 orders/store/night shy of break-even:** Set a 4-week checkpoint; consolidate the lowest-volume store if it stays below `37.1` orders/night.
* **Elevated night refund leakage (`2.72%` vs. `1.81%` Day):** Audit late-night packing accuracy and SKU stockouts before expanding store coverage.

---

## 10. AI Judgment & Verification (M7)

* **Where AI Accelerated the Workflow:** Drafting BigQuery SQL window functions for deduplication and UTC-to-IST parsing, structuring Welch's t-test and 95% CI formulas, and organizing the 1-page CFO memo narrative.
* **How Outputs Were Verified:** Every KPI was cross-reconciled across BigQuery SQL, Power BI DAX measures, and raw CSV totals (confirming `173,726` post-launch orders, `₹95.12M` Net GMV, and `0` unmatched `-R` refund rows).
* **Concrete Errors Caught & Fixed:** Caught a **900-row reconciliation gap** in an earlier M1 table where `is_test = TRUE` (`900` rows) was omitted, corrected a **Week 16 Control transposition** (`1,716` → `1,761`), and removed an erroneous `DD-MM-YYYY` date-format claim after verifying `orders.csv` contains only ISO IST and `Z`-suffixed UTC strings.

---

## Author

**Komal Kumari**
