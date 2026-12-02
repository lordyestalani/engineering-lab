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
| [Bidding & FX](https://github.com/lordyestalani/Bidding-Project-Compact) | Ingests ECB exchange rates through Frankfurter and lets users model how PHP/USD rates affect estimated profit on planned project cash flows. | ![React][tech-react] ![FastAPI][tech-fastapi] ![PostgreSQL][tech-postgresql]<br>![dbt][tech-dbt] ![Apache Airflow][tech-apache-airflow] | Source provenance, atomic rate publication, historical backfills, and decimal-precision valuation. | 🟢 Completed |
| [Philippine Weather Analytics Pipeline](https://github.com/lordyestalani/Weather-Analytics-Pipeline) | Collects and versions Open-Meteo hourly forecasts for Manila, Cebu, and Davao, then summarizes them in Power BI. | ![Python][tech-python] ![Apache Airflow][tech-apache-airflow]<br>![PostgreSQL][tech-postgresql] ![Power BI][tech-power-bi] | Scheduled API ingestion, schema validation, idempotent snapshot loads, and date-based recovery. | 🟢 Completed |
| [Olist Databricks Medallion Pipeline](https://github.com/lordyestalani/Simple-Olist-Databricks-Medallion-Pipeline) | Backfills Olist orders by purchase month and summarizes delivery delays by customer state. | ![Databricks Jobs][tech-databricks-jobs] ![Spark SQL][tech-spark-sql] ![Delta Lake][tech-delta-lake] | Parameterized notebook jobs, month-scoped Delta overwrites, and reconciliation across Bronze, Silver, and Gold. | 🟢 Completed |
| [Olist Sales and Freight Pipeline](https://github.com/lordyestalani/Simple-Olist-DuckDB-Medallion-Pipeline) | Turns five Olist CSVs into monthly sales and freight reports by product category and customer state. | ![DuckDB SQL][tech-duckdb-sql] ![Parquet][tech-parquet]<br>![Apache Airflow][tech-apache-airflow] ![Power BI][tech-power-bi] | Repeatable monthly backfills, join cardinality, and reconciliation of dashboard measures with SQL. | 🟢 Completed |
| [Philippine Trade Trends](https://github.com/lordyestalani/UNCTAD-Trade-Analytics-Pipeline) | Loads UNCTAD merchandise data and compares Philippine exports, imports, and trade balances with four regional peers in Power BI. | ![Python][tech-python] ![pandas][tech-pandas]<br>![PostgreSQL][tech-postgresql] ![Power BI][tech-power-bi] | CSV validation, transactional upserts, and reporting views at the country-year grain. | 🟢 Completed |

## Software Engineering

| Project | Description | Tech Stack | Learning Focus | Status |
| --- | --- | --- | --- | --- |
| [Scientific Calculator](https://github.com/lordyestalani/Scientific-Calculator) | Implements arithmetic, powers, roots, logarithms, and trigonometry across four command-line and browser implementations. | ![Python][tech-python] ![JavaScript][tech-javascript]<br>![TypeScript][tech-typescript] ![C#][tech-csharp] | Input validation, math domain errors, numeric types, and floating-point behavior across languages. | 🟢 Completed |
| [Simple FastAPI Demo](https://github.com/lordyestalani/Simple-FastAPI-Demo) | Creates, reads, updates, and deletes to-do items through a REST API with in-memory storage. | ![Python][tech-python] ![FastAPI][tech-fastapi] ![Pydantic][tech-pydantic] | Route design, JSON request validation, HTTP status codes, and manual API testing. | 🟢 Completed |

[tech-apache-airflow]: https://img.shields.io/badge/Apache%20Airflow-E6E6E6?style=flat-square&logo=apacheairflow&logoColor=black
[tech-csharp]: https://img.shields.io/badge/C%23-239120?style=flat-square
[tech-databricks-jobs]: https://img.shields.io/badge/Databricks%20Jobs-FF3621?style=flat-square&logo=databricks&logoColor=white
[tech-dbt]: https://img.shields.io/badge/dbt-FF694B?style=flat-square
[tech-delta-lake]: https://img.shields.io/badge/Delta%20Lake-003B5C?style=flat-square
[tech-duckdb-sql]: https://img.shields.io/badge/DuckDB%20SQL-FFF000?style=flat-square&logo=duckdb&logoColor=black
[tech-fastapi]: https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white
[tech-javascript]: https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black
[tech-pandas]: https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white
[tech-parquet]: https://img.shields.io/badge/Parquet-50ABF1?style=flat-square
[tech-postgresql]: https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white
[tech-power-bi]: https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square
[tech-pydantic]: https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white
[tech-python]: https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white
[tech-react]: https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black
[tech-spark-sql]: https://img.shields.io/badge/Spark%20SQL-E25A1C?style=flat-square&logo=apachespark&logoColor=white
[tech-typescript]: https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white
