# India UPI Digital Payments Analytics (FY24–FY27 YTD)

An interactive 6-page (+ tooltip) Power BI dashboard analyzing India's Unified Payments Interface (UPI) ecosystem using public monthly data from **NPCI** and **RBI**. Built in Power BI's text-based project format (`.pbip`), it turns 91 raw, inconsistently formatted government Excel files into clear answers on growth, merchant QR targeting, app/bank concentration, reliability, and seasonality.

📄 **[Read the Full Case Study (PDF/Doc)](https://drive.google.com/file/d/1O3dS_gc7CsbGaCielhhnluMyIyBbQYzD/view?usp=sharing)**

---

## Key Findings

* **Volume-Led Growth (Apr 2023–Nov 2026):** Across **749.29 Bn** transactions worth **~1,010 Lakh Cr** (`₹1.35K` avg ticket size), volume grew faster than value every financial year (FY25: `+41.74%` vs. `+30.32%`; FY26: `+30.00%` vs. `+20.59%`; FY27 YTD: `+22.83%` vs. `+18.87%`), steadily lowering average payment size.
* **Merchant QR Priorities (Dec 2025–Nov 2026, excl. Jul 2026):** Across **129.77K Mn** merchant payments worth **5.23M Cr** (`₹403.40` avg ticket size), **Groceries & supermarkets** (`0.91M Cr`) leads by value, followed by **Debt collection agencies** (`0.77M Cr`) and **Securities brokers** (`0.74M Cr`).
* **Market Concentration & Reliability (Dec 2025–Nov 2026):**
  * **Apps (TPAPs):** Top 3 hold **88.15%** of app volume (PhonePe `46.73%`, Google Pay `33.36%`, Paytm `8.06%`). Top 5 hold **93.91%**.
  * **Remitter Banks:** Top 3 hold **39.21%** of bank volume (State Bank of India `25.58%`, HDFC Bank `6.84%`, Bank of Baroda `6.79%`). Top 5 hold **50.74%**.
  * **Declines:** **89.15%** approved, **10.35%** business declines (customer/account issues), **0.21%** technical declines, and **~0.29%** other/residual.
* **Seasonality (Apr 2023–Nov 2026):** Monthly averages peak in **October** and **March** and dip in **February**, with latest November 2026 volume easing `-2.95%` MoM. *(Monthly totals do not show daily or hourly server peaks.)*

---

## Dashboard Preview


### Executive Summary
![Executive Summary](screenshots/Executive_Summary.png)

### Growth & Seasonality
![Growth and Seasonality](screenshots/Growth_and_Seasonality.png)

### Competitive Landscape
![Competitive Landscape](screenshots/Competetive_Landscape.png)

### Merchant Spending
![Merchant Spending](screenshots/Merchant_Spending.png)

### Bank Performance & Deep Dive
![Bank Performance](screenshots/Bank_Performance.png)
![Bank Deep Dive](screenshots/Bank_Deep_Dive.png)

---

## What Was Built (End-to-End Pipeline)

1. **Data Ingestion:** Consolidated **91 raw monthly Excel files** from NPCI and RBI across 4 domains: ecosystem totals, merchant categories (MCC), UPI apps (TPAPs), and top-50 remitter banks.
2. **Data Cleaning (Power Query):** Stripped stray formatting symbols (`#`, `*`, `%`, commas), standardized dates, excluded the incompatible **July 2026** merchant file, and merged duplicate entity names (e.g., `"GooglePay"` → `"Google Pay"`, `"BANDHAN BANK LIMITED"` → `"Bandhan Bank"`).
3. **Star Schema Data Model:** Linked all 4 fact tables to shared dimension tables (*Date*, *Bank*, *Merchant Category*, *UPI App*) and fixed a reversed date relationship that previously broke FY filtering.
4. **DAX Time Intelligence:** Created measures for totals, average ticket size, rankings, market shares, YoY % / MoM %, 3-month rolling averages, and Approved / BD / TD / Residual %. Handled partial-year FY27 YTD (Apr–Nov 2026 vs. Apr–Nov 2025) and anchored latest-month KPIs to populated dates.
5. **Interactive UI (`.pbip` / PBIR):** Designed a dark fintech theme (`#0B0B0D` canvas, `#141416` cards, `#FF7A1A` accent) with left sidebar navigation, Volume/Value & MoM/YoY toggles, a global *Reset Filters* bookmark, a custom hover tooltip card, a right-click *Bank Deep Dive* drill-through, and page-specific source/date footers.

---

## Repository Structure

```text
india-upi-payments-analysis/
├── india_upi_payments_analysis.pbip
├── india_upi_payments_analysis.Report/
├── india_upi_payments_analysis.SemanticModel/
├── screenshots/
│   ├── executive_summary.png
│   ├── growth_seasonality.png
│   ├── competitive_landscape.png
│   ├── merchant_spending.png
│   ├── bank_performance.png
│   └── bank_deep_dive.png
├── .gitignore
└── README.md
