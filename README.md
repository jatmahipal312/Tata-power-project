# Bengaluru EV Charging Infrastructure — Performance & Expansion Analysis

An executive analytics project evaluating **Tata Power's** EV charging network performance, station utilization, customer demand behavior, and a **98-project financial ROI expansion portfolio** across 18 Bengaluru districts.

## Project Files

| File | Format | Purpose |
| :--- | :--- | :--- |
| `Tata_Power_EV_Infrastructure_Dashboard.xlsx` | Excel Workbook (7 sheets) | End-to-end analytical workbook containing the 4-page executive dashboard (8 charts), 12 master pivot tables, and all 5 underlying datasets. |
| `Tata_Power_EV_Executive_Deck.pptx` | PowerPoint Deck (10 slides) | Senior management presentation summarizing operational performance, demand insights, ROI economics, and a 4-step expansion roadmap. |

## 1. Excel Dashboard Workbook (`Tata_Power_EV_Infrastructure_Dashboard.xlsx`)

The workbook integrates raw operational and financial datasets with an automated analytical layer and executive dashboard views.

### Workbook Structure

| Sheet Name | Rows | Columns | Description |
| :--- | ---: | ---: | :--- |
| `Dashboard` | 94 | 12 | 4-page executive strategy dashboard featuring KPI cards, structured Q&A summaries, and 8 embedded bar charts. |
| `Analysis` | 174 | 12 | Analytical engine containing 12 master pivot tables across all 4 focus areas plus 1 summary chart (Priority Tier CAPEX vs. Annual EBITDA). |
| `roi_bengaluru_districts` | 98 projects | 26 | Proposed expansion portfolio with CAPEX breakdown, Ind AS 116 10-year capitalized leases, annual revenue/OPEX/EBITDA, subsidy eligibility, payback, 5-year ROI, and Priority Tier. |
| `charging_stations` | 65 stations | 7 | Operational station directory across 18 districts and 5 CPOs (`station_id`, `district_name`, `income_tier`, `operator_name`, `plugs_count`, `latitude`, `longitude`). |
| `districts` | 18 districts | 5 | District-level demand forecast (`district_name`, `income_tier`, `projected_evs`, `projected_plugs`, `projected_regular_customers`). |
| `customers` | 8,000 customers | 4 | Registered EV customer profiles (`customer_id`, `income_tier`, `car_model`, `battery_capacity_kwh`) spanning 3 income tiers and 25 EV models. |
| `charging_sessions` | 114,000 sessions | 7 | Transaction-level charging log from Aug 11 to Nov 8, 2024 (`session_id`, `customer_id`, `station_id`, `session_start_time`, `kwh_charged`, `cost_per_kwh`, `total_cost`). |

### Dashboard Pages & Linked Pivot Tables

- **Page 1 — Business & Usage Overview**: Tracks monthly charging volume, tariff-tier revenue alignment, and 5-operator benchmarking (ChargeZone, Ather Grid, BPCL Pulse, Tata Power, Statiq). Linked to **Pivots 1.1–1.3** and 2 charts (Monthly Sessions & Active Customers; Sessions & Energy by Tariff Tier).
- **Page 2 — Station Utilization & Operational Efficiency**: Identifies overutilized hubs needing capacity expansion, underutilized sites needing load optimization, and district-level plug supply gaps. Linked to **Pivots 2.1–2.2** and 2 charts (Existing vs. Projected Plugs Needed; Total Sessions by District).
- **Page 3 — Customer & Demand Behavior**: Analyzes spending and charging intensity across 3 household income tiers, battery capacity bands, and 25 EV car models. Linked to **Pivots 3.1–3.3** and 2 charts (Customers & Sessions by Income Tier; Top 10 EV Models by Energy Charged).
- **Page 4 — Financial Performance & Expansion Strategy (ROI Focus)**: Evaluates all 98 proposed expansion projects by Priority Tier, charger setup, site archetype, and district. Linked to **Pivots 4.1–4.5** and 2 charts (Avg CAPEX & Mean 5-Yr ROI by Charger Type; Mean 5-Yr ROI & Plug Deficit by District).

## 2. Executive Presentation (`Tata_Power_EV_Executive_Deck.pptx`)

A 10-slide presentation prepared for Senior Management, Strategy, and Operations teams.

