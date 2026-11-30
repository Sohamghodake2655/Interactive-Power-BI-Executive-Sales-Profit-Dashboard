# Data Analytics & Business Intelligence Portfolio Projects

This repository documents two end-to-end analytics deliverables built from raw datasets:
1. **Interactive Power BI Executive Sales & Profit Dashboard** (`superstore_sales (1).csv`)
2. **Telco Customer Churn & Cohort Retention Analysis** (`telco_customer_churn.csv`)

---

## Project 1: Interactive Power BI Executive Sales & Profit Dashboard

### Overview
Transforms raw Superstore order records (**10,800** raw rows in `superstore_sales (1).csv`) into a cleaned **9,994-row** analytical dataset (excluding **806** trailing non-order/blank rows) spanning **2015-01-03** to **2018-12-30**.

### Headline KPIs (2015–2018)
- **Total Sales:** `$2,297,200.86`
- **Total Profit:** `$286,397.02`
- **Overall Profit Margin:** `12.47%`
- **Distinct Orders:** `5,009` (`37,873` units sold)

### Star Schema & DAX Measures
- **Fact Table:** `Fact Orders` (`Row ID` grain, `9,994` cleaned rows)
- **Dimension Tables:** `Dim Date` (`Date` key, marked as Date Table), `Dim Customer` (`Customer ID` key, `793` customers), `Dim Product` (`Product ID` key, `1,862` products)
- **Key DAX Measures:**
  - `Total Sales = SUM('Fact Orders'[Sales])`
  - `Total Profit = SUM('Fact Orders'[Profit])`
  - `Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)`
  - `YoY Sales Growth %` via `SAMEPERIODLASTYEAR('Dim Date'[Date])`
  - Discount impact measures (`Discounted Sales`, `Non-Discounted Profit`, `Discounted Profit`) and Top-N product ranking (`Product Profit Rank`, `Top 5 Products Profit`)

### Key Findings
- **Category & Sub-Category:** `Technology` leads profit (`$145,454.95`, `17.40%` margin), whereas `Furniture` has a thin `2.49%` margin (`$18,451.27` profit) due to losses in `Tables` (`-$17,725.48`, `-8.56%` margin) and `Bookcases` (`-$3,472.56`, `-3.02%` margin).
- **Discount Impact:** `0%` discount orders generate `$320,987.60` profit (`29.51%` margin), whereas discounts of `30%` and above turn net profit negative across tiers (led by `70%` discounts at `-$40,075.36`).

---

## Project 2: Telco Customer Churn & Cohort Retention Analysis

### Overview
Analyzes **7,043** customer records from `telco_customer_churn.csv` (`1,869` churned, `5,174` retained), normalizing `TotalCharges` for **11** zero-tenure (`tenure = 0`) new customers to `$0.00`.

### Baseline Metrics
- **Baseline Churn Rate:** `26.54%` (`73.46%` retention rate)
- **Average Monthly Charges:** `$64.76` (Median: `$70.35`, Range: `$18.25–$118.75`)
- **Average Tenure:** `32.37` months

### Cohort, Segment & Risk Highlights
- **Tenure Cohorts:** Churn decreases from **47.44%** in `0-12 Months` (`1,037 / 2,186` churned) to **28.71%** in `13-24 Months` and **6.61%** in `61-72 Months`.
- **Contract & Billing:** `Month-to-month` contracts churn at **42.71%** vs. **11.27%** (`One year`) and **2.83%** (`Two year`). `Electronic check` users churn at **45.29%** vs. **15.24%** (`Credit card (automatic)`).
- **High-Risk Service Tier:** `Fiber optic` customers **without Tech Support** churn at **49.37%** (`1,101 / 2,230`, avg monthly charge `$87.74`) vs. **22.63%** (`196 / 866`) for `Fiber optic` customers **with Tech Support**.

### Strategic Retention Recommendations
1. **First-Year Onboarding & Conversion (0–12 Months):** Run 30/60/90-day onboarding check-ins and offer annual-plan incentives during the first 12 months.
2. **Fiber Optic Tech Support Bundling:** Bundle or trial Tech Support on high-charge fiber plans to address the `49.37%` unassisted churn rate.
3. **Auto-Pay Migration:** Incentivize `Electronic check` customers to switch to automatic credit card or bank transfer bi
