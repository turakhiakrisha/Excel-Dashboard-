# E-Commerce Order Performance Dashboard

Interactive Excel dashboard analyzing **891 cleaned e-commerce orders** across products, payment methods, order statuses, and referral channels.

## Overview
Built to transform raw transactional data into an executive-ready reporting tool, surfacing revenue drivers, fulfillment bottlenecks, and customer purchasing behavior at a glance.

## Tools & Dataset
* **Tools:** Microsoft Excel (PivotTables, Connected Slicers, Sparklines, Dynamic Charts, KPI Cards)
* **Dataset:** Online Store Orders (`1,200` raw records cleaned down to `891` valid orders)

## Process
1. **Data Cleaning:** Removed duplicate entries, standardized inconsistent text/date formats, and filtered out invalid rows (`1,200 → 891` records).
2. **Data Modeling & Analysis:** Constructed multiple PivotTables to break down revenue, order volume, and fulfillment rates by product, payment method, and referral source.
3. **Dashboard Design:** Built executive KPI summary cards with trend sparklines alongside bar and pie charts for distribution analysis.
4. **Interactivity:** Linked multi-select slicers across all PivotTables simultaneously for real-time cross-filtering.

## Dashboard Preview
<img width="1108" height="684" alt="Screenshot 2026-11-30 140238" src="https://github.com/user-attachments/assets/3d5fe5a8-751e-4838-afed-05e766396c67" />


## Key Metrics
* **Total Revenue:** $942,360.55
* **Total Orders:** 891
* **Average Order Value (AOV):** $1,057.64
* **Delivered Rate:** 20.1%

## Key Insights & Recommendations
* **Fulfillment Bottleneck:** Only **20.1%** of orders reached *Delivered* status while **22%** were *Cancelled* and **19%** were *Returned* — auditing post-checkout fulfillment and return causes represents the largest opportunity to recover revenue.
* **High-Ticket Purchasing Behavior:** An Average Order Value of **$1,057.64** shows that total revenue is driven by high-ticket electronics and office equipment rather than unit volume, making retention of top-converting channels essential.
* **Top-Performing Drivers:** **Printers** (approx. $155K) led product revenue, **Credit Card** ($209,250.88) was the #1 payment method, and **Instagram** (approx. $210K+) generated the highest referral revenue — prioritizing ad spend on Instagram and ensuring smooth credit card checkout will maximize ROI.

## Technical Takeaway
Designing a multi-chart dashboard required ensuring every slicer was properly mapped via **Report Connections** so all PivotTables updated together without breaking layout alignment.

## Next Steps
* Replicate this dataset analysis in **SQL** and **Python (Pandas)** to compare programmatic data cleaning against spreadsheet workflows.
* Rebuild the dashboard in **Power BI** with automated DAX measures.

