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

### Analytical Components
#### 1. Global Airport Data Platform
**Focus: Data Engineering**

The core component of the project is a reusable data pipeline that integrates and transforms aviation datasets into a structured analytical warehouse.

**Key engineering features**
- Automated data ingestion.
- Raw data preservation.
- Data cleaning and standardisation.
- Duplicate detection.
- Missing-value handling.
- Refrential integrity validation.
- Incremental processing where supported.
- Indempotent pipeline execution.
- Workflow orchestration.
- Pipeline logging and monitoring.

**Proposed data warehouse**

The analytical warehouse uses a dimensional modelling approach.

- **Dimension tables**
    - dim_airport
    - dim_airline
    - dim_country
- **Fact and bridge tables**
    - fact_route
    - fact_pipeline_run
- **Analytical tables**
    - agg_airport_connectivity
    - agg_country_airport_statistics
    - agg_network_centrality
    - agg_airport_accessibility

#### 2. Global Aviation Network Intelligence
**Focus: Network Science & Graph Analytics**

This component models airports as nodes and flight routes as edges to investiage the structure of the global aviation network.

**Research questions:**
- Which airports have the highest number of direct connections?
- Which airports have the greatest structural importance?
- Which airports act as bridges between network regions?
- How connected are different countries and continents?
- How connected are different countries and continents?
- How resilient is the network to the theoretical removal of major hubs?

**Analytical techniques**

| Metric | Purpose |
| --- | --- |
Degree Centrality | Measures direct connectivity
Betweenness Centrality | Identifies important network bridges
Closeness Centrality | Measures distance to other reachable nodes
PageRank | Estimates structural importance
Connected Components | Identifies connected network groups

**Network resilience analysis**

Simulations investiage how network connectivity changes under different theoretical scenarios, including targeted and random airport removals.

The analysis compares changes in connected components, network efficiency and other graph-level metrics.

#### 3. Global Airport Accessibility Explorer

**Focus: Geospatial Analytics**

This component explores the geographic distribution of airport infrastructure and potential accessibility gaps.

**Research questions:**
- How are airports distributed across countries and continents?
- Which countries have the highest airport density?
- How does airport availability compare with population size?
- Which populated regions are geographically distant from airports?
- How does airport accessibility vary across geographical regions?

**Analytical techniques**
- Geospatial data integration.
- Spatial joins.
- Geographic distance calculations.
- Airport density analysis.
- Population-weighted accessibility analysis.
- Country-level statistical comparisons.
- Interactive geospatial visualisation.

---

### Dasboard & Visualisation

The final application will provide an interactive interface for exploring the aviation data platform.

Planned dashboard sections:

| Dasboard | Features |
| --- | --- |
Global Overview | Airport distribution and country-level statistics
Network Explorer | Airport connectivity and network centrality
Network Resilience | Simulated network disruption scenarios
Accessibility Explorer | Geographic distribution and population accessibility
Data Quality Monitor | Pipeline execution, validation and ingesition statistics

**Dashboard preview:** Coming soon. 

---

### Repository Structure

```text
global-airport-intelligence-platform/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── reference/
│
├── ingestion/
│   ├── airport_ingestion.py
│   ├── route_ingestion.py
│   └── worldbank_ingestion.py
│
├── transformations/
│   ├── dbt_project/
│   └── sql/
│
├── orchestration/
│   └── dags/
│       └── airport_pipeline.py
│
├── analytics/
│   ├── network_analysis.py
│   ├── geospatial_analysis.py
│   └── accessibility_analysis.py
│
├── dashboard/
│   ├── app.py
│   └── pages/
│
├── tests/
│   ├── test_ingestion.py
│   ├── test_quality.py
│   └── test_transformations.py
│
├── infrastructure/
│   └── docker-compose.yml
│
├── docs/
│   ├── architecture.png
│   ├── data_dictionary.md
│   └── methodology.md
│
├── .github/
│   └── workflows/
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

### Getting Started

#### Prerequisites
- Python 3.11+
- Docker and Docker Compose
- Git
- PostgreSQL-compatible environment

#### Steps
1. Clone the repository

```bash
git clone https://github.com/nicolynk03/global-airport-intelligence-platform.git

cd global-airport-intelligence-platform
```

2. Create a virtual environment
```bash
python -m venv .venv

# Activate on macOS/Linux
source .venv/bin/activate

# Activate on Windows
.venv\Scripts\activate
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Configure environment variables

Create a .env file based on the provided .env.example.

Configure the required database credentials and source locations.

Never commit credentials or sensitive environment variables to GitHub.

5. Start infrastructure
```bash
docker compose up -d
```

6. Run the data pipeline

*Execution commands will be added as the ingestion and orchestration components are implemented.*

---
### Testing & Data Quality

Data quality is a key part of the platform.

Planned validation checks include:
- Uniqueness of airport and route identifiers where applicable.
- Valid geographic coordinate ranges.
- Non-null critical identifiers.
- Valid airport references in route records.
- Consistent country identifiers.
- Duplicate record detection.
- Referential integrity between fact and dimension tables.
- Pipeline execution and failure monitoring.

The project will also include automated tests to support reproducible pipeline execution and reliable transformations.

---
### Development Roadmap

| Phase | Timeline | Status |
| --- | --- | --- |
| Data exploration and architecture | Week 1 | Planned |
| Data ingestion and storage | Week 2 | Planned | 
| Transformation and data quality | Week 3 | Planned |
| Workflow orchestration | Week 4 | Planned |
| Network analytics | Week 5 | Planned |
| Geospatial analytics | Week 6 | Planned |
| Dashboard development | Week 7 | Planned |
| Testing, development and documentation | Week 8 | Planned |

---

### Expected Outcomes
By the end of the project, the platform aims to deliver:
- A reproducible end-to-end data pipeline.
- A structured aviation analytical warehouse.
- Automated data quality checks.
- Orchestrated data workflows.
- Global airport network analysis.
- Geospatial airport accessibility analysis.
- An interactive data exploration application.
- Technical documentation and architecture diagrams.

Actual performance metrics and analytical findings will be documented after implementation and testing.

---

### Key Skills Demonstrated
**Data Engineering**
- ETL/ELT pipeline development
- Data ingestion and integration
- Dimensional data modelling
- SQL and database management
- Workflow orchestration
- Data quality and validation
- Pipline monitoring

**Data Analytics**
- Exploratory data analysis (EDA)
- Graph theory and network analysis
- Geospatial analytics
- Statistical analysis
- Interactive data visualisation

**Software Engineering**
- Python development
- Docker containerisation
- Git version control
- Automated testing
- CI/CD
- Technical documentation

---

### Acknowledgements & References
This project uses publicly available aviation, geographic and socioeconomic datasets.

All original data providers will be credited, and their respective licensing and attribution requirements will be respected.

Primary sources:
- Kaggle - World Airport Network
- OpenFlights
- OurAirports
- World Bank Open Data
- WorldPop
- Natural Earth

---
### About This Project
This project is developed as part of my data engineering and analytics portfolio, with the goal of learning and demonstratic practical skills in building data platforms and transforming complex datasets into meaningful insights.

**Author:** Nicolyn Kwok

**GitHub:** https://github.com/nicolynk03

**LinkedIn:** https://www.linkedin.com/in/nicolyn-kwok/

---
If you find this project interesting, feel free to explore the repository and follow its development!