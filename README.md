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
* **Files Included:** SQL cleaning/query scripts, cleaned dataset, and Excel visualization workbook *(update this line based on the files you upload to the repository)*.
* **Exploratory Data Analysis (EDA)**
* EDA techniques were applied in SQL and Excel to inspect data quality,identify patterns, and understanding relationship across variables.
* **Checking for null/blank values**
* <img width="1280" height="586" alt="image" src="https://github.com/user-
    attachments/assets/bb3bffe6-e4cf-4351-9f31-4627021a3307" />
   ** **Checking for Duplicates****
  This is to check the CustomerID for any reoccurring and get rid of them because it must be unique in case.
  Trimmed extra spaces and fixed data types
<img width="619" height="274" alt="image" src="https://github.com/user-attachments/assets/924cd263-90a8-4e5c-8079-1df9da2aac95" />
 Converted to SeniorCitizen from 0/1 to NO/Yes:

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
