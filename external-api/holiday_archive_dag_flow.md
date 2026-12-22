# Holiday Archive DAG Execution Flow

**DAG ID:** `banjos_rest_api_nager_holidays_archive_to_snowflake_manual_ingestion`  
**Schedule:** `None` (manually triggered standalone backfill DAG)  
**Built by:** `build_nager_holidays_archive_dag()` in `iris-airflow/iris_ingestion_dags/nager_holidays_archive_dag.py`  
**Config source:** `iris-airflow/iris_ingestion_dags/config/standalone/banjos/rest_api_nager_holidays_archive.yml` merged with Airflow Variable `banjos_rest_api_nager_holidays_archive_to_snowflake`

## Task Order

```
provision_nager_holidays_airbyte
  → trigger_sync
  → grant_select_to_roles
```

*(Note: this standalone DAG has no `TaskGroup` prefix, no `validate_and_fetch_stores` task, no pre-delete task, and no `publish_ingestion_asset` task. It uses `sync_mode: full_refresh` with `destination_sync_mode: overwrite`.)*

---

## Task 1: `provision_nager_holidays_airbyte`

- **File:** `iris-airflow/iris_ingestion_dags/nager_holidays_archive_dag.py` → `provision(...)` → `iris-airflow/iris_ingestion_dags/tasks/airbyte.py`
- **What it does:**
  1. Authenticates to Airbyte with OAuth credentials from AWS Secrets Manager.
  2. Creates/updates the custom REST API source (`banjos_rest_api_nager_holidays_archive...`) pointing at `https://date.nager.at/` with:
     - `country_code`: `AU`
     - `years`: `[2023, 2024, 2025, 2026]` (default; can be overridden via Airflow Variable)
     - Request path: `api/v3/PublicHolidays/{{ stream_slice['year'] }}/{{ config['country_code'] }}`
  3. Ensures the Snowflake destination (`RAW_HOLIDAYS`) and connection exist (`split_stream_tasks: false`, one connection for `nager_holidays_archive_raw`).
- **Returns (saved to XCom):** The Airbyte `connection_id` string.

---

## Task 2: `trigger_sync`

- **File:** `iris-airflow/iris_ingestion_dags/nager_holidays_archive_dag.py` → `airbyte.trigger_task(...)`
- **What it does:**
  1. Reads the `connection_id` from Task 1's XCom via Jinja template.
  2. Triggers an Airbyte sync job for that connection and waits until it finishes (`asynchronous: false`, timeout `10800s`, polls every `30s`).
  3. Airbyte loops over every year in `config['years']`, calls `https://date.nager.at/api/v3/PublicHolidays/<year>/AU`, and **overwrites** `RAW_HOLIDAYS.NAGER_HOLIDAYS_ARCHIVE_RAW` (`sync_mode: full_refresh`, `destination_sync_mode: overwrite`).
     - *(Because Airbyte swaps in a new table on `overwrite`, existing grants on the old table are dropped — Task 3 re-grants `SELECT` to `DBT_ROLE`.)*

---

## Task 3: `grant_select_to_roles`

- **File:** `iris-airflow/iris_ingestion_dags/nager_holidays_archive_dag.py` → `airbyte.grant_select_task(...)` → `snowflake.grant_select(...)` (`iris-airflow/iris_ingestion_dags/connectors/snowflake.py`)
- **What it does:**
  1. Connects to Snowflake as `AIRBYTE_USER` / `AIRBYTE_ROLE`.
  2. Runs `GRANT USAGE ON SCHEMA ... TO ROLE DBT_ROLE` (ignores permission warning if already granted / not owner).
  3. Runs `GRANT SELECT ON TABLE ...NAGER_HOLIDAYS_ARCHIVE_RAW TO ROLE DBT_ROLE` so dbt can read the newly swapped table.
