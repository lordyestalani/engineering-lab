# Engineering Lab

*Learning in public, one experiment at a time.*

This catalog brings together my hands-on projects, technical experiments, and ongoing engineering learning. Each entry links to its standalone repository and summarizes what I built, what I used, and what I practiced.

## Contents

- [Data Engineering](#data-engineering)
- [Software Engineering](#software-engineering)

**Status legend** · 🟢 Completed · 🟡 In Progress · 🔵 Experimental · ⚪ On Hold · ⚫ Archived

Completed means the documented functionality and learning objectives have been met.

## Data Engineering

| Project | Description | Tech Stack | Learning Focus | Status |
| --- | --- | --- | --- | --- |
| [Bidding & FX](https://github.com/lordyestalani/Bidding-Project-Compact) | Ingests ECB exchange rates through Frankfurter and lets users model how PHP/USD rates affect estimated profit on planned project cash flows. | Python, SQL, TypeScript, FastAPI, React, PostgreSQL, dbt, Apache Airflow, Docker Compose, GitHub Actions | Source provenance, atomic rate publication, historical backfills, and decimal-precision valuation. | 🟢 Completed |
| [Philippine Weather Analytics Pipeline](https://github.com/lordyestalani/Weather-Analytics-Pipeline) | Collects and versions Open-Meteo hourly forecasts for Manila, Cebu, and Davao, then summarizes them in Power BI. | Python, SQL, Requests, Psycopg, PostgreSQL, Apache Airflow, Docker Compose, Power BI, AWS EC2 (deployment demo) | Scheduled API ingestion, schema validation, idempotent snapshot loads, and date-based recovery. | 🟢 Completed |
| [Olist Databricks Medallion Pipeline](https://github.com/lordyestalani/Simple-Olist-Databricks-Medallion-Pipeline) | Backfills Olist orders by purchase month and summarizes delivery delays by customer state. | Python, Spark SQL, Databricks Jobs, Delta Lake, Unity Catalog | Parameterized notebook jobs, month-scoped Delta overwrites, and reconciliation across Bronze, Silver, and Gold. | 🟢 Completed |
| [Olist Sales and Freight Pipeline](https://github.com/lordyestalani/Simple-Olist-DuckDB-Medallion-Pipeline) | Turns five Olist CSVs into monthly sales and freight reports by product category and customer state. | Python, DuckDB SQL, Parquet, Apache Airflow, Docker Compose, Power BI | Repeatable monthly backfills, join cardinality, and reconciliation of dashboard measures with SQL. | 🟢 Completed |
| [Philippine Trade Trends](https://github.com/lordyestalani/UNCTAD-Trade-Analytics-Pipeline) | Loads UNCTAD merchandise data and compares Philippine exports, imports, and trade balances with four regional peers in Power BI. | Python, SQL, pandas, Psycopg, PostgreSQL, Docker Compose, Power BI | CSV validation, transactional upserts, and reporting views at the country-year grain. | 🟢 Completed |

## Software Engineering

| Project | Description | Tech Stack | Learning Focus | Status |
| --- | --- | --- | --- | --- |
| [Scientific Calculator](https://github.com/lordyestalani/Scientific-Calculator) | Implements arithmetic, powers, roots, logarithms, and trigonometry across four command-line and browser implementations. | Python, JavaScript, TypeScript, HTML, C#, .NET | Input validation, math domain errors, numeric types, and floating-point behavior across languages. | 🟢 Completed |
| [Simple FastAPI Demo](https://github.com/lordyestalani/Simple-FastAPI-Demo) | Creates, reads, updates, and deletes to-do items through a REST API with in-memory storage. | Python, FastAPI, Pydantic, Uvicorn, Swagger UI | Route design, JSON request validation, HTTP status codes, and manual API testing. | 🟢 Completed |
