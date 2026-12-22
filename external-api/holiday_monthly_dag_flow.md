# Holiday Monthly DAG Execution Flow

**DAG ID:** `banjos_rest_api_nager_holidays_to_snowflake_monthly_ingestion`  
**Schedule:** Monthly cadence (configured in `iris_airflow_settings` under `cadences.monthly`, e.g. `"30 3 10 * *"` — 10th of each month)  
**Built by:** `build_ingestion_dag()` and `build_airbyte_group()` in `iris-airflow/iris_ingestion_dags/ingestion_dags.py` (lines 206–310, 524–548)  
**Config source:** `iris-airflow/iris_ingestion_dags/config/tenants/banjos/source/rest_api_nager_holidays.yml` merged with Airflow Variable `banjos_rest_api_nager_holidays_to_snowflake`

## Task Order

```
rest_api_ingestion.provision_connections
  → rest_api_ingestion.trigger_sync_nager_holidays_raw
  → grant_select_to_roles
  → publish_ingestion_asset
```

*(Note: because `sync_mode` is `full_refresh`, there is no cursor-seeding task (`discover_cursors`) and no pre-fetch/validation task like Open-Meteo. Airbyte itself computes the current and next calendar year at sync time.)*

---

## Task 1: `rest_api_ingestion.provision_connections`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `provision(...)` → `iris-airflow/iris_ingestion_dags/tasks/airbyte.py`
- **What it does:**
  1. Because `split_stream_tasks: true` is set in `rest_api_nager_holidays.yml`, it provisions a per-stream Airbyte connection for `nager_holidays_raw`.
  2. Authenticates to Airbyte with OAuth credentials from AWS Secrets Manager.
  3. Creates/updates the custom REST API source (`banjos_rest_api_nager_holidays...`) pointing at `https://nagerholidays.com/` with `country_code: AU`.
     - The Airbyte manifest dynamically partitions over the **current and following calendar year**:
       `[now_utc().strftime('%Y') | int, (now_utc().strftime('%Y') | int) + 1]`
     - Request path: `api/v4/Holidays/{{ config['country_code'] }}/{{ stream_slice['year'] }}`
  4. Ensures the Snowflake destination (`RAW_HOLIDAYS`) and connection exist.
- **Returns (saved to XCom):** Mapping containing the Airbyte `connection_id` for `nager_holidays_raw`.

---

## Task 2: `rest_api_ingestion.trigger_sync_nager_holidays_raw`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `airbyte.trigger_task(...)`
- **What it does:**
  1. Reads the `connection_id` for `nager_holidays_raw` from Task 1's XCom via Jinja template.
  2. Triggers an Airbyte sync job for that connection and waits until it finishes (`asynchronous: false`, timeout `10800s`, polls every `30s`).
  3. Airbyte calls `https://nagerholidays.com/api/v4/Holidays/AU/<current_year>` and `https://nagerholidays.com/api/v4/Holidays/AU/<next_year>`.
  4. Appends the returned holiday records into `RAW_HOLIDAYS.NAGER_HOLIDAYS_RAW` with a fresh `_AIRBYTE_EXTRACTED_AT` (`sync_mode: full_refresh`, `destination_sync_mode: append`).
     - *(Deduplication happens downstream in dbt view `stg_holidays_nager_daily` by `(country_code, holiday_date, holiday_name)` keeping the latest `_airbyte_extracted_at`.)*

---

## Task 3: `grant_select_to_roles`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `airbyte.grant_select_task(...)` → `snowflake.grant_select(...)` (`iris-airflow/iris_ingestion_dags/connectors/snowflake.py`)
- **What it does:**
  1. Connects to Snowflake as `AIRBYTE_USER` / `AIRBYTE_ROLE`.
  2. Runs `GRANT USAGE ON SCHEMA ... TO ROLE DBT_ROLE` (ignores permission warning if already granted / not owner).
  3. Runs `GRANT SELECT ON TABLE ...NAGER_HOLIDAYS_RAW TO ROLE DBT_ROLE` so dbt can always read the table.

---

## Task 4: `publish_ingestion_asset`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py`
- **What it does:** Empty marker task that emits the Airflow asset event (`iris://banjos/ingestion/rest_api_nager_holidays_to_snowflake_monthly`).
  - `schedules_dbt` is not set to `false` in `rest_api_nager_holidays.yml`, so it defaults to `true`.
