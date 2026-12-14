# Global Airport Intelligence  Platform
## An End-to-End Data Engineering and Analytics Project

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql) ![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-Orchestration-017CEE?logo=apacheairflow) ![dbt](https://img.shields.io/badge/dbt-Transformations-FF694B?logo=dbt) ![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker) ![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?logo=streamlit)

**Global Airport Intelligence Platform** is an end-to-end data engineering and analytics project that transforms publicly available aviation datasets into a structured, reliable and interactive global aviation data platform.

The porject integrates airport infrastructure, airline and flight-route information, and supplementary and socioeconomic data to explore global aviation connectivity, airport infrastructure distribution and geographic accessibility.

Beyond analytical insights, the project demonstrates the design and implementation of a modern data pipeline, including data ingestion, transformation, quality validation, orchestration, warehousing and interactive data applications.

### Project Overview
Airports are essential components of global transportation infrastructure. However, understanding how they are distributed, interconnected and geographically accessible required integrating information from multiple data sources.

This project aims to address that challenge by developing a centralised aviation data platform capable of supporting both analytical and geospatial applications.

The platform consists of three interconnected components:
1. **Global Airport Data Platform** - An automated data pipeline for ingesting, cleaning, transforming and storing aviation data.
2. **Global Aviation Network Intelligence** - A network analysis application exploriung airport connectivity and structural importance.
3. **Global Airport Accessibility Explorer** - A geospatial analytics application investigating airport distribution and accessibility.

### Project Objectives
- Design and implement and end-to-end ETL/ELT data pipeline.
- Integrate multiple public aviation and geographical datasets.
- Develop a structured analytical data warehouse.
- Implement automated data quality validation.
- Orchestrate data workflows using Apache Airflow.
- Apply graph theory to analyse global airport connectivity.
- Perform geospatial analysis to investigeate airport distribution and accessibility.
- Develop interactive dashboards for exploring analytical findings.
- Apply software engineering practices including Docker, Git, and automated testing.

### Data Architecture
The platform follows a layered data architecture inspired by the Medallion Architecture

    A[Kaggle Airport Dataset]
    B[OpenFlights Routes]
    C[OurAirports]
    D[World Bank / WorldPop]
    
    A --> E[Data Ingestion]
    B --> E
    C --> E
    D --> E

    E --> F[Bronze - Raw Data]
    F --> G[Silver - Cleaned Data]
    G --> H[Gold - Analytical Data]

    H --> I[PostgreSQL / PostGIS]
    I --> J[dbt Transformations]
    
    J --> K[Apache Airflow Orchestration]
    
    K --> L[Network Analytics]
    K --> M[Geospatial Analytics]
    K --> N[SQL Analytics]

    L --> O[Streamlit Dashboard]
    M --> O
    N --> O

#### Data Layers

| Layer | Description |
| --- | --- |
| Bronze | Stores source data in its original form.
| Silver | Contains cleaned, standardised and validated datasets.
| Gold | Contains analytics-ready datasets and aggregated metrics.

**Pipeline Workflow**
1. Extract data from public datasets and external sources.
2. Store raw source files in the Bronze layer.
3. Clean and standardise records.
4. Perform data quality and integrity checks.
5. Transform datasets using SQL and dbt.
6. Load structured data into PostgreSQL/PostGIS.
7. Orchestrate workflows using Apache Airflow.
8. Expose analytical datasets to downstream applications.

---

### Technology Stack

| Category | Technologies | Purpose | 
| --- | --- | --- |
Programming | Python, SQL | Data proecssing and analysis
Data Manipulation | Pandas, NumPy | Data cleaning and transformation
Database | PostgreSQL | Analytical data storage
Geospatial Database | PostGIS | Spatial queries and analysis
Data Transformation | dbt Core | SQL-based transformations
Workflow Orchestration | Apache Airflow | Pipeline scheduling and dependencies
Data Quality | dbt tests, Great Expectations (GX) | Data validation
Containerisation | Docker, Docker Compose | Reproducible environments
Network Analysis | NetworkX | Graph theory and network metrics
Geospatial Analysis | GeoPandas, Shapely | Spatial analysis
Visualisation | Plotly, Streamlit | Interactive dashboards
CI/CD | GitHub Actions | Automated testing
Version Control | Git, GitHub | Source code management



### Data Sources
The project uses publicly available datasets from the following sources.

| Dataset | Description | Application |
| --- | --- | --- |
World Airport Network from Kaggle | Primary airport dataset | Airport infrastructure analysis
OpenFlights | Airport, airline and historical route data | Network analysis
OurAirports | Airport and runway information | Airport enrichment
World Bank Open Data | Population, GDP and economic indicators | Country-level comparisons
WorldPop | Gridded population estimates | Geographic accessibility
Natural Earth | Geographic boundaries | Spatial analysis

*Note: Each source has its own update frequency, data definitions and licensing conditions. Source dates, attribution and limitations are documented as part of the ingestion process. Historical route datasets are not treated as current flight schedules.*

