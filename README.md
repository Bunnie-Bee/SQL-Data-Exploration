# SQL-Data-Exploration
A SQL data analysis project focused on exploring, querying and analysing datasets to identify patterns and extract meaniful insights.
# Telecom Customer Churn Analysis (SQL & Excel)

## Introduction
This project analyzes a telecommunications customer dataset containing 7,043 customer records to uncover key drivers of customer churn and retention. The dataset includes customer demographics (`Gender`, `SeniorCitizen`, `Partner`, `Dependents`), account details (`Tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`), subscribed services (`PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`), and customer status (`Churn`).

## Objectives & Key Business Questions
The primary goal of this analysis is to prepare, explore, and visualize customer data to understand why customers leave and identify actionable retention strategies.

## Methodology & Tools Used
* **SQL (Data Cleaning & Exploration):** Used to audit raw records, standardize categorical values (e.g., converting binary flags to `Yes`/`No` and standardizing contract labels), handle missing or formatting inconsistencies in `TotalCharges`, and run exploratory queries.
* **Microsoft Excel (Data Analysis & Visualization):** Used to build Pivot Tables, calculate churn KPIs, and design an interactive dashboard highlighting retention trends across contracts, services, and customer segments.
## Dataset Source
* **Dataset:** Telco Customer Churn Dataset (`Teleco_customers_churn_cleaned`)https://www.kaggle.com/datasets/blastchar/telco-customer-churn
* **Files Included:** SQL cleaning/query scripts, cleaned dataset, and Excel visualization workbook *(https://1drv.ms/x/c/a16ee0d3f24b79dd/IQCTGxJ_LvJ2Qp-bLkCSOvGCAbju3DyeafhIyg76Ma_OwAM?e=gTmeFB)*.
* **Exploratory Data Analysis (EDA)**
* EDA techniques were applied in SQL and Excel to inspect data quality,identify patterns, and understanding relationship across variables.
* **Checking for null/blank values**
* <img width="1280" height="586" alt="image" src="https://github.com/user-
    attachments/assets/bb3bffe6-e4cf-4351-9f31-4627021a3307" />
   ** **Checking for Duplicates****
  This is to check the CustomerID for any reoccurring and get rid of them because it must be unique in case.
  Trimmed extra spaces and fixed data types
<img width="619" height="274" alt="image" src="https://github.com/user-attachments/assets/924cd263-90a8-4e5c-8079-1df9da2aac95" />
 Converted to SeniorCitizen from 0/1 to NO/Yes
<img width="390" height="520" alt="image" src="https://github.com/user-attachments/assets/1c1359d8-9137-48d6-97f8-ea8b31d9d27d" />
 Created a TenureGROUP Column
  <img width="1280" height="630" alt="image" src="https://github.com/user-
  attachments/assets/876e4603-eb27-4b89-875e-1a38ca8a799f" />
  Contract Value Standardization
  <img width="1280" height="1069" alt="image" src="https://github.com/user-attachments/assets/72941213-c684-43ab-9fb8-f43ed698b752" />
**DATA REPRESENTATION**
Insights on this dataset was performed using pivot table and pivot charts for the dashboard in order to provide answers, YES means"CHURNED", NO means "RETAINED"
**OVERALL CUSTOMER RATE**
<img width="569" height="109" alt="image" src="https://github.com/user-attachments/assets/47f9d54f-6719-410f-8b5d-5f7ab3f63acc" />
from the pivot table and doughnut chart, we can see that 5,174 customers were retained, while 1,869 customers churned, out of a total of 7,043 customers.
**Customer Churn by Contract Type**
<img width="760" height="198" alt="image" src="https://github.com/user-attachments/assets/3a7a6b47-17d7-4ec5-a549-43f91848df41" />
From the table and chart, monyhly contract customers account for the highest no.of churned customers, while biennial contract shows the strongest rentention.
**Customer Churn by Tenure Group**
<img width="669" height="176" alt="image" src="https://github.com/user-attachments/assets/b1dd225e-8205-43c8-b79a-f250cea8a271" />
This analysis shows that customers with long tenure make up the largest group, while customers with intermediate tenure make up the smallest group.
Revenue Analysis by Customerchurn status
Customers who stayed with the company contributed more to both toal charges and monthly charges than customers who left.However,customers who churned still accounted for a considerable amount of revnune.
<img width="693" height="224" alt="image" src="https://github.com/user-attachments/assets/8f5a5065-0362-46ff-a8cb-579d4c1f85ed" />
**RECOMMENDATIONS**
  1. Incentivize Long-Term Contracts Over Month-to-Month Plans
• The Finding: Month-to-month customers have the highest churn rate at 42.71%, compared to 11.27% for one-year contracts and 2.83% for two-year contracts.
• Recommendation: Offer discounted rates, loyalty credits, or free service upgrades to encourage monthly subscribers to switch to annual or two-year plans.
2. Improve Retention During the First 12 Months (Short Tenure)
• The Finding: Customers in their first year (0–12 months) churn at the highest rate (~47.44%), whereas churn drops sharply once customers pass the 2-year mark (Long tenure: ~14.04%).
• Recommendation: Launch a targeted onboarding and check-in program during months 1–12, offering proactive support calls or milestone discounts at the 6-month and 12-month marks.
3. Investigate Fiber Optic Service Quality & Pricing
The Finding: Fiber optic customers churn at 41.89%—more than double the rate of DSL customers (18.96%) and much higher than the 73.46% overall retention baseline, likely tied to higher monthly bills (churned users pay an average of $74.44/month vs. $61.27/month for retained users).
• Recommendation: Audit fiber optic network reliability and pricing tiers, and introduce bundle discounts or speed-tier options to reduce price sensitivity.

**THE DASHBOARD**
<img width="960" height="274" alt="image" src="https://github.com/user-attachments/assets/eaaa2378-5e51-49fc-add1-3d67d299e4eb" />
**THANK YOU.**
