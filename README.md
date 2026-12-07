# Engineering Lab

*Learning in public, one experiment at a time.*

My hands-on projects cover data pipelines, reporting, and application development. Each entry links to its standalone repository and summarizes what it does, the technologies it uses, and the engineering concepts I’m practicing.

## Contents

- [Data Engineering](#data-engineering)
- [Software Engineering](#software-engineering)

**Status legend** · 🟢 Completed · 🟡 Experimenting/In Progress

Completed means the documented functionality and learning objectives have been met.

## Data Engineering

| Project | Description | Tech Stack | Learning Focus | Status |
| --- | --- | --- | --- | --- |
| [Bidding & FX](https://github.com/lordyestalani/Bidding-Project-Compact) | Ingests ECB exchange rates through Frankfurter and lets users model how PHP/USD rates affect estimated profit on planned project cash flows. | ![Python][tech-python] ![FastAPI][tech-fastapi]<br>![TypeScript][tech-typescript] ![React][tech-react]<br>![PostgreSQL][tech-postgresql] ![dbt][tech-dbt]<br>![Apache Airflow][tech-apache-airflow]<br>![Docker Compose][tech-docker-compose]<br>![GitHub Actions][tech-github-actions] | Source provenance, atomic rate publication, historical backfills, and decimal-precision valuation. | 🟢 Completed |
| [Philippine Weather Analytics Pipeline](https://github.com/lordyestalani/Weather-Analytics-Pipeline) | Collects and versions Open-Meteo hourly forecasts for Manila, Cebu, and Davao, then summarizes them in Power BI. | ![Python][tech-python] ![Open-Meteo][tech-open-meteo]<br>![Apache Airflow][tech-apache-airflow]<br>![PostgreSQL][tech-postgresql] ![Power BI][tech-power-bi]<br>![Docker Compose][tech-docker-compose]<br>![AWS EC2][tech-aws-ec2]<br>(deployment demo) | Scheduled API ingestion, schema validation, idempotent snapshot loads, and date-based recovery. | 🟢 Completed |
| [Olist Databricks Medallion Pipeline](https://github.com/lordyestalani/Simple-Olist-Databricks-Medallion-Pipeline) | Backfills Olist orders by purchase month and summarizes delivery delays by customer state. | ![Databricks Jobs][tech-databricks-jobs]<br>![Spark SQL][tech-spark-sql] ![Delta Lake][tech-delta-lake]<br>![Unity Catalog][tech-unity-catalog] | Parameterized notebook jobs, month-scoped Delta overwrites, and reconciliation across Bronze, Silver, and Gold. | 🟢 Completed |
| [Olist Sales and Freight Pipeline](https://github.com/lordyestalani/Simple-Olist-DuckDB-Medallion-Pipeline) | Turns five Olist CSVs into monthly sales and freight reports by product category and customer state. | ![Python][tech-python] ![DuckDB SQL][tech-duckdb-sql]<br>![Parquet][tech-parquet] ![Apache Airflow][tech-apache-airflow]<br>![Power BI][tech-power-bi] ![Docker Compose][tech-docker-compose] | Repeatable monthly backfills, join cardinality, and reconciliation of dashboard measures with SQL. | 🟢 Completed |
| [Philippine Trade Trends](https://github.com/lordyestalani/UNCTAD-Trade-Analytics-Pipeline) | Loads UNCTAD merchandise data and compares Philippine exports, imports, and trade balances with four regional peers in Power BI. | ![Python][tech-python] ![pandas][tech-pandas]<br>![PostgreSQL][tech-postgresql]<br>![Power BI][tech-power-bi] ![Docker Compose][tech-docker-compose] | CSV validation, transactional upserts, and reporting views at the country-year grain. | 🟢 Completed |

## Software Engineering

| Project | Description | Tech Stack | Learning Focus | Status |
| --- | --- | --- | --- | --- |
| [Reviewie](https://github.com/lordyestalani/reviewie-app) | Turns PDF readings into study cards and quizzes with source citations, offline review, and optional AI feedback. | ![Svelte][tech-svelte] ![TypeScript][tech-typescript]<br>![PDF.js][tech-pdf-js] ![IndexedDB][tech-indexeddb]<br>![Cloudflare Workers][tech-cloudflare-workers]<br>![Workers AI][tech-workers-ai]<br>![Cloudflare Durable Objects][tech-cloudflare-durable-objects] | Browser-local PDF processing and persistence, source-grounded generation, and hosted inference quotas. | 🟡 Experimenting/In Progress |
| [Hedwig](https://github.com/lordyestalani/hedwig) | Single-room chat project with a REST API for posting messages and reading recent in-memory history. | ![Python][tech-python] ![FastAPI][tech-fastapi]<br>![Pydantic][tech-pydantic] ![Uvicorn][tech-uvicorn] | Request validation and message history, with Kafka and WebSocket delivery planned. | 🟡 Experimenting/In Progress |
| [Scientific Calculator](https://github.com/lordyestalani/Scientific-Calculator) | Implements arithmetic, powers, roots, logarithms, and trigonometry across four command-line and browser implementations. | ![Python][tech-python] ![JavaScript][tech-javascript]<br>![TypeScript][tech-typescript] ![HTML][tech-html]<br>![C#][tech-csharp] ![.NET][tech-dotnet] | Input validation, math domain errors, numeric types, and floating-point behavior across languages. | 🟢 Completed |
| [Simple FastAPI Demo](https://github.com/lordyestalani/Simple-FastAPI-Demo) | Creates, reads, updates, and deletes to-do items through a REST API with in-memory storage. | ![Python][tech-python] ![FastAPI][tech-fastapi]<br>![Pydantic][tech-pydantic] ![Uvicorn][tech-uvicorn]<br>![Swagger UI][tech-swagger-ui] | Route design, JSON request validation, HTTP status codes, and manual API testing. | 🟢 Completed |

[tech-apache-airflow]: https://img.shields.io/badge/Apache%20Airflow-E6E6E6?style=flat-square&logo=apacheairflow&logoColor=black
[tech-aws-ec2]: https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square
[tech-cloudflare-durable-objects]: https://img.shields.io/badge/Cloudflare%20Durable%20Objects-F38020?style=flat-square&logo=cloudflare&logoColor=white
[tech-cloudflare-workers]: https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=black
[tech-csharp]: https://img.shields.io/badge/C%23-239120?style=flat-square
[tech-databricks-jobs]: https://img.shields.io/badge/Databricks%20Jobs-FF3621?style=flat-square&logo=databricks&logoColor=white
[tech-dbt]: https://img.shields.io/badge/dbt-FF694B?style=flat-square
[tech-delta-lake]: https://img.shields.io/badge/Delta%20Lake-003B5C?style=flat-square
[tech-docker-compose]: https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white
[tech-dotnet]: https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white
[tech-duckdb-sql]: https://img.shields.io/badge/DuckDB%20SQL-FFF000?style=flat-square&logo=duckdb&logoColor=black
[tech-fastapi]: https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white
[tech-github-actions]: https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white
[tech-html]: https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white
[tech-indexeddb]: https://img.shields.io/badge/IndexedDB-5145CD?style=flat-square
[tech-javascript]: https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black
[tech-open-meteo]: https://img.shields.io/badge/Open--Meteo-3175C2?style=flat-square
[tech-pandas]: https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white
[tech-parquet]: https://img.shields.io/badge/Parquet-50ABF1?style=flat-square
[tech-pdf-js]: https://img.shields.io/badge/PDF.js-D04439?style=flat-square
[tech-postgresql]: https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white
[tech-power-bi]: https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square
[tech-pydantic]: https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white
[tech-python]: https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white
[tech-react]: https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black
[tech-spark-sql]: https://img.shields.io/badge/Spark%20SQL-E25A1C?style=flat-square&logo=apachespark&logoColor=white
[tech-svelte]: https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white
[tech-swagger-ui]: https://img.shields.io/badge/Swagger%20UI-85EA2D?style=flat-square&logo=swagger&logoColor=black
[tech-typescript]: https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white
[tech-unity-catalog]: https://img.shields.io/badge/Unity%20Catalog-FF3621?style=flat-square
[tech-uvicorn]: https://img.shields.io/badge/Uvicorn-499848?style=flat-square
[tech-workers-ai]: https://img.shields.io/badge/Workers%20AI-BF5700?style=flat-square
