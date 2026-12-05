# CNC Machine Failure & Downtime Cost Analysis

An end-to-end industrial data analytics project analyzing 10,000 CNC machining cycles to identify root causes of unplanned downtime, quantify financial losses, and establish data-driven preventive maintenance thresholds.

![Power BI Executive Dashboard](outputs/04_powerbi_dashboard.png)

## Business Problem & Engineering Context
Unplanned CNC downtime creates direct scrap costs, tool damage, and production bottlenecks. Using the AI4I 2020 Predictive Maintenance dataset (10,000 cycles, 339 failures, 3.39% overall failure rate), this project translates raw sensor telemetry into actionable maintenance policies for production management.

Assuming an average cost of **500 EUR per unplanned failure**, total estimated downtime cost reaches **169,500 EUR** across the observed period.

## Key Engineering & Financial Findings

* **Preventive Tool Replacement Threshold (190–200 Minutes):** Between 0 and 150 minutes of tool wear, the failure rate remains stable at ~2.2% with zero Tool Wear Failures (TWF) or Overstrain Failures (OSF). Above 200 minutes, the failure rate spikes nearly **7x to 15.36%** (and **18.29%** on Low-quality parts). Out of 46 total TWF events, **45 occur past 200 minutes**, along with **70 of 98 OSF events**.
* **Cost Concentration by Product Type:**
  * **Low Quality (L):** 6,000 cycles | 235 failures (3.92%) | **117,500 EUR** (~69% of total cost). Primary failure mode: Overstrain (87 cases, ~89% of all OSF).
  * **Medium Quality (M):** 2,997 cycles | 83 failures (2.77%) | **41,500 EUR**. Primary failure modes: Heat Dissipation (31) and Power Failure (31).
  * **High Quality (H):** 1,003 cycles | 21 failures (2.09%) | **10,500 EUR**. Primary failure modes: Heat Dissipation (8) and Tool Wear (7).
* **Safe Operating Envelope:** Machine operation is stable between **1,500 and 2,400 rpm**. Two critical failure zones were isolated: low speed / high torque (**< 1,450 rpm & > 50 Nm**) and high speed / low torque (**> 2,500 rpm & < 15 Nm**).
* **Data Quality Audit:** Identified a logging anomaly where **18 records** flagged Random Failure (RNF) while the main failure flag remained `0`, plus 24 multi-mode failure events and 9 failures without an assigned root-cause code.

## Visual Highlights

### Failure Mode Distribution
![Failure Modes](outputs/01_failure_modes.png)

### Operating Map: Torque vs. Rotational Speed
![Torque vs RPM](outputs/02_torque_vs_rpm.png)

### Tool Wear Distribution Across Failure States
![Tool Wear Boxplot](outputs/03_tool_wear_boxplot.png)

## Actionable Recommendations
1. **Enforce a Hard Tool-Change Rule at 190–200 Minutes:** Eliminates nearly all TWF and over 70% of OSF without wasting usable tool life on premature replacements.
2. **Prioritize Low-Quality (L) Production Lines:** Focus overstrain monitoring and tool-change compliance on Type L batches to target nearly 70% of total downtime cost.
3. **Cooling & Power Controls for Type M Parts:** Address heat dissipation and power-limit alarms specifically on Medium-quality runs rather than applying a one-size-fits-all policy.
4. **Fix PLC/MES Logging Logic:** Patch the telemetry pipeline so Random Failures (RNF) consistently trigger the primary machine failure flag.

## Tech Stack & Workflow
* **Python (Pandas, Matplotlib):** Data cleaning, anomaly auditing, physics-based feature engineering (`Temp_diff_K`, `Power_W`, `Overstrain_index`), and engineering plots.
* **SQL (SQLite):** Relational database creation (`cnc_logs`), risk-matrix aggregation (`GROUP BY`, `HAVING`, `CASE WHEN`), and financial loss estimation.
* **Power BI (DAX):** Calculated columns (`Wear Bucket`), dynamic KPI measures (`Total Cycles`, `Total Failures`, `Failure Rate %`, `Estimated Cost EUR`), and interactive executive reporting.

## Project Structure
```text
cnc-failure-analysis/
├── data/
│   ├── ai4i2020.csv                # Raw sensor dataset
│   ├── ai4i2020_enriched.csv       # Feature-engineered dataset
│   └── cnc_factory.db              # SQLite database (cnc_logs table)
├── outputs/
│   ├── 01_failure_modes.png
│   ├── 02_torque_vs_rpm.png
│   ├── 03_tool_wear_boxplot.png
│   ├── 04_powerbi_dashboard.png    # Dashboard preview
│   ├── cnc_dashboard.pbix          # Interactive Power BI file
│   └── cnc_dashboard.pdf           # Static executive report
├── src/
│   ├── 01_exploration.ipynb        # EDA, data audit & feature engineering
│   ├── 02_visualization.ipynb      # Engineering plots
│   └── 03_sql_analysis.ipynb       # SQLite queries & cost analysis
└── README.md