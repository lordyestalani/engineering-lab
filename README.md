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
| [Bidding & FX](https://github.com/lordyestalani/Bidding-Project-Compact) | Ingests ECB exchange rates through Frankfurter and lets users model how PHP/USD rates affect estimated profit on planned project cash flows. | ![Python][tech-python] ![SQL][tech-sql] ![TypeScript][tech-typescript]<br>![FastAPI][tech-fastapi] ![React][tech-react]<br>![PostgreSQL][tech-postgresql] ![dbt][tech-dbt]<br>![Apache Airflow][tech-apache-airflow]<br>![Docker Compose][tech-docker-compose]<br>![GitHub Actions][tech-github-actions] | Source provenance, atomic rate publication, historical backfills, and decimal-precision valuation. | 🟢 Completed |
| [Philippine Weather Analytics Pipeline](https://github.com/lordyestalani/Weather-Analytics-Pipeline) | Collects and versions Open-Meteo hourly forecasts for Manila, Cebu, and Davao, then summarizes them in Power BI. | ![Python][tech-python] ![SQL][tech-sql] ![Requests][tech-requests] ![Psycopg][tech-psycopg]<br>![PostgreSQL][tech-postgresql] ![Apache Airflow][tech-apache-airflow]<br>![Docker Compose][tech-docker-compose] ![Power BI][tech-power-bi]<br>![AWS EC2 (deployment demo)][tech-aws-ec2-deployment-demo] | Scheduled API ingestion, schema validation, idempotent snapshot loads, and date-based recovery. | 🟢 Completed |
| [Olist Databricks Medallion Pipeline](https://github.com/lordyestalani/Simple-Olist-Databricks-Medallion-Pipeline) | Backfills Olist orders by purchase month and summarizes delivery delays by customer state. | ![Python][tech-python] ![Spark SQL][tech-spark-sql]<br>![Databricks Jobs][tech-databricks-jobs] ![Delta Lake][tech-delta-lake]<br>![Unity Catalog][tech-unity-catalog] | Parameterized notebook jobs, month-scoped Delta overwrites, and reconciliation across Bronze, Silver, and Gold. | 🟢 Completed |
| [Olist Sales and Freight Pipeline](https://github.com/lordyestalani/Simple-Olist-DuckDB-Medallion-Pipeline) | Turns five Olist CSVs into monthly sales and freight reports by product category and customer state. | ![Python][tech-python] ![DuckDB SQL][tech-duckdb-sql] ![Parquet][tech-parquet]<br>![Apache Airflow][tech-apache-airflow]<br>![Docker Compose][tech-docker-compose] ![Power BI][tech-power-bi] | Repeatable monthly backfills, join cardinality, and reconciliation of dashboard measures with SQL. | 🟢 Completed |
| [Philippine Trade Trends](https://github.com/lordyestalani/UNCTAD-Trade-Analytics-Pipeline) | Loads UNCTAD merchandise data and compares Philippine exports, imports, and trade balances with four regional peers in Power BI. | ![Python][tech-python] ![SQL][tech-sql] ![pandas][tech-pandas]<br>![Psycopg][tech-psycopg] ![PostgreSQL][tech-postgresql]<br>![Docker Compose][tech-docker-compose] ![Power BI][tech-power-bi] | CSV validation, transactional upserts, and reporting views at the country-year grain. | 🟢 Completed |

## Software Engineering

| Project | Description | Tech Stack | Learning Focus | Status |
| --- | --- | --- | --- | --- |
| [Scientific Calculator](https://github.com/lordyestalani/Scientific-Calculator) | Implements arithmetic, powers, roots, logarithms, and trigonometry across four command-line and browser implementations. | ![Python][tech-python] ![JavaScript][tech-javascript]<br>![TypeScript][tech-typescript] ![HTML][tech-html] ![C#][tech-csharp]<br>![.NET][tech-dotnet] | Input validation, math domain errors, numeric types, and floating-point behavior across languages. | 🟢 Completed |
| [Simple FastAPI Demo](https://github.com/lordyestalani/Simple-FastAPI-Demo) | Creates, reads, updates, and deletes to-do items through a REST API with in-memory storage. | ![Python][tech-python] ![FastAPI][tech-fastapi] ![Pydantic][tech-pydantic]<br>![Uvicorn][tech-uvicorn] ![Swagger UI][tech-swagger-ui] | Route design, JSON request validation, HTTP status codes, and manual API testing. | 🟢 Completed |

[tech-apache-airflow]: https://img.shields.io/badge/Apache%20Airflow-334155?style=flat&logo=apacheairflow&logoColor=white
[tech-aws-ec2-deployment-demo]: https://img.shields.io/badge/AWS%20EC2%20%28deployment%20demo%29-334155?style=flat
[tech-csharp]: https://img.shields.io/badge/C%23-334155?style=flat
[tech-databricks-jobs]: https://img.shields.io/badge/Databricks%20Jobs-334155?style=flat&logo=databricks&logoColor=white
[tech-dbt]: https://img.shields.io/badge/dbt-334155?style=flat
[tech-delta-lake]: https://img.shields.io/badge/Delta%20Lake-334155?style=flat
[tech-docker-compose]: https://img.shields.io/badge/Docker%20Compose-334155?style=flat&logo=docker&logoColor=white
[tech-dotnet]: https://img.shields.io/badge/.NET-334155?style=flat&logo=dotnet&logoColor=white
[tech-duckdb-sql]: https://img.shields.io/badge/DuckDB%20SQL-334155?style=flat&logo=duckdb&logoColor=white
[tech-fastapi]: https://img.shields.io/badge/FastAPI-334155?style=flat&logo=fastapi&logoColor=white
[tech-github-actions]: https://img.shields.io/badge/GitHub%20Actions-334155?style=flat&logo=githubactions&logoColor=white
[tech-html]: https://img.shields.io/badge/HTML-334155?style=flat&logo=html5&logoColor=white
[tech-javascript]: https://img.shields.io/badge/JavaScript-334155?style=flat&logo=javascript&logoColor=white
[tech-pandas]: https://img.shields.io/badge/pandas-334155?style=flat&logo=pandas&logoColor=white
[tech-parquet]: https://img.shields.io/badge/Parquet-334155?style=flat
[tech-postgresql]: https://img.shields.io/badge/PostgreSQL-334155?style=flat&logo=postgresql&logoColor=white
[tech-power-bi]: https://img.shields.io/badge/Power%20BI-334155?style=flat
[tech-psycopg]: https://img.shields.io/badge/Psycopg-334155?style=flat
[tech-pydantic]: https://img.shields.io/badge/Pydantic-334155?style=flat&logo=pydantic&logoColor=white
[tech-python]: https://img.shields.io/badge/Python-334155?style=flat&logo=python&logoColor=white
[tech-react]: https://img.shields.io/badge/React-334155?style=flat&logo=react&logoColor=white
[tech-requests]: https://img.shields.io/badge/Requests-334155?style=flat
[tech-spark-sql]: https://img.shields.io/badge/Spark%20SQL-334155?style=flat&logo=apachespark&logoColor=white
[tech-sql]: https://img.shields.io/badge/SQL-334155?style=flat
[tech-swagger-ui]: https://img.shields.io/badge/Swagger%20UI-334155?style=flat&logo=swagger&logoColor=white
[tech-typescript]: https://img.shields.io/badge/TypeScript-334155?style=flat&logo=typescript&logoColor=white
[tech-unity-catalog]: https://img.shields.io/badge/Unity%20Catalog-334155?style=flat
[tech-uvicorn]: https://img.shields.io/badge/Uvicorn-334155?style=flat
