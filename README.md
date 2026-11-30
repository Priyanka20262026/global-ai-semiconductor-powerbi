# Global AI Semiconductor (MEMS, PHOTONICS, DATA CENTER) Supply Chain Telemetry — Power BI Dashboard (2026)

## Project Overview
An interactive, two-page Power BI executive dashboard analyzing **10,000 global semiconductor manufacturing facilities** across 9 countries and 10 major companies in the 2026 AI chip supply chain. The report evaluates wafer production capacity, manufacturing yield, High-Bandwidth Memory (HBM) adoption, advanced packaging bottlenecks, lithography equipment lead times, and geopolitical supply chain vulnerability.

---

## Business Problem Statement
AI hardware demand has pushed global semiconductor fabs and advanced packaging plants near maximum capacity while concentrating critical production in geopolitically sensitive regions. Supply chain leaders need a centralized view to answer:
- How is global wafer capacity distributed across companies, countries, HBM memory specs, and facility roles?
- How do manufacturing yield and capacity utilization vary across process nodes (`2nm`–`28nm`) and technology tiers?
- Where are the most severe delays in advanced chip packaging and lithography equipment procurement?
- Which countries, export tiers, and AI accelerator families carry the highest supply chain vulnerability?

---

## Tools & Technologies Used
- **Microsoft Power BI Desktop** — Data modeling, DAX measures, and interactive visualization
- **Power Query (M)** — Data cleaning, formatting, and transformation
- **DAX (Data Analysis Expressions)** — Dynamic KPI and conditional risk calculations
- **CSV Dataset** — `global_ai_semiconductor_supply_chain_enriched_2026.csv` (10,000 rows, 29 original columns)

---

## Data Cleaning & Preparation (Power Query)
- **Removed Bloat Columns:** Dropped `cot_semiconductor_risk_rationale` (10,000 long non-English text blocks) and `confidence_score` (model metadata) to optimize file size and performance.
- **Deduplication Check:** Applied `Remove Duplicates` on the primary key (`facility_id`) to ensure 10,000 unique facility records.
- **Clarified Placeholder Values:** Replaced `"None"` in `hbm_integration_spec` (1,519 rows with `0.00 TB/s` bandwidth) with `"No HBM"` for clarity.
- **Fixed Percentage Scaling:** Divided `capacity_utilization_pct`, `die_yield_pct`, and `water_recycling_rate_pct` by `100` and formatted them as Percentages so values display accurately (e.g., `93.9%` instead of `9,390%`).
- **Standardized Text Labels:** Replaced underscores (`_`) with spaces across 7 categorical columns for executive-ready chart labels.
- **Solved Text-Sorting Trap:** Created a hidden numeric helper column (`Process Node Sort`) stripped of `"nm"` and sorted `process_node_nm` by it so charts display in true technical order (`2nm` → `28nm`) rather than alphabetically (`12nm, 28nm, 2nm`).

---

## Data Model & DAX Measures
Because all 10,000 records share a single granularity (one row per unique `facility_id` primary key) representing a 2026 point-in-time snapshot, a **clean single-table model** (`SupplyChain_Facilities`) paired with a dedicated **`_Measures`** folder was used for speed and simplicity.

### Core DAX Measures
1. `Total Facilities = COUNTROWS(SupplyChain_Facilities)` → **10,000**
2. `Total Monthly Wafer Capacity = SUM(SupplyChain_Facilities[monthly_capacity_wafers])` → **550.1M wafers/month**
3. `Avg Capacity Utilization % = AVERAGE(SupplyChain_Facilities[capacity_utilization_pct])` → **93.9%**
4. `Avg Die Yield % = AVERAGE(SupplyChain_Facilities[die_yield_pct])` → **80.3%**
5. `Avg Packaging Backlog (Weeks) = AVERAGE(SupplyChain_Facilities[packaging_backlog_weeks])` → **21.6 weeks**
6. `Avg Vulnerability Score = AVERAGE(SupplyChain_Facilities[supply_chain_vulnerability_score])` → **57.5 / 100**
7. `High-Risk Facilities` (`supply_chain_vulnerability_score >= 70`) → **2,095 facilities**
8. `% Critical Priority Facilities` (`Priority Tier 1 Critical` share) → **46.1%**

---

## Dashboard Features

### Page 1: Supply Chain Overview
![Supply Chain Overview](images/page1_supply_chain_overview.png)
- **4 Headline KPI Cards:** Total Facilities, Total Monthly Wafer Capacity, Avg Capacity Utilization %, and Avg Die Yield %.
- **Interactive Slicers:** Dropdown filters for Company and Country.
- **6 Core Visuals:** Monthly Wafer Capacity by Company, Monthly Wafer Capacity by Country, Total Facilities by Facility Type (Donut), Average Die Yield % by Process Node (`2nm`–`28nm`), Monthly Wafer Capacity by HBM Spec (Treemap), and Wafer Capacity & Utilization by Tech Tier (Combo Chart).

### Page 2: Supply Chain Analysis (Bottlenecks & Risk)
![Supply Chain Analysis](images/page2_supply_chain_analysis.png)
- **4 Risk & Bottleneck KPI Cards:** Avg Packaging Backlog (Weeks), Avg Vulnerability Score, High-Risk Facilities, and % Critical Priority Facilities.
- **Interactive Slicers:** Allocation Priority, Export Restriction Tier, and AI Accelerator Family.
- **4 Diagnostic Visuals:** Avg Packaging Backlog (Weeks) by Packaging Type, Avg Vulnerability Score by Country, Avg Equipment Lead Time (Months) by Lithography Tech, and an AI Accelerator Risk & Priority Breakdown Table.

---

## Key Business Insights
1. **High Geographic & Corporate Risk Concentration:** South Korea, the USA, and Taiwan hold **83.7%** of global wafer capacity, while **Taiwan alone accounts for 77.5%** (`1,623`) and **TSMC accounts for 74.8%** (`1,567`) of all high-risk facilities (score 70+).
2. **Advanced Packaging Bottleneck:** `Foveros-3D` (**28.2 weeks**), `CoWoS-S` (**28.0 weeks**), and `CoWoS-L` (**28.0 weeks**) cover **68.2%** of all facilities and experience **4.6x longer queues** than `Standard FlipChip` (**6.1 weeks**).
3. **Leading-Edge Yield Cliff:** Average die yield drops **34 percentage points** from mature `12nm` (**94.2%**) to cutting-edge `2nm` (**60.3%**), even as `2nm` fabs operate at **96.1% utilization**.
4. **Lithography Concentration & Lead Times:** **ASML supplies 96.7%** of lithography tools, and `High-NA EUV` machines carry an average lead time of **30.9 months**—more than double `DUV Dry` (**14.5 months**).
5. **NVIDIA Concentration in Tier 1 Allocation:** Facilities targeting **NVIDIA Blackwell GB200** and **Hopper H100/H200** represent **49.1%** of all sites, **78.3%** of Tier 1 Critical allocations, and **65.0%** of all high-risk facilities.
6. **Pervasive Export Controls:** **87.2%** of facilities fall under `Strict ITAR BIS Control` (avg. vulnerability **60.3** vs. **35.7** for unrestricted sites).

---

## Transferability to Specialty Semiconductor Sectors (MEMS & Photonics)
While this dataset models AI logic and memory manufacturing, the underlying Power BI architecture—tracking **wafer capacity, capacity utilization, die yield, defect density, equipment lead times, and packaging backlogs**—is directly transferable to specialty semiconductor environments, including **MEMS (Micro-Electro-Mechanical Systems)** and **Silicon Photonics** foundries.

---

## How to Use This Project
1. Download `dashboard/Global_AI_Semiconductor_Supply_Chain.pbix`.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the dropdown slicers on both pages to explore specific companies, countries, export tiers, or AI accelerator families.
