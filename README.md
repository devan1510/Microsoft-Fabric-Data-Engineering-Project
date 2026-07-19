# Microsoft Fabric End-to-End Data Engineering Project

## 📌 Overview

This project demonstrates the development of a modern end-to-end data engineering solution using **Microsoft Fabric**. It covers the complete data lifecycle, including data ingestion, transformation, storage, analytics, governance, and deployment. The project leverages Microsoft Fabric's unified analytics platform to build scalable and production-ready data pipelines following industry best practices.

---

## 🚀 Features

- End-to-end data engineering pipeline using Microsoft Fabric
- Data ingestion with Fabric Data Factory
- Lakehouse implementation using OneLake
- ETL/ELT pipelines using Data Flow Gen2 and PySpark
- Medallion Architecture (Bronze, Silver, Gold)
- Delta Lake storage format
- Data Warehouse implementation
- Direct Lake for real-time analytics
- Data Science integration
- Data Governance and Lineage
- Deployment Pipelines (CI/CD)
- Pipeline monitoring, triggers, and email notifications
- Fabric Shortcuts to eliminate data duplication

---

## 🏗️ Architecture

```
Data Sources
      │
      ▼
Fabric Data Factory
      │
      ▼
OneLake (Lakehouse)
      │
      ▼
Bronze Layer
      │
      ▼
Silver Layer (PySpark Transformations)
      │
      ▼
Gold Layer
      │
      ├────────► Fabric Data Warehouse
      │
      ├────────► Direct Lake
      │
      └────────► Power BI / Analytics
```

---

## 🛠️ Technologies Used

- Microsoft Fabric
- OneLake
- Fabric Data Factory
- Fabric Lakehouse
- Fabric Data Warehouse
- Fabric Data Science
- PySpark
- Delta Lake
- Azure Data Lake Storage Gen2
- Data Flow Gen2
- SQL
- Power BI
- Direct Lake
- CI/CD Deployment Pipelines

---

## 📚 Concepts Covered

- Microsoft Fabric Fundamentals
- Tenant & Capacity
- OneLake
- Delta Lake & Parquet
- Data Ingestion
- Fabric Data Factory
- Lookup & ForEach Activities
- Data Flow Gen2
- ETL Pipelines
- Pipeline Monitoring
- Trigger Scheduling
- Azure Storage Integration
- PySpark Data Engineering
- Medallion Architecture
- Data Optimization
- Spark Utilities
- Data Warehouse
- CTAS
- Dimensional Data Modeling
- Slowly Changing Dimensions (SCD)
- Views
- Visual Query Editor
- Direct Lake
- Fabric Data Science
- Data Wrangler
- Data Governance & Lineage
- Deployment Pipelines (CI/CD)
