# Hospital Operations Dashboard (Hackathon Project)

## Problem Statement
Hospitals manage large volumes of patient data daily — admissions, discharges, doctor workload, billing, and outcomes. Without proper visualization, it’s difficult to track KPIs such as bed occupancy, average length of stay (ALOS), and patient outcomes.  
This project aims to build an **interactive hospital operations dashboard** to help administrators and staff monitor performance and make data-driven decisions.

## Solution
We developed a **Google Looker Studio dashboard** that connects to a structured dataset (hospital_data.csv).  
The dashboard provides interactive charts, filters, and drill-down views for departments, demographics, and outcomes.  
It allows hospital staff to analyze patient flow, doctor utilization, and financial metrics in real time.

## KPIs & Features Implemented
- **Bed Occupancy Rate** → % of beds occupied vs total beds  
- **Average Length of Stay (ALOS)** → average days between admission and discharge  
- **Doctor Utilization** → workload percentage per doctor  
- **Admissions & Discharges Trend** → daily, weekly, monthly analysis  
- **Outcome Distribution** → Recovered, Improved, Transferred, Deceased  
- **Cost per Patient** → average billing amount  

## Screenshots
https://lookerstudio.google.com/reporting/e485ab9b-5f3b-406a-b0a5-33bec41a1acd/page/C2mnF

## Data Preparation
- A **synthetic dataset** (`hospital_data.csv`) was created with patient demographics, department, doctor ID, admission/discharge dates, billing, and outcomes.  
- The dataset was uploaded into **Google Sheets**, then connected to Looker Studio for visualization.  

## Replication Steps
1. Open [Google Looker Studio](https://lookerstudio.google.com).  
2. Create a new report.  
3. Connect to the dataset via **Google Sheets** (upload `hospital_data.csv` into Sheets first).  
4. Add charts for Department, Outcomes, Admissions trend, and Doctor Utilization.  
5. Add filters for Department, Branch, Age, Gender.  
6. Save and share the dashboard link.  

## Dataset
- `data/hospital_data.csv` → synthetic dataset used for analysis.  
This shows structured data with patient, doctor, department, and outcome information.




