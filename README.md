# Airflow + dbt practice pipelines

Four small Apache Airflow DAGs I built during week 3 of the Ironhack Data Engineering bootcamp, running in Docker with a Postgres metadata database. Each one practises a different Airflow idea.

| DAG | What it does | What I practised |
|---|---|---|
| `imdb_tv_analysis_dag` | Calls the IMDb API (RapidAPI) once a day, saves the raw JSON and pulls out the top 5 most popular TV shows | Daily schedule, retries, reading an API key from the environment |
| `api_health_monitor` | Checks whether a website responds in time, branches to "healthy" or "unhealthy", and writes a small report | `BranchPythonOperator`, trigger rules, XCom |
| `sales_dbt_pipeline` | Runs `dbt debug` and then `dbt build` on a small sales model in DuckDB, including a test that fails if any total is not positive | Running dbt from Airflow |
| `email_dag` | Sends a test e-mail through Gmail SMTP | Airflow e-mail settings and secrets via `.env` |

## Project layout

```
dags/           the four DAGs
dbt_project/    dbt project (DuckDB): one model and one data test
data/sales.csv  small input file for the dbt model
dockerfile      Airflow image with git and dbt-duckdb
docker-compose.yml  Airflow (standalone) + Postgres
```

## Run it

1. Copy `.env.example` to `.env` and fill in your Gmail address, a Gmail app password and a RapidAPI key.
2. `docker compose up -d --build`
3. Open http://localhost:8081 and switch on the DAG you want to try. The login for `airflow standalone` is printed in the container logs.

To check the dbt output: `python verify_duckdb.py` (needs `pip install duckdb`).

## Notes

- `.env`, Airflow logs, dbt `target/` and the DuckDB file are git-ignored, so the repo only holds code and config.
- This is practice work. My larger end-to-end project is [FreshTrack](https://github.com/GazelleCodes/Freshtrack).
