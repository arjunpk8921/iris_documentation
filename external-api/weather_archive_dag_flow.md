# Weather Archive DAG Execution Flow

**DAG ID:** `banjos_rest_api_open_meteo_archive_to_snowflake_manual_ingestion`  
**Schedule:** `None` (manually triggered standalone backfill DAG)  
**Built by:** `build_open_meteo_archive_dag()` in `iris-airflow/iris_ingestion_dags/open_meteo_archive_dag.py`  
**Config source:** `iris-airflow/iris_ingestion_dags/config/standalone/banjos/rest_api_open_meteo_archive.yml` merged with Airflow Variable `banjos_rest_api_open_meteo_archive_to_snowflake`

## Task Order

```
validate_and_fetch_stores
  → provision_weather_airbyte
  → delete_existing_range
  → trigger_sync
  → grant_select_to_roles
```

*(Note: unlike the daily weather DAG, this standalone DAG has no `TaskGroup` prefix on task IDs and no `publish_ingestion_asset` task.)*

---

## Task 1: `validate_and_fetch_stores`

- **File:** `iris-airflow/iris_ingestion_dags/tasks/open_meteo_archive.py`
- **Function:** `validate_and_fetch_stores(config, **context)`
- **Step-by-step calls:**
  1. `_resolve_date_window(config)`
     - Reads `date_mode` (defaults to `"variables"`).
     - Checks `source.config.start_date` and `source.config.end_date` first.
     - If either is empty/unset, falls back to Airflow Variables `weather_history_start_date` and `weather_history_end_date`.
     - Validates both dates are in `YYYY-MM-DD` format and `start_date <= end_date` (otherwise raises `ValueError` and stops immediately).
     - Returns `(start_date, end_date)`.
  2. `_resolve_destination_config(config)`
     - Calls `loader.resolve_config(destination, region)` to fetch secrets (like `${BANJOS_SNOWFLAKE_PRIVATE_KEY}`) from AWS Secrets Manager.
     - Returns `(destination_config, region)` (uses `AIRBYTE_USER` / `AIRBYTE_ROLE`).
  3. `_resolve_store_lookup_config(config, destination_config)`
     - Copies `destination_config` and overrides `username` and `role` from `config["store_lookup"]` (`DBT_USER` / `DBT_ROLE`).
     - *(Keeps `warehouse`, `database`, `host`, `credentials` from `destination_config`.)*
  4. `snowflake.connect(lookup_config)` (`iris-airflow/iris_ingestion_dags/connectors/snowflake.py`)
     - Opens Snowflake session as `DBT_USER` / `DBT_ROLE`.
     - Runs `SELECT RETAIL_STORE_ID, LATITUDE, LONGITUDE, TIME_ZONE FROM "<DB>".MART.DIM_STORE WHERE IS_CURRENT = TRUE ORDER BY RETAIL_STORE_ID`.
     - Validates every store has valid numeric `RETAIL_STORE_ID`, finite `latitude` (-90..90) and `longitude` (-180..180), and a valid IANA `TIME_ZONE`.
     - Builds `stores` list: `[{"retail_store_id", "latitude", "longitude", "timezone"}, ...]`.
     - Closes `lookup_config` connection.
  5. Skips the daily `yesterday` branch and does **not** touch `RAW_WEATHER.OPEN_METEO_ARCHIVE_RAW` in this task (deletion happens in Task 3).
- **Returns (saved to XCom):**
  ```python
  {
      "stores": [...],
      "start_date": "YYYY-MM-DD",
      "end_date": "YYYY-MM-DD",
      "load_id": "<uuid4>",
  }
  ```

---

## Task 2: `provision_weather_airbyte`

- **File:** `iris-airflow/iris_ingestion_dags/tasks/open_meteo_archive.py`
- **Function:** `provision_weather_airbyte(config, tenant_name, **context)`
- **What it does:**
  1. Calls `_runtime_metadata(context)` to pull Task 1's return dict from XCom (`validate_and_fetch_stores`).
  2. Deep-copies `config` and injects `stores`, `start_date`, `end_date`, and `load_id` into `source["config"]`.
     - *(Unlike the daily DAG, there is no `partitions` list — Airbyte routes over `config['stores']` using the single `start_date`/`end_date` window.)*
  3. Calls `airbyte.provision_connection(tenant_name, region, connection)` (`iris-airflow/iris_ingestion_dags/tasks/airbyte.py`).
     - Authenticates to Airbyte with OAuth credentials from AWS Secrets Manager.
     - Creates/updates the custom REST API source (`banjos_rest_api_open_meteo_archive...`) with the injected `stores`, `start_date`, `end_date`, and `load_id`.
     - Ensures the Snowflake destination (`RAW_WEATHER`) and connection exist.
- **Returns (saved to XCom):** The Airbyte `connection_id` string.

---

## Task 3: `delete_existing_range`

- **File:** `iris-airflow/iris_ingestion_dags/open_meteo_archive_dag.py` → `iris-airflow/iris_ingestion_dags/connectors/snowflake.py`
- **Functions:** `_delete_existing_archive_range(connection, stream, **context)` → `snowflake.delete_date_range(...)`
- **What it does:**
  1. Pulls Task 1's XCom (`validate_and_fetch_stores`) to get `start_date` and `end_date`.
  2. Resolves `connection["destination"]` with AWS Secrets Manager (connects as `AIRBYTE_USER` / `AIRBYTE_ROLE`).
  3. Checks `INFORMATION_SCHEMA.TABLES` for `RAW_WEATHER.OPEN_METEO_ARCHIVE_RAW`.
     - If the table doesn't exist yet (first run), skips cleanly and returns `0`.
  4. If the table exists, deletes prior rows matching that **exact** `(START_DATE, END_DATE)` chunk:
     ```sql
     DELETE FROM "<DB>"."RAW_WEATHER"."OPEN_METEO_ARCHIVE_RAW"
     WHERE "START_DATE"::DATE = %s::DATE
       AND "END_DATE"::DATE = %s::DATE
     ```
  5. Closes the Snowflake connection.
- **Returns (saved to XCom):** Number of deleted rows (`int`).

---

## Task 4: `trigger_sync`

- **File:** `iris-airflow/iris_ingestion_dags/open_meteo_archive_dag.py` → `airbyte.trigger_task(...)`
- **What it does:**
  1. Reads the `connection_id` from Task 2's XCom via Jinja template.
  2. Triggers an Airbyte sync job for that connection and waits until it finishes (`asynchronous: false`, timeout `10800s`, polls every `30s`).
  3. Airbyte loops over every store in `config['stores']` (concurrency `1`), calls `https://archive-api.open-meteo.com/v1/archive?...` for `[start_date, end_date]`, and appends the JSON responses into `RAW_WEATHER.OPEN_METEO_ARCHIVE_RAW` with a fresh `_AIRBYTE_EXTRACTED_AT`.

---

## Task 5: `grant_select_to_roles`

- **File:** `iris-airflow/iris_ingestion_dags/open_meteo_archive_dag.py` → `airbyte.grant_select_task(...)` → `snowflake.grant_select(...)` (`iris-airflow/iris_ingestion_dags/connectors/snowflake.py`)
- **What it does:**
  1. Connects to Snowflake as `AIRBYTE_USER` / `AIRBYTE_ROLE`.
  2. Runs `GRANT USAGE ON SCHEMA ... TO ROLE DBT_ROLE` (ignores permission warning if already granted / not owner).
  3. Runs `GRANT SELECT ON TABLE ...OPEN_METEO_ARCHIVE_RAW TO ROLE DBT_ROLE` so dbt can always read the table.
