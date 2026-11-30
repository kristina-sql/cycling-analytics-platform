
![Strava](assets/images/strava_logo.png)

# Strava Analytics Platform

This repository contains an end-to-end data analytics project built on top of data extracted from the Strava API.

The main goal of this project is:
- **Personal performance analysis** of sports activities (initially focused on virtual cycling)
- **Showcasing data analytics and engineering skills**, including data ingestion, transformation, modeling, and visualization
- **Learning new tools and calculations**

While the current implementation focuses on **virtual cycling activities**, the project is intentionally designed to be scalable. In the future, it may include:
- Other cycling activity types
- Running and workouts
- Broader fitness and training analytics
- Statistics for community -> more athlets

---

## Project Vision

The long-term vision is to build realistic analytics platform that follows modern data practices:
- API-based data ingestion
- Structured data layers (raw, staging, intermediate, marts)
- Star-schema data modeling (dim and fact tables)
- Automated data pipelines (GitHub Actions)
- Business-friendly visualization (Tableau, PowerBI, Looker, Streamlit)

This repository also serves as a space to **experiment, learn, and exchange ideas** around data development approaches, tooling choices, and analytics best practices.

---

## Architecture 

![architecture](https://github.com/kristina-sql/strava-analytics-platform/blob/1c2a35ba96bd011891b175352c986fa553e09248/assets/images/pipline_architecture.png)

---

## Data Model

The analytics layer is built using a dimensional (star-schema) model centered on strava activities, with multiple supporting fact tables for power and heart-rate analytics.

![Cycling Analytics Data Model](assets/images/data_model.png)

🔗 **Interactive schema (dbdiagram):**  
https://dbdiagram.io/d/strava-data-platform-6971e618bd82f5fce242d2ec

---


## Tech Stack

- Python (API ingestion)
- PostgreSQL
- dbt
- Looker Studio
- GitHub

---

## Repository Structure

    strava-analytics-platform/
    ├── assets/
    │   └── images/
    │       └── ai_outcome.png
    |       └── data_model.png
    |       └── dbt_lineage.png
    |       └── figma.png
    |       └── looker_overview.png
    |       └── looker_performance.png
    |       └── pipline_architecture.png
    |       └── strava_logo.png
    |       └── zwift_image.png
    ├── ingestion/                     # Strava API ingestion (Python)
    │   ├── src/
    │   │   └── extract.py
    |   |   └── load_to_neon.py
    |   |   └── main.py
    |   |   └── .env
    │   ├── requirements.txt
    │   └── README.md
    ├── transformations/               # dbt project
    │   ├── models/
    │   │   ├── staging/               # stg_* models + sources.yml
    │   │   ├── dwh/                   # facts & dimensions (+ dim_ftp.yml / dim_ftp.md docs)
    │   │   └── analytics/             # marts used by the dashboard
    │   │       ├── virtual_cycling_summary.sql
    │   │       ├── virtual_cycling_summary.yml   # model & column docs + tests
    │   │       ├── exposures.yml                 # Looker Studio dashboard exposure
    │   │       └── README.md
    ├── README.md
    └── LICENSE



---

## Documentation & Lineage

Models are documented in YAML files next to their SQL (one `.yml` per model), with
descriptions, grain and data tests. The Looker Studio dashboard is registered as a
dbt **exposure** (`virtual_cycling_looker_studio_dashboard`) that depends on
`virtual_cycling_summary`, so the full lineage runs from the raw Strava source to the
dashboard:

    raw.strava_activities → stg_strava_activities → fact_all_activities
      → fact_hr_efficiency / fact_activity_power_zone (+ dim_ftp, dim_power_zones,
        dim_hr_zones, dim_date, dim_athlete)
      → virtual_cycling_summary → Virtual Cycling Dashboard (exposure)

**View the lineage**

```bash
cd transformations
dbt docs generate
dbt docs serve        # open the site → Exposures → Virtual Cycling Dashboard → lineage button
```

In VS Code with the dbt extension, open a model's `.sql` file (not the `.yml`) to see
its lineage in the lineage panel.

**dbt version notes**
- The project is run with dbt-core + `dbt-postgres` (as in GitHub Actions).
- dbt v2 treats Postgres as an experimental adapter: set
  `DBT_ALLOW_EXPERIMENTAL_ADAPTERS=true` (the VS Code workspace settings in
  `.vscode/settings.json` already pass it to the dbt extension).
- Data tests use the `arguments:` / `config:` format required by dbt v2.

---

## Project Status & Milestones

### Completed

| Date | Milestone |
|-----|----------|
| 2026-01-20 | Initial Strava API ingestion logic implemented |
| 2026-01-20 | Project and repository structure created |
| 2026-01-21 | Raw Strava data loaded into Neon PostgreSQL |
| 2026-01-21 | Staging models built |
| 2026-01-21 | Looker connection tested with MVP dashboard |
| 2026-01-21 | GitHub Actions implemented and validated |
| 2026-01-22 | Dimensional data model designed |
| 2026-01-24 | Finalized fact & dim tables |
| 2026-01-25 | Added another readme + data lineage |
| 2026-01-26 | Designed Architecture |
| 2026-01-26 | Finalized 1st Looker Version |
| 2026-11-30 | dbt model documentation (`dim_ftp`, `virtual_cycling_summary`) and dashboard exposure added; data tests migrated to dbt v2 format |


### Planned Next Steps

| Priority | Task | Deadline
|--------|------|--------|
| Medium | Add PK constraints in virtual_cycling_summary.yml to align with dbdiagram | 2026-01-27/Feb
| Medium | Finalize all documentations | February |


## Glossary (for learning purposes)

| Term | Description |
|-----|------------|
| **Data Model** | Logical design that defines entities, relationships, and analytical grain (e.g., star schema, facts, dimensions). |
| **Schema** | Physical implementation of the data model in a database (tables, columns, data types, constraints). |
| **Fact Table** | Table that stores measurable events or metrics at a defined grain (e.g., cycling activities). |
| **Dimension Table** | Descriptive table that provides context for facts (e.g., athlete, date, FTP, power zones). |
| **Star Schema** | Dimensional modeling pattern with a central fact table connected to denormalized dimension tables. |
| **Fact Constellation** | Dimensional model with multiple fact tables sharing conformed dimensions. |
| **Grain** | The level of detail represented by one row in a table (e.g., one row per activity). |
| **SCD Type 2 (SCD2)** | Slowly Changing Dimension approach that preserves historical changes by creating new rows instead of overwriting data. |
| **Staging Layer** | Cleaned and lightly transformed data layer that mirrors source systems ( models in dbt). |
| **Mart Layer** | Analytics-ready layer containing fact and dimension tables for reporting and BI tools. |
| **DWH** | (Data Warehouse) — a centralized database that stores cleaned and structured data from multiple sources for analytics and reporting. |
