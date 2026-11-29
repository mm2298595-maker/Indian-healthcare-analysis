# 🏥 Healthcare Operations & Patient Analytics Dashboard (Power BI)

An interactive, end-to-end **5-page Power BI Business Intelligence solution** designed to monitor hospital operations, patient demographics, department capacity, financial performance, and clinical care quality.

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Dashboard Architecture & Pages](#-dashboard-architecture--pages)
- [Data Model](#-data-model)
- [Key Metrics & DAX Measures](#-key-metrics--dax-measures)
- [Design & UX Highlights](#-design--ux-highlights)
- [Tools & Technologies](#-tools--technologies)
- [How to Use](#-how-to-use)

---

## 🎯 Project Overview
Healthcare administrators need unified visibility into patient intake, bed utilization, billing efficiency, and post-discharge outcomes. This dashboard transforms raw hospital encounter and patient records into actionable operational insights—helping clinical leaders identify high-readmission conditions, manage emergency surges, and track revenue across insurance providers.

---

## 📊 Dashboard Architecture & Pages

### 1. Executive Summary (`Healthcare Performance Overview`)
* **High-Level KPIs:** Total Patients, Total Encounters, Total Doctors, Total Billing, and Average Billing per encounter.
* **Trend & Intake Analysis:** Monthly encounter and billing trends alongside encounter distribution by Admission Type (*Elective, Emergency, Urgent, Newborn*).
* **Provider & Payer Breakdown:** Doctor rating quality distribution and revenue contribution across major insurance providers.

### 2. Patient Details (`Patient Demographics`)
* **Geographic & Demographic Profiling:** State-level patient distribution map, top 10 cities/areas by patient volume, age-group vs. gender cohorts, and blood group breakdown.
* **Medical Risk & Satisfaction:** Cohort comparison across *High-Risk, Chronic, Readmitted,* and *Mortality* cases, paired with an overall Patient Satisfaction gauge and top-patient drill-down cards.

### 3. Doctors & Departments
* **Resource & Ward Capacity:** Department-level workload analysis, physician specialization distribution, and bed occupancy rates to highlight high-strain clinical units.

### 4. Financial Performance
* **Revenue & Payer Analytics:** Detailed billing performance across departments, treatment categories, and insurance payers using clean executive ledger tables and variance visuals.

### 5. Clinical Quality & Patient Flow
* **Acute Intake & Stay Duration:** Monthly Emergency Rate trends and Length of Stay (LOS) encounter distributions.
* **Readmission & Diagnosis Insights:** Admission-type readmission comparisons, monthly readmission rank shifts (Ribbon Chart), and an ICD-10 Diagnosis Clinical Summary table with conditional data bars and risk gradients.

---

## 🗂️ Data Model
The report is built on a clean **Star Schema** optimized for fast DAX evaluation and accurate cross-filtering:
* **Fact Table:** `encounters` (admission/discharge dates, length of stay, billing amounts, diagnosis codes, satisfaction scores)
* **Dimension Tables:**
  * `patients` (demographics, location, blood group, admission type, clinical risk & readmission flags)
  * `departments` (department names, bed capacity, occupancy metrics)
  * `doctors` (physician profiles, specializations, performance ratings)
  * `Calendar Table` (custom date table supporting chronological sorting and time-intelligence calculations)

---

## 📐 Key Metrics & DAX Measures
* **Operational Volume:** `Total Patients`, `Total Encounters`, `Emergency Encounters`, `Readmitted Patients`
* **Clinical Quality Rates:** `Emergency Rate (%)`, `Readmission Rate (%)`, `Average Length of Stay (LOS)`
* **Financial KPIs:** `Total Billing`, `Average Billing per Encounter`
* **Demographic & Risk Cohorts:** `Male Patients`, `Female Patients`, `Other Patients`, `High-Risk Patients`, `Chronic Patients`, `Mortality Cases`, `Average Satisfaction`

---

## 🎨 Design & UX Highlights
* **Cohesive Visual Identity:** Built around a clean, airy healthcare theme using **Navy (`#113860`)**, **Bright Blue (`#0078D4`)**, and **Burnt Orange (`#D9531E`)** to consistently distinguish standard volume from clinical risk.
* **Interactive Storytelling:** Global **Year**, **Month**, and **Location** slicers synchronized across pages, paired with customized hover tooltips and conditional formatting.

---

## 🛠️ Tools & Technologies
* **Power BI Desktop** (Data Modeling, Visualization, Interactive Reporting)
* **DAX (Data Analysis Expressions)** (Custom KPIs, `CALCULATE` filters, time-intelligence & cohort measures)
* **Power Query (M)** (Data cleaning, standardization, and schema preparation)

---

## 🚀 How to Use
1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open the `.pbix` file in **Power BI Desktop**.
3. Use the top slicer bar (**Year**, **Month**, **Location**) or click any chart element to cross-filter across departments, patient cohorts, and clinical outcomes.

---

## 📸 Dashboard Screenshots
> *Tip: Create a `screenshots/` folder in your repository, export each report page as a `.png` from Power BI, and link them below:*
* `![Executive Summary](screenshots/01_executive_summary.png)`
* `![Patient Demographics](screenshots/02_patient_demographics.png)`
* `![Doctors & Departments](screenshots/03_doctors_departments.png)`
* `![Financial Performance](screenshots/04_financial_performance.png)`
* `![Clinical Quality & Patient Flow](screenshots/05_clinical_quality_patient_flow.png)`
