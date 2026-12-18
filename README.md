# Diabetes Clinical Trial Data Analytics

![Excel KPI Dashboard](images/dashboard.png)

## 1. Objective
To analyze global diabetes clinical trials from ClinicalTrials.gov and evaluate overall trial volume, patient enrollment scale, completion rates, and halted study trends.

## 2. Dataset & Scale
* **Source:** ClinicalTrials.gov (public clinical trial registry)
* **Total Trials:** **583 clinical trial records**
* **Total Patients Enrolled:** **1,099,378 patients** (~1.10M)

## 3. Tools & Workflow
* **Data Cleaning — Python (Pandas):** Cleaned and standardized raw clinical trial records, handling missing values and preparing structured datasets for analysis.
* **Exploratory Data Analysis — MySQL:** Queried the cleaned dataset using `GROUP BY`, `CASE WHEN`, and `DENSE_RANK()` to evaluate trial completion metrics, phase distributions, and sponsor performance.
* **Visualization — Microsoft Excel:** Built an interactive KPI dashboard using Pivot Tables, dynamic formulas, and charts (`Dashboard`, `Pivot Analysis`, and `charts` tabs).

## 4. Key Metrics & Insights
* **High Completion Rate:** **74.8%** of the 583 analyzed diabetes clinical trials reached completion.
* **Zero Halted Rate:** **0.0%** halted rate across the cleaned dataset.
* **Substantial Patient Reach:** Total enrollment across these 583 studies exceeds **1.09 million patients (1,099,378)**, highlighting strong clinical research scale.

## 5. Repository Structure
* `clinical_data.py` — Data cleaning & preprocessing script (Pandas)
* `clinical_data.sql` — MySQL analytical queries
* `clinical_data.xlsx` — Interactive Excel KPI dashboard
* `images/` — Dashboard screenshot (`dashboard.png`)
