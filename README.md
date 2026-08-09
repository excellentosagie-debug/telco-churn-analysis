# Telco Customer Churn Analysis

**AnalystLab Africa — Data Analytics Internship (Week 1)**
**Analyst:** Ogbeiwi Osamudiamen

## Overview
This project investigates customer churn for a telecom company (ABC Communications Ltd, 
a case study client) using the Telco Customer Churn dataset. The goal is to identify 
key churn drivers and provide data-backed recommendations to reduce customer attrition.

## Dataset
[Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) 
— 7,043 customer records, 21 features (demographics, account info, services subscribed, 
billing, and churn status).

## Key Findings
- Overall churn rate: **~26.5%**
- **Contract type** is the strongest churn predictor — month-to-month customers churn 
  far more than 1-year/2-year contract holders.
- **Fiber optic** internet customers churn at nearly a 1:1 ratio, the highest of any 
  internet service type.
- Churned customers pay a **higher median MonthlyCharges** (~$79) than retained 
  customers (~$65).
- New customers (low tenure) are the highest-risk group for churn.

## Recommendations
1. Incentivize month-to-month customers to switch to longer contracts.
2. Investigate and improve the Fiber optic customer experience.
3. Build a structured onboarding program for the first 90 days.
4. Encourage migration to automatic payment methods.
5. Bundle value-added services for higher-paying customers.
6. Set up ongoing churn monitoring.

## Tools Used
Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## Files
- `telco_churn_analysis.ipynb` — full analysis notebook
- `Business_Understanding_Report.docx` — business understanding writeup
