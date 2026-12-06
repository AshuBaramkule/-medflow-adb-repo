# MedFlow: Databricks Repo

PySpark and Delta Lake notebooks for the Bronze, Silver and Gold layers of a healthcare lakehouse.

This repository holds the **Azure Databricks** notebooks. Pipelines and orchestration live in the companion repo: [medflow-adf](https://github.com/<your-username>/medflow-adf).

## About

The notebooks are generic and parameter-driven. Azure Data Factory reads the load configuration from a metadata table and passes it in at run time, so the same notebooks load every table from both PostgreSQL and CSV sources.

## Project Explanation

**The problem.** Data lived in different places, was combined manually, new data wasn't picked up automatically, and nobody noticed when reports went stale.

**What I built**

1. **Ingestion.** ADF copies data from PostgreSQL and from CSV files in ADLS into a landing area, using timestamped folders so no file is overwritten.
2. **Metadata-driven design.** A `table_config` table in Azure SQL says which tables to load, from where, and with which load type (full, merge or append). One generic pipeline serves every table, so adding a table means adding a row.
3. **Incremental loading.** A watermark table tracks the last load. Postgres is filtered by a watermark column, and CSV files by last-modified time.
4. **Transformation.** Reusable Databricks notebooks load landing to Bronze (append, full history), then Bronze to Silver (overwrite, merge or append). Gold tables (patient 360, hospital daily summary, lab test trends) were built from a source-to-target mapping document.
5. **Monitoring.** Every table load writes to an audit table. A Logic App sends an HTML summary email, with Success or Failed in the subject.
6. **Security and governance.** Secrets are in Key Vault, access uses managed identity, and tables are governed in Unity Catalog.
7. **Delivery.** ADF and Databricks are both integrated with GitHub, using feature branches and pull requests.
8. **Consumption.** There is a Databricks dashboard, a Genie agent, and Genie One for business users.

**Design decisions**

- **Why metadata-driven?** No code changes for new tables, consistent behaviour, and one place to control which tables run (`is_active`).
- **How are failures handled?** The failure path updates the audit row to Failed. A Fail activity then marks the pipeline as failed, so it doesn't falsely show Success.
- **How is one run's data grouped?** The master pipeline passes its own run id to every child pipeline, and the email reads all audit rows for that id.
- **How does the Silver merge work?** It merges on the key. Matched rows update every column except `insert_timestamp`, and unmatched rows are inserted.
- **What if no new file arrives?** The notebook exits cleanly with a "no new files" message, and the audit row shows Success with 0 records.

**Problems solved**

- Pipeline showed Success even when a table failed, fixed with a Fail activity.
- Incremental CSV run failed when there was no new file, fixed with a path check and a clean exit.
- Null merge keys broke the notebook parameters, fixed with `coalesce`.
- Azure SQL free tier timed out on first connection, fixed with activity retries.

## Architecture

```mermaid
flowchart LR
    L[Landing files] --> B[(Bronze<br/>raw, append)]
    B --> S[(Silver<br/>clean, current)]
    S --> G[(Gold<br/>business tables)]
    G --> C[Dashboard and Genie]
```

| Layer | Contents | Write mode |
|---|---|---|
| Bronze | Raw data with landing and insert timestamps | Append |
| Silver | Latest clean copy of each source table | Overwrite, merge or append |
| Gold | Joined, aggregated reporting tables | Full rebuild |

## Tech stack

Azure Databricks, PySpark, Delta Lake, Unity Catalog, Azure Data Lake Storage Gen2, GitHub.

## Features

- Reusable landing-to-Bronze and Bronze-to-Silver notebooks
- Full, merge (upsert) and append load types
- Merge key validation and detailed run logging
- Clean exit when no new files arrive
- Record counts returned to ADF for auditing
- Gold notebooks generated from a source-to-target mapping document
- Dashboard and Genie spaces built on the Gold layer

## Notebooks

| Notebook | Purpose |
|---|---|
| `landing_to_bronze` | Reads landed files (Parquet or CSV) and appends to Bronze |
| `bronze_to_silver` | Loads the newest batch into Silver using the configured load type |
| `prepare_calendar_table` | Builds the date dimension |
| `gold/patient_360` | One row per patient |
| `gold/hospital_daily_summary` | One row per hospital per day |
| `gold/lab_test_trends` | Lab test trends over time |

## Repository structure

```
landing_to_bronze
bronze_to_silver
prepare_calendar_table
gold/
  patient_360
  hospital_daily_summary
  lab_test_trends
  STTM.xlsx
```
