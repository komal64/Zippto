# Zippto Night Owl — are late-night orders making or loosing money ?

An end-to-end data analytics investigation into **Zippto's** midnight-to-4 AM grocery delivery launch (**Night Owl**), built using **Google Cloud BigQuery (SQL)** and **Microsoft Power BI**.

### Quick Links
- **Full 7-Page Executive Report (PDF):** [Zippto_Night_Owl_Report.pdf](https://drive.google.com/open?id=1mJ9lkAkadA0-x29a0OcAkFZK4j9A_L0d)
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
*(All detailed tables, SQL verification notes, and exact figures are documented in the [Analysis PDF Report](https://drive.google.com/open?id=1mJ9lkAkadA0-x29a0OcAkFZK4j9A_L0d)*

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
Zippto/
├── README.md                              # Project overview, methodology, and executive summary
├── Zippto_dashboard.pbix                  # Power BI Desktop source file (root copy)
├── Google Bigquery_sql/                   # Reproducible BigQuery SQL scripts
│   ├── Delivered_Orders                   # Master cleaned & IST-normalized delivered orders view
│   ├── Night_store_cost                   # Fixed overnight store cost table (56 nights × 16 stores)
│   ├── M1 Data Quality                    # Deduplication, UTC→IST, city standardization & audit queries
│   ├── M2 Unit Economics                  # Contribution margin build-up by hour band, city & store
│   ├── M3 Q1-Q12                          # Verified queries for all 12 business questions
│   ├── M4 Experiment Readout              # SRM, balance checks, treatment effects & novelty decay
│   └── Bonus Queries                      # Daytime halo test & W17–W20 demand forecast
├── Power_BI Dashboard/                    # Power BI assets
│   ├── Dashboard Image.png                # Static dashboard preview image
│   └── Zippto_dashboard.pbix              # Power BI Desktop source file
└── Zippto Night Owl Report/               # Final executive report
    └── Zippto Night Owl Report.pdf        # Complete 7-page post-launch report (M1–M7 + Bonus)

---

```
## 6. A Note on Using AI
AI was used as a productivity assistant to speed up SQL boilerplate (deduplication, timezone conversion, and statistical test queries), draft Power BI DAX logic, and polish the report structure. Every metric was independently cross-verified across BigQuery, Power BI, and the raw dataset. Along the way, direct SQL reconciliation caught and fixed real AI errors—including an omitted group of internal test orders in the cleaning funnel, an assumed date format that didn't exist in the raw data, and a transposed weekly control count in the novelty table.

## How to Reproduce the SQL Analysis (BigQuery & Other SQL Tools)

If you want to run or adapt the queries in [`Google Bigquery_sql`](./Google%20Bigquery_sql), follow the environment structure and step-by-step setup below.

### A. My BigQuery Environment Structure

All SQL queries were developed and tested in **Google Cloud BigQuery (Standard SQL)** using a single dataset named `Zippto`:

```text
<your-gcp-project-id>
└── Zippto (Dataset)
    ├── Raw Tables (Uploaded from CSV / JSON)
    │   ├── Orders                  # Raw 16-week order log (340,249 rows)
    │   ├── Users                   # User-level A/B experiment assignment (42,000 users)
    │   ├── Stores                  # Store master & night-enabled flags (16 night stores)
    │   └── Cost_Rider_By_Hour      # Hourly rider payout schedule (Day Peak, Shoulder, Night)
    └── Derived Views / Tables (Created by SQL scripts)
        ├── Delivered_Orders        # Cleaned, deduplicated, IST-normalized delivered orders (316,981 rows)
        └── Night_store_cost        # Store-night fixed overhead table (₹2,300/store/night × 56 nights)
```
### B. Step-by-Step Setup in Google Cloud BigQuery

1. **Open BigQuery:** Go to the [Google Cloud Console](https://console.cloud.google.com/bigquery) and create or select a project (the **BigQuery Sandbox** is free and requires no credit card).
2. **Create the Dataset:** Click the three dots next to your project ID → **Create dataset** → name it `Zippto` → choose your preferred region (e.g., `asia-south1` / Mumbai) → **Create**.
3. **Upload the Raw Files:** Click the three dots next to `Zippto` → **Create table** → set **Source** to **Upload (CSV)** and enable **Auto detect** schema for each raw file (`Orders`, `Users`, `Stores`, `Cost_Rider_By_Hour`).
4. **Run the Cleaning Script First:** Open the cleaning script from [`Google Bigquery_sql`](./Google%20Bigquery_sql) in a new BigQuery query tab, replace the project/dataset prefix with your own (e.g., `` `your-project.Zippto.Orders` ``), and run it to create the `Delivered_Orders` view.
5. **Create the Fixed Store Cost Table:** Run the `Night_store_cost` script so fixed overnight store costs are allocated across all active store-nights (including any zero-order nights).
6. **Run Downstream Analysis Queries:** Execute the Unit Economics (M2), Business Questions (M3), Experiment Readout (M4), and Bonus scripts in any order—they all query directly from `Delivered_Orders` and `Night_store_cost`.

### C. Running These Queries in Other SQL Software (PostgreSQL, MySQL, DuckDB, Snowflake)

The core logic (CTEs, window functions, joins, and aggregations) is standard ANSI SQL, so it transfers easily to other SQL engines. If you run the scripts outside BigQuery, adjust these four dialect-specific items:

| Feature | BigQuery Syntax (Used Here) | Equivalent in PostgreSQL / DuckDB / MySQL |
| :--- | :--- | :--- |
| **Table Identifiers** | Backticks: `` `project.Zippto.Orders` `` | Double quotes (`"Orders"`) in Postgres/DuckDB, or plain `Orders` in MySQL |
| **Timezone Conversion** | `DATETIME(TIMESTAMP(created_at), 'Asia/Kolkata')` | **Postgres/DuckDB:** `created_at::timestamptz AT TIME ZONE 'Asia/Kolkata'`<br>**MySQL:** `CONVERT_TZ(created_at, '+00:00', '+05:30')` |
| **Safe Division** | `SAFE_DIVIDE(a, b)` | `a / NULLIF(b, 0)` *(works across Postgres, MySQL, DuckDB, Snowflake)* |
| **String Cleanup** | `REPLACE(order_id, '-R', '')` | Same (`REPLACE`) across all major SQL dialects |

> **Tip for local runs:** **DuckDB** is the fastest zero-setup alternative—you can query the raw CSV files directly from your laptop without uploading them to a cloud warehouse.

---

## Author
**Komal Kumari**