| Slide | Section | Key Focus |
| ---: | :--- | :--- |
| 1 | Title Slide | Bengaluru EV Infrastructure Performance & Expansion overview. |
| 2 | Business & Usage Overview | Core KPIs: 114,000 sessions, 2,860 MWh delivered, ₹496.9 Lakh revenue, 8,000 active EVs over 89 active operational days. |
| 3 | Pricing & Operator Benchmark | Tariff-tier revenue split showing mid-speed ₹18/kWh driving 47.8% of revenue; 5 CPOs balanced market split (Tata Power: ₹95.15 Lakh). |
| 4 | Station Utilization & Efficiency | Network saturation (1,753.8 sessions/station; 3.28 sessions/plug/day) with top overutilized hubs (#24, #26, #51, #25) vs. underutilized sites (#75, #8, #155, #185). |
| 5 | Customer & Demand Behavior | High-income EVs spend 3.16x more per customer (₹12,979 vs. ₹4,109 Low-Mid); Compact/Mid EVs (25–44 kWh) generate 41.7% of revenue; upside in Nexon EV Max & e-tron 55. |
| 6 | Financial Performance & Payback | Financial comparison across 98 proposed projects showing AC Level-2 (7.4 kW and 22 kW) outperforming DC Fast (50 kW) and DC Ultra-Fast (150 kW) on payback and 5-year ROI. |
| 7 | Cost Drivers & Site Selection | ₹13,921.62 Lakh CAPEX breakdown (Hardware 39.4%, 10-Yr Capitalized Lease 36.0%, Civil & Electrical Infra 24.6%) and top ROI site archetypes (Residential Complexes +61.3%, Bus Depots +51.8%, Offices +48.9%). |
| 8 | Expansion Strategy & Supply Gap | Deploying 54 High-Priority sites (35.8% of CAPEX / ₹4,980 Lakh) yields 58.9% of EBITDA, adds 536 guns, and closes 79% of the 677-plug deficit at +92.9% mean 5-year ROI. |
| 9 | Executive Action Plan | 4-step strategic roadmap: approve 54 High-ROI sites, expand saturated hubs & audit plugs, target high-battery EVs, and defer 37 Low-Priority DC sites. |
| 10 | Sources | Reference list of the 5 CSV datasets (`charging_sessions.csv`, `charging_stations.csv`, `customers.csv`, `districts.csv`, `roi_bengaluru_districts.csv`) and `data_dictionary_Tata_Power.txt`. |

## Key Analytical Highlights

| Metric | Value | Context |
| :--- | :--- | :--- |
| Total Charging Sessions | 114,000 | 89 active operational days (Aug 11 – Nov 8, 2024); Oct peak of 39,606 (+2.6% vs. Sep) |
| Total Energy Delivered | 2,859.77 MWh | 25.09 kWh average per session across 65 operational stations |
| Total Session Revenue | ₹496.94 Lakh | ₹435.91 average revenue per session; ₹17.38/kWh effective tariff |
| Active EV Customers | 8,000 | 100% active base averaging 14.25 sessions per customer |
| Plug Supply Deficit | 677 plugs | 390 existing plugs vs. 1,067 projected plugs needed for 35,200 projected EVs |
| Proposed Portfolio CAPEX | ₹13,921.62 Lakh | 98 projects averaging ₹142.06 Lakh; ₹3,238.53 Lakh annual EBITDA (70.0% margin) |
| Government Subsidy Impact | ₹781.40 Lakh | 55 of 98 projects eligible, reducing mean payback from 4.61 yrs to 4.34 yrs |
| Recommended Phase-1 Rollout | 54 High-Priority sites | ₹4,980.41 Lakh CAPEX, 536 new guns (79% gap closed), 2.59-yr adjusted payback, +92.9% mean 5-yr ROI |

### Charger Economics Comparison (98 Proposed Projects)

| Charger Setup | Projects | Avg CAPEX | Base Payback | Subsidy-Adj. Payback | Mean 5-Yr ROI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| AC Level-2 (7.4 kW) | 27 | ₹74.82 L | 2.38 yrs | 2.21 yrs | +122.8% |
| AC Level-2 (22 kW) | 32 | ₹106.48 L | 3.38 yrs | 3.22 yrs | +54.6% |
| DC Fast (50 kW) | 32 | ₹183.40 L | 6.44 yrs | 6.02 yrs | -20.1% |
| DC Ultra-Fast (150 kW) | 7 | ₹375.05 L | 10.39 yrs | 9.96 yrs | -51.2% |
| **All Projects Portfolio** | **98** | **₹142.06 L** | **4.61 yrs** | **4.34 yrs** | **+41.4%** |

## Data Quality & Methodology Notes

- **Uniform Plug Baseline**: `charging_stations` records a uniform `plugs_count` of `6` across all 65 operational stations. A physical field audit is recommended before committing civil expansion capital.
- **Partial Monthly Windows**: Session data covers August 11–31 (21 days) and November 1–8 (8 days) alongside full September (30 days) and October (31 days) months; full-month throughput averaged ~1,280 sessions/day.
- **Lease Accounting**: Land leases are capitalized over a 10-year term under **Ind AS 116** (`Capitalized_Land_Lease_10yr_Lakh`), representing 36.0% (₹5,015.10 Lakh) of total portfolio CAPEX.

## How to Use

1. Open `Tata_Power_EV_Infrastructure_Dashboard.xlsx` in Microsoft Excel (or LibreOffice Calc) and start on the `Dashboard` tab for the 4-page executive view, then explore `Analysis` for underlying pivot tables and raw tabs for granular records.
2. Open `Tata_Power_EV_Executive_Deck.pptx` in Microsoft PowerPoint (or Google Slides) to present the executive findings, financial comparisons, and 4-step rollout roadmap.
