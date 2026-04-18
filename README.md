================================================================
  CUSTOMER CHURN ANALYSIS DASHBOARD — POWER BI CAPSTONE PROJECT
================================================================
 
Author        : Aashlesh Panda
Roll Number   : 23051884
Program/Batch : Power BI Project
Submission    : Capstone Project | April 2026
 
----------------------------------------------------------------
PROJECT OVERVIEW
----------------------------------------------------------------
 
This project analyses customer churn behaviour for a telecom
company using Microsoft Power BI. The goal is to identify the
key factors that cause customers to leave, and present those
insights through an interactive, visually rich dashboard.
 
The dataset used is the IBM Telco Customer Churn dataset
(telco_churn_unclean.csv), which contains 7,043 customer
records with 21 attributes including contract type, payment
method, internet service, tenure, and monthly charges.
 
----------------------------------------------------------------
KEY FINDINGS
----------------------------------------------------------------
 
- Real churn rate is 26.54% (1,869 out of 7,043 customers)
- Month-to-month contract customers churn the most
- Fiber optic internet users have the highest churn rate
- Customers paying via Electronic Check churn more than
  those on automatic payment methods
- New customers (0-6 months tenure) are at highest risk
  with a churn rate of 52.94%
- Retained customers and churned customers have similar
  average monthly charges (~$61-$74), meaning price alone
  is not the main churn driver
 
----------------------------------------------------------------
FILES INCLUDED
----------------------------------------------------------------
 
1. Aashlesh_Panda_23051884_PowerBi_Project.pbix
   → Main Power BI dashboard file. Open with Power BI Desktop.
 
2. telco_churn_unclean.csv
   → Raw dataset used for the analysis. Contains 7,043 rows
     and 21 columns of customer data.
 
3. aashlesh_dashboard_bg_v2.png
   → Custom dashboard background image created for this
     project. Applied as canvas background in Power BI.
 
4. README.txt
   → This file. Project overview and instructions.
 
----------------------------------------------------------------
HOW TO OPEN THE PROJECT
----------------------------------------------------------------
 
1. Download and install Power BI Desktop (free) from:
   https://powerbi.microsoft.com/desktop
 
2. Open the file:
   Aashlesh_Panda_23051884_PowerBi_Project.pbix
 
3. If the data does not load automatically:
   - Click Transform Data → Data Source Settings
   - Update the file path to point to telco_churn_unclean.csv
     on your local machine
   - Click Close & Apply
 
----------------------------------------------------------------
DASHBOARD VISUALS
----------------------------------------------------------------
 
1. Total Customers KPI Card       — 7,043 total records
2. Churn Rate % KPI Card          — 26.54% overall churn
3. Retained Customers KPI Card    — 5,174 customers retained
4. Churned Customers KPI Card     — 1,869 customers churned
5. Total Customers by Churn       — Donut chart (Yes/No split)
6. Churned Customers by Contract  — Horizontal bar chart
7. Retained Customers by Risk     — Normal vs High Risk split
8. Churn Rate by Tenure Band      — Bar chart by time period
9. Monthly Charges by Customer    — Existing vs New customers
10. Avg Charges by Churn Status   — Retained vs Churned
11. Churn by Security & Backup    — Add-on service analysis
 
----------------------------------------------------------------
TECH STACK
----------------------------------------------------------------
 
- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions) for calculated measures
- CSV dataset — IBM Telco Customer Churn (public dataset)
- Python (Pillow library) — custom background image creation
 
----------------------------------------------------------------
UNIQUE ASPECTS OF THIS PROJECT
----------------------------------------------------------------
 
- Custom dashboard background with student name and ID
  embedded directly into the image (original design)
- Corrected a common dataset misinterpretation where churn
  rate appeared as 73.46% — identified and fixed to 26.54%
  using proper CALCULATE-based DAX measures
- Color-coded visuals where red = high churn risk,
  green = low churn risk, blue = neutral/retained
- Clean corporate navy and white theme designed from scratch
 
----------------------------------------------------------------
FUTURE IMPROVEMENTS
----------------------------------------------------------------
 
- Integrate a machine learning churn prediction model score
- Connect to a live database instead of a static CSV file
- Add drill-through pages for high-risk customer segments
- Build a monthly trend line to show churn over time
- Add customer lifetime value (CLV) metric per segment
 
----------------------------------------------------------------
DECLARATION
----------------------------------------------------------------
 
I hereby declare that this project is my own original work.
No part of this project has been copied from any other
student, senior, or internet source. All insights and
visualizations have been independently developed.
 
Aashlesh Panda | 23051884 | April 2026
 
================================================================
