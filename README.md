# Zippto Night Owl — are late-night orders making or loosing money ?

An end-to-end data analytics investigation into **Zippto's** midnight-to-4 AM grocery delivery launch (**Night Owl**), built using **Google Cloud BigQuery (SQL)** and **Microsoft Power BI**.

### Quick Links
- **Full 7-Page Executive Report (PDF):** [Zippto_Night_Owl_Report.pdf](https://drive.google.com/open?id=14ay55GyvooI2LAMPjSudsR3orwIlimvB)
- **Live Dashboard (Power BI):** [View Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNmE2ZmFkYWYtYzZhZC00ZWIwLTgxOTUtYjVlYmFlY2RjMTEwIiwidCI6Ijg3ZmM5NjI5LWE2MzYtNGMwMy1hYmU5LWE3NmNkMGFiZWI1OSJ9)
- **BigQuery SQL Scripts:** [Google_Bigquery_SQL](./Google%20Bigquery_sql)

---

## 1. Business Context
Zippto launched late-night grocery delivery (midnight to 4 AM IST) across four major cities and ran a randomized experiment waiving the delivery fee for half of its users. Leadership was divided: the **CFO** saw late-night operations as a cash drain, while **Growth** argued that free midnight delivery builds a lasting customer habit. 

The goal of this project was to clean the raw operational data, model true order-level profitability, evaluate the free-delivery experiment, and deliver a clear business recommendation.

---

## 2. Analytical Approach & Workflow
1. **Data Auditing & Cleaning (BigQuery):** Audited the raw order logs for real-world data traps—duplicate records, inconsistent city names, internal QA test orders, cancellations, negative refund entries, and mixed UTC/IST timestamps—to build a single clean analytical view.
2. **Unit Economics Modeling (BigQuery):** Built a full contribution margin waterfall from gross order value down to net revenue, deducting hourly rider payouts, packaging, and fixed overnight dark-store operating costs (accounting for store-nights with zero orders).
3. **A/B Experiment Evaluation (BigQuery):** Verified randomization health and pre-launch balance, measured treatment impact across conversion, frequency, basket size, and margin, and tracked weekly trends to separate genuine habit formation from short-term novelty.
4. **Bonus Deep-Dives (BigQuery):** Tested whether night shoppers order more during the day (daytime halo effect) and projected near-term night demand under a restored delivery fee.
5. **Executive Reporting (Power BI & PDF):** Built an interactive dashboard for city-to-store drill-downs and summarized the full evidence in a 1-page CFO Decision Memo.

---

## 3. Key Analytical Findings (Summary)
*(All detailed tables, SQL verification notes, and exact figures are documented in the [PDF Report](https://drive.google.com/open?id=14ay55GyvooI2LAMPjSudsR3orwIlimvB)*

* **Why Data Cleaning Mattered:** The biggest hidden trap was mixed UTC and IST timestamps from legacy POS systems. Leaving UTC unfixed shifts midnight orders into the prior evening and pulls early-morning orders into the night window—completely distorting night volume, rider costs, and experiment results.
* **Unit Economics Reality:** Night orders are currently unprofitable across every city. Smaller midnight baskets, higher overnight rider payouts, and fixed dark-store overhead combine to push night margins deeply negative. However, losses are heavily concentrated in **Hyderabad and Gurugram**, where low nightly order density cannot absorb fixed store costs, while **Bengaluru and Mumbai** are much closer to break-even.
* **Experiment & Novelty Effect:** Waiving the delivery fee did not attract new night shoppers or increase basket size. While it temporarily boosted repeat order frequency right after launch, that lift decayed steadily week over week until it disappeared completely—proving it was a short-lived novelty spike rather than a durable habit, all while eroding per-user margin.
* **Operational & Halo Insights:** Night orders show a higher on-time rate than daytime orders primarily because of a more relaxed delivery promise, yet they also suffer from noticeably higher refund leakage. Furthermore, both observational and randomized checks refute the idea that night buyers order more during the day.

---

## 4. Final Verdict & CFO Recommendations
**The Verdict:** The CFO is right about the cash burn, and Growth's habit hypothesis does not hold up—**but shutting down Night Owl everywhere would be an overcorrection.** The right move is **selective continuation with fee restoration**:

1. **End Blanket Free Night Delivery Immediately:** Reinstate the standard delivery fee to sharply lower each dark store's nightly break-even threshold without sacrificing long-term demand.
2. **Continue Operations in Bengaluru & Mumbai:** With the delivery fee restored, high-density stores in Bengaluru flip profitable and Mumbai sits right on the edge of break-even, turning the combined operation cash-positive.
3. **Pause or Consolidate Hyderabad & Gurugram:** Both markets remain structurally unprofitable even with delivery fees restored and account for the vast majority of total night losses.

**Key Risks to Manage:**
* *User pushback on removing free delivery:* Test a minimum-order-value waiver instead of blanket free delivery to encourage larger, healthier midnight baskets.
* *Tight margins in Mumbai:* Review store-level performance after four weeks and consolidate low-volume stores if needed.
* *Higher night refunds:* Audit overnight packing accuracy and late-night inventory stockouts in active cities.

---

## 5. Repository Structure
```text
├── README.md                          # Project overview, approach, and executive summary
├── Zippto_Night_Owl_Report.pdf        # Complete 7-page report (M1–M7 + Bonus analyses)
├── Google_Bigquery_sql/               # Reproducible BigQuery SQL scripts (M1–M4 + Bonus)
└── assets/                            # Power BI dashboard preview image
```

---

## 6. A Note on Using AI
AI was used as a productivity assistant to speed up SQL boilerplate (deduplication, timezone conversion, and statistical test queries), draft Power BI DAX logic, and polish the report structure. Every metric was independently cross-verified across BigQuery, Power BI, and the raw dataset. Along the way, direct SQL reconciliation caught and fixed real AI errors—including an omitted group of internal test orders in the cleaning funnel, an assumed date format that didn't exist in the raw data, and a transposed weekly control count in the novelty table.

---

## Author
**Komal Kumari**
