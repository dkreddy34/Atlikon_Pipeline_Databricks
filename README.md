# Atlikon & SportsBar Data Pipeline Project

## Project Overview
This project implements a **Databricks data pipeline** for the recently acquired child company, **SportsBar**, under the parent company **Atlikon**, which produces athletic equipment.  

- Atlikon already has a **Medallion Architecture** in place.  
- SportsBar, the child company, previously had no structured data pipelines.  
- The goal was to integrate SportsBar’s data with Atlikon’s existing architecture to create a **unified gold layer**, providing analytics-ready data across both companies.

Key objectives:
- Batch process historical data for SportsBar up to **December 2025**.  
- Merge data into the **gold layer** of the medallion architecture.  
- Perform **historical backfill** for legacy data.  
- Enable analytics-ready data for dashboards and reporting.

---
## Features
- **Medallion Architecture:** Bronze → Silver → Gold layers for structured data processing.  
- **Batch Processing:** Handles historical data from SportsBar.  
- **Data Integration:** Combines data from both parent and child companies.  
- **Historical Backfill:** Ensures consistency and completeness of legacy data.  
- **Scalable & Modular:** Pipeline can be extended for future acquisitions or new data sources.

---

## Architecture
       +----------------+
       |   S3 Bucket    |  <-- Raw data from both companies
       +----------------+
               |
               v
       +----------------+
       |    Bronze      |  <-- Raw ingested & cleaned
       +----------------+
               |
               v
       +----------------+
       |    Silver      |  <-- Enriched & transformed
       +----------------+
               |
               v
       +----------------+
       |     Gold       |  <-- Analytics-ready unified layer
       +----------------+
               |
               v
       +----------------+
       |  Dashboards    |  <-- BI / Analytics (Power BI/Tableau)
       +----------------+


- **Bronze:** Raw ingested data from S3.  
- **Silver:** Cleansed and enriched data.  
- **Gold:** Final aggregated layer combining Atlikon and SportsBar data.  

---
## ERD and Dashboard
![ERD](Dashboards/atlikon_ERD.png)

### Atlikon BI Dash

![Atlikon_dash](Dashboards/atlikon_dash.png)

## Technologies Used
- **Data Platform:** Databricks (PySpark & Delta Lake)  
- **Data Storage:** AWS S3  
- **Data Architecture:** Medallion Architecture (Bronze/Silver/Gold)  
- **ETL Processing:** PySpark, Python  
- **Analytics/Visualization:** Databricks Dashboard  
- **Version Control:** Git / GitHub  

---



