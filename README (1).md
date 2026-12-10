# Marketing Insights – Executive Summary Dashboard Replication & Data Audit

## Overview
This repository presents a replication of the **Marketing Insights – Executive Summary** dashboard (originally modeled after an Improvado cross-channel analytics interface), developed as part of a technical assessment.

Beyond achieving high visual fidelity across executive KPI cards, time-series trendlines, and hierarchical performance breakdown tables, this project includes a **data integrity and business logic audit** identifying mathematical anomalies, unit-scaling mismatches, and reporting discrepancies present in the original reference dashboard.

---

## Deliverables & Repository Structure
* `README.md` — Project documentation, dashboard breakdown, and data quality audit findings.
* `marketing_insights_dashboard.html` *(or `index.html`)* — Standalone interactive web dashboard replicating the layout, typography, KPI cards, sparklines, monthly trend chart, and performance tables from the reference screenshot.
* `powerbi_tables/` — Clean, structured CSV datasets prepared for Business Intelligence ingestion (Power BI, Looker Studio, Tableau):
  * `kpis.csv` — Top-level executive summary metrics and period-over-period deltas.
  * `channel_performance.csv` — Aggregated impressions, percentage change (`% Δ`), and CTR across marketing channels.
  * `source_performance.csv` — Platform-level breakdown across ad servers and advertising networks.
  * `campaign_performance.csv` — Granular campaign-level impressions and CTR metrics.
  * `monthly_impressions_by_channel.csv` — 12-month time-series dataset tracking channel impression trends.

---

## Dashboard Architecture
1. **Global Filter Bar:** Dimensional selectors for *Data Source*, *Channel*, *Campaign*, *Ad Set*, and date range (`Jan 1, 2023 – Mar 31, 2023`).
2. **Executive KPI Cards (8 Core Metrics):**
   * **Spend:** `$36.00M` (`▲ $491.79K`)
   * **CPM:** `$405K` (`▲ $1.28K`)
   * **CTR:** `10.5%` (`▲ 0.08%`)
   * **CPC:** `$4K` (`▼ $-18.34`)
   * **Video Views:** `93K` (`▲ 993.0`)
   * **Impressions:** `89.0K` (`▲ 937.0`)
   * **Conversions:** `791` (`▲ 36.0`)
   * **Conversion Rate:** `9.8%` (`▲ 0.27%`)
3. **Cross-Channel Monthly Trend Chart:** Multi-series line chart tracking monthly impressions (`Jan` through `Dec`) across **Programmatic**, **Paid Search**, **Paid Social**, and **Organic**.
4. **Hierarchical Performance Tables:**
   * **Channel Performance:** *Programmatic*, *Paid Search*, *Paid Social*, and *Organic*.
   * **Data Source Performance:** *Amazon Ad Server (Sizmek)*, *StackAdapt*, *LinkedIn Ads*, *Facebook*, *Google Display & Video 360*, *Bing Ads (Microsoft Advertising)*, and *Google Search Ads 360*.
   * **Campaign Performance:** Campaign-level impressions and CTR performance tracking.

---

## Data Quality & Business Logic Audit
To support diagnostic analysis, exact values from the reference screenshot were preserved in the replication. Reviewing these figures reveals several critical data pipeline and visualization issues:

1. **Severe CPM & Unit-Scaling Distortion:** Total Spend (`$36.00M`) divided by Total Impressions (`89.0K`) produces an internally consistent mathematical CPM of `~$405K` (`$36,000,000 / 89,000 × 1,000`). However, standard digital media CPM benchmarks typically range from `$5` to `$30`, indicating a severe unit-scaling error in the underlying ETL pipeline (e.g., spend recorded in cents or impressions truncated).
2. **KPI Card vs. Time-Series Aggregation Mismatch:** The top-level Impressions KPI card displays `89.0K` total impressions, whereas the monthly line chart scales into the millions per month (with Programmatic peaking near `12.5M` in August)—representing a >100x discrepancy between widgets.
3. **Date Slicer vs. Chart Axis Conflict:** The global date filter specifies Q1 (`Jan 1, 2023 – Mar 31, 2023`), while the time-series chart renders full-year data from `Jan` through `Dec`.
4. **Unrealistic Uniform CTR (~10.5%):** CTR values across all channels and ad platforms cluster tightly around `10.0%–10.97%`. While plausible in branded Paid Search, a ~10% CTR across Programmatic and Display placements strongly suggests synthetic test data or duplicated click events.
5. **Misleading Conditional Formatting on CPC:** The CPC delta (`▼ $-18.34`) is formatted in **red**. In paid media performance, a decrease in Cost Per Click represents positive cost efficiency and should be highlighted in **green**.
6. **Incomplete Data Source Summation:** The sum of impressions across the seven listed sources in *Data Source Performance* (`37.4K`) accounts for less than half of the `89.0K` total impressions reported in the executive KPI card, indicating unshown data sources or inconsistent filtering logic.

---

## How to View & Deploy
* **Local Preview:** Open `marketing_insights_dashboard.html` directly in any modern web browser.
* **GitHub Pages Hosting:**
  1. Ensure the main dashboard file is named `index.html` (or keep `marketing_insights_dashboard.html` and reference its path).
  2. Navigate to **Settings > Pages** in this repository.
  3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save** to generate a live public URL.
