# EdTech CRM Lead Funnel & Conversion Dashboard - Excel MIS Analytics

## Situation & Task
Education counselling teams often struggle with messy CRM exports, duplicate student entries, and fragmented follow-up tracking across counsellors and lead sources. The goal of this project was to audit **66 raw EdTech student leads** (originally a Think For Education Data Analyst Intern assessment) and build a formula-driven Excel MIS workbook covering data cleaning logs, counsellor conversion rates, chat/call cross-tabs, top courses/states, and an executive dashboard.

## Action (Tech Stack & Workflow)
* **Tools Used:** WPS Office Spreadsheets / Microsoft Excel, Formulas (`COUNTIF`, `COUNTIFS`, `IF/OR/AND`, `RANK`, `TRIM`/`PROPER`), Pivot Tables, Native Charts
* **Data Quality & Audit Trail:**
  * Profiled all **66 records** across 9 fields, flagging **4 placeholder/test names** (Records `9, 21, 33, 34`) and **2 category-course mismatches** (Records `48, 66`) without overwriting raw entries.
  * Classified duplicates into **36 Unique**, **24 Duplicate**, and **6 Review** records using reproducible rule-based flags.
* **Funnel, Counsellor & Geographic Analysis:**
  * Built automated summaries for counsellor conversion rates, chat/call follow-up flags, channel conversion rates, and composite `RANK` keys for Top 5 states and courses.
  * Created an executive **Dashboard** tab with KPI cards and visual breakdowns for counsellor volume, conversion rate, source share, and lead status.

## Result & Key Insights
* **Overall Funnel & Follow-Up Backlog:** Recorded **6 converted leads (9.1% conversion rate)** out of **66 total leads**, with **47 open leads (71.2%)** still needing active follow-up.
* **Counsellor & Channel Performance:** **Anjali** led counsellor conversion at **12.5%** (16 leads), while **Facebook** and **Instagram** achieved the strongest conversion rates (**15.4%** each) compared to **Website (0.0%)** on similar lead volumes.
* **Demand & CRM Recommendations:** **Telangana** led lead volume (with **General Education Counselling** at **29 leads**, **6.9%** conversion), prompting recommendations to run a high-intent follow-up sprint, audit Website forms, and enforce CRM validation rules.

## Repository Structure
* `EdTech_CRM_Lead_Funnel_Dashboard.pdf` - Multi-sheet exported workbook covering the Dashboard, Data Cleaning Log, Counsellor Analysis, Chat-Call Analysis, Conversion Analysis, Course & State Analysis, and Methodology/Executive Summary
