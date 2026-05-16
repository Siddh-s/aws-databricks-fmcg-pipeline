# FMCG Data Engineering Pipeline

## Project Overview
End-to-end data engineering pipeline for an FMCG domain, 
processing Sports Bar (child company) data and merging it 
into the parent FMCG company's consolidated data model.

## Architecture
![Medallion Architecture](Bronze → Silver → Gold)

## Tech Stack
- **Cloud Storage:** AWS S3
- **Processing:** Apache Spark (PySpark) on Databricks
- **Storage Format:** Delta Lake
- **Catalog:** Databricks Unity Catalog
- **Orchestration:** Databricks Workflows
- **Language:** Python, SQL

## Project Structure
fmcg-data-pipeline/
├── 1_setup/              → Catalog setup & utilities
├── 2_dimension_data_processing/  → Customer, Product, Pricing, Date dimensions
├── 3_fact_data_processing/       → Full load & Incremental load
├── 4_gold_view/          → Denormalized view for dashboards
└── README.md

## Pipeline Flow
1. Raw CSV data ingested into AWS S3 (Bronze Layer)
2. Data cleaned & transformed in Databricks (Silver Layer)
3. Business-ready tables created (Gold Layer)
4. Denormalized view created for dashboard consumption
5. Pipeline orchestrated via Databricks Workflows (Daily at 23:00 UTC)

## Key Features
- Medallion Architecture (Bronze → Silver → Gold)
- Delta Lake with ACID transactions
- Upsert logic using DeltaTable MERGE
- Full Load + Incremental Load strategies
- Staging tables for efficient incremental processing
- Unity Catalog for data governance
- Daily orchestration via Databricks Workflows
- Denormalized Gold view for dashboard consumption

## Data Model
### Dimension Tables
- `dim_customers` → Customer attributes
- `dim_products` → Product attributes
- `dim_gross_price` → Pricing data
- `dim_date` → Date dimension

### Fact Tables
- `fact_orders` → Monthly order data

### Gold View
- `vw_fact_orders_enriched` → Denormalized view joining all tables