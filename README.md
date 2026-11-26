# SQL Data Warehouse & Business Intelligence

**Repository Maintainer:** Md Farid

## Project Overview

An end-to-end Data Warehousing and Business Intelligence project using Microsoft SQL Server, T-SQL, SSIS and Power BI.

The solution integrates ERP and CRM data into a centralized data warehouse through structured ETL pipelines, data transformations, dimensional modelling and automated job scheduling to support analytical reporting and business decision-making.

## Technology Stack

- **Database:** Microsoft SQL Server
- **Query Language:** SQL, T-SQL
- **ETL:** SQL Server Integration Services (SSIS)
- **Automation:** SQL Server Agent
- **Business Intelligence:** Power BI, Tableau
- **Data Modelling:** Star Schema, Medallion Architecture
- **Development Tools:** SSMS, Visual Studio, Git, GitHub

## Key Features

- SQL database and table management.
- Stored procedures and SQL views.
- Automated ETL pipelines using T-SQL and SSIS.
- ERP and CRM data integration.
- Data cleansing, transformation and standardization.
- SQL Server Agent job scheduling.
- Data quality testing and validation.
- Dimensional data modelling.
- Interactive Power BI and Tableau dashboards.

## Data Architecture

![Data Architecture](docs/PROJECT%20arc.drawio.png)

The project follows the Medallion Architecture with three processing layers:

| Layer | Purpose |
|---|---|
| Bronze | Raw data ingestion from ERP and CRM sources |
| Silver | Data cleansing, standardization and transformation |
| Gold | Business-ready data using fact tables, dimension tables and analytical views |

**Data Workflow:**

ERP & CRM → Bronze → Silver → Gold → Power BI & Tableau

## ETL Pipeline

The project includes T-SQL and SSIS implementations for data extraction, transformation and loading.

### T-SQL Implementation

- Database and schema creation.
- SQL tables and stored procedures.
- Bulk data loading.
- Data cleansing and transformation.
- Fact and dimension tables.
- Analytical SQL views.

### SSIS Implementation

- Six Bronze-layer packages for source data ingestion.
- Six Silver-layer packages for data transformation.
- Master packages for sequential execution.
- Centralized ETL orchestration.

**Master ETL Package:** `master_load_all.dtsx`

![SSIS Master Control Flow](docs/ssis_master_control_flow.png)

## Automated Job Scheduling

SQL Server Agent is used to orchestrate scheduled execution of the SSIS master package.

- Automated warehouse data loading.
- Sequential execution of Bronze and Silver pipelines.
- Reduced manual processing.
- Reproducible job configuration.

The execution schedule can be configured according to business requirements.

## Data Quality and Validation

Data quality checks focus on:

- Missing and null values.
- Duplicate records.
- Data consistency.
- Invalid data formats.
- Data transformation accuracy.
- Data integrity across warehouse layers.

## Power BI Dashboard

The Power BI reporting layer connects to the Gold-layer data model and provides four analytical reports:

- **Sales Overview:** Revenue, total orders, units sold, average order value and sales trends.
- **Product Performance:** Product categories, sales contribution and performance analysis.
- **Customer Insights:** Customer demographics, segmentation and purchasing behaviour.
- **Supply Chain & Operations:** Operational performance and business insights.

![Power BI Sales Dashboard](docs/powerbi_sales_overview.png)

[View Interactive Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiMWYwYWY1ODMtOWY2My00NzQzLWI0ODAtOTQwNjRiNTAwYjNkIiwidCI6ImExZTIxNDk1LTIwODctNDMxMi1hNzE4LTdmODRhZDEwOTQzOSIsImMiOjEwfQ%3D%3D)

## Tableau Dashboard

A complementary Tableau dashboard provides additional business performance visualizations using the same analytical data model.

[View Interactive Tableau Dashboard](https://public.tableau.com/views/Datawarehousedashboard/Dashboard1)

## Repository Structure

    SQL-Data-Warehouse-BI/
    ├── datasets/       # ERP and CRM source data
    ├── docs/           # Architecture and documentation
    ├── scripts/        # SQL and ETL scripts
    ├── ssis/           # SSIS packages and orchestration
    ├── power bi/       # Power BI reporting
    ├── tests/          # Data quality validation
    └── README.md

## Installation and Setup

### Prerequisites

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- SQL Server Integration Services (SSIS)
- Visual Studio with SSIS extension
- Microsoft Power BI Desktop
- Tableau (Optional)

### 1. Clone the Repository

    git clone https://github.com/erfarid/SQL-Data-Warehouse-BI.git
    cd SQL-Data-Warehouse-BI

### 2. Database Setup

Open SQL Server Management Studio and execute the database initialization and schema creation scripts available in the `scripts/` directory.

### 3. Execute the ETL Pipeline

Configure the source dataset paths and execute the SQL scripts in the following order:

1. Bronze layer — Data ingestion.
2. Silver layer — Data transformation.
3. Gold layer — Analytical data modelling.

Alternatively, open the SSIS solution in Visual Studio, configure the connection managers and execute the master ETL package.

### 4. Configure Job Scheduling

Configure SQL Server Agent to execute the master SSIS package according to the required data refresh schedule.

### 5. Access Power BI Reports

- Open the Power BI report using Power BI Desktop.
- Configure the SQL Server connection.
- Connect to the Gold-layer analytical views.
- Refresh the dataset and explore the dashboards.

## Business Applications

- Enterprise business intelligence.
- Automated operational reporting.
- Sales and revenue monitoring.
- Customer and product analytics.
- Data quality management.
- Centralized enterprise data integration.
- Data-driven business decision-making.

## Maintainer

**Md Farid**

[GitHub Profile](https://github.com/erfarid)

Reference implementation: [SQL Data Warehouse Project](https://github.com/Anikalfa/sql_data_warehouse_project).
