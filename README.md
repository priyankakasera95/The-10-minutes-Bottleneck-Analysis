# The 10-Minute Bottleneck Analysis | Quick-Commerce Analytics

## Executive Summary
Engineered a multi-page interactive quick-commerce fulfillment dashboard in Power BI to evaluate regional hub turnaround times, pinpoint SLA delivery lags, and optimize marketing campaign spend efficiency.

---

## Dashboard Highlights & Architecture

### 1. Executive Performance Overview
<img width="1340" height="783" alt="Screenshot 2026-10-06 234508" src="https://github.com/user-attachments/assets/33804cf4-264e-4302-99e7-33eaab2ff67d" />

### 2. Operational Fulfillment & Regional Bottlenecks
<img width="1331" height="787" alt="Screenshot 2026-10-06 234532" src="https://github.com/user-attachments/assets/03ef052e-8e4a-434f-a803-d2c784e925a7" />

### 3. Data Model Architecture (Star Schema)
<img width="1337" height="713" alt="Screenshot 2026-10-06 234640" src="https://github.com/user-attachments/assets/9e056d05-4717-4528-a80f-caa74363e07e" />
---

## Key Outcomes & Business Impact
* **Fulfillment Bottlenecks:** Isolated fulfillment lag variances across regional hubs (+4.4 mins overall lag), contrasting regional bottlenecks against Mumbai’s **82.9% on-time delivery rate**.
* **Marketing Efficiency:** Evaluated campaign ROI vs. budget allocation matrix, maintaining a **2.74x ROAS** across multi-channel campaigns.
* **Customer SLA Tracking:** Tracked hourly delivery variance spikes and inventory shelf-life risk to minimize order delays.

---

## Technical Architecture
* **Tooling:** Microsoft Power BI Desktop
* **Data Modeling:** Star Schema Relational Model (Fact/Dimension Tables & Measure Groups)
* **ETL & Data Transformation:** Power Query
* **Calculations:** DAX Measures (ROAS, Delivery Variance, Conversion Rates, On-Time % Rates)
