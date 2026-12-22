# Daily Weather DAG Execution Flow

**DAG ID:** `banjos_rest_api_open_meteo_daily_to_snowflake_daily_ingestion`  
**Built by:** `build_ingestion_dag()` and `build_open_meteo_archive_group()` in `iris-airflow/iris_ingestion_dags/ingestion_dags.py` (lines 517–607)  
**Config source:** `rest_api_open_meteo_daily.yml` merged with Airflow Variable `banjos_rest_api_open_meteo_daily_to_snowflake`

## Task Order

```
rest_api_ingestion.validate_and_fetch_stores
  → rest_api_ingestion.provision_weather_airbyte
  → rest_api_ingestion.trigger_sync
  → grant_select_to_roles
  → publish_ingestion_asset
```

---

## Task 1: `rest_api_ingestion.validate_and_fetch_stores`

- **File:** `iris-airflow/iris_ingestion_dags/tasks/open_meteo_archive.py`
- **Function:** `validate_and_fetch_stores(config, **context)`
- **Step-by-step calls:**
  1. `_resolve_date_window(config)`
     - Reads `date_mode` (`"yesterday"`).
     - Calls `Variable.get("weather_daily_start_date", default=None)` and `Variable.get("weather_daily_end_date", default=None)`.
     - On a normal scheduled run both are unset → returns `(None, None)`.
     - *(If only one is set or `start > end`, it raises `ValueError` and stops immediately.)*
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
  5. `has_manual_daily_window` is `False` (since `start_date`/`end_date` are `None`), so it skips the manual branch.
  6. `snowflake.connect(destination_config)` (now as `AIRBYTE_USER` / `AIRBYTE_ROLE`, which owns `RAW_WEATHER`):
     - Calls `_fetch_last_actual_dates(cursor, config, destination_config)`:
       - Calls `_daily_table_target(...)` to get `(database, schema, table_name, qualified_table)`.
       - Calls `_daily_table_exists(...)` (`INFORMATION_SCHEMA.TABLES`).
         - If missing → returns `(False, {})`.
       - If exists → runs:
         ```sql
         SELECT "RETAIL_STORE_ID", MAX("START_DATE"::DATE)
         FROM "<DB>"."RAW_WEATHER"."OPEN_METEO_DAILY_RAW"
         WHERE "START_DATE"::DATE < CONVERT_TIMEZONE("TIME_ZONE", "_AIRBYTE_EXTRACTED_AT")::DATE
         GROUP BY "RETAIL_STORE_ID"
         ```
       - Returns `(True, {store_id: last_actual_date, ...})`.
     - For each store in `stores`:
       - Computes `store_today` in that store's timezone.
       - `store_yesterday = store_today - 1 day`
       - `store_end = store_today + 10 days`
       - If `last_actual` exists for that store → `store_start = min(store_yesterday, last_actual + 1 day)`, else `store_yesterday`.
       - Caps `store_start` at `store_today - 92 days` (logs a `WARNING` if capped).
       - Appends one partition dict per day from `store_start` through `store_end` into `partitions`.
     - Computes overall `start_date` = earliest `start_date` in `partitions`, `end_date` = latest `end_date` in `partitions`.
     - Calls `_delete_existing_daily_window(cursor, config, destination_config, partitions, table_exists=table_exists)`:
       - If `table_exists` is `False`, skips delete.
       - Groups `partitions` by `retail_store_id` to find each store's `(store_min, store_max)`.
       - For each store, runs `DELETE FROM <qualified_table> WHERE "RETAIL_STORE_ID" = %s AND "START_DATE" <= %s AND "END_DATE" >= %s`.
     - Closes `destination_config` connection.
- **Returns (saved to XCom):**
  ```python
  {
      "stores": [...],
      "start_date": "YYYY-MM-DD",
      "end_date": "YYYY-MM-DD",
      "load_id": "<uuid4>",
      "partitions": [{"retail_store_id", "latitude", "longitude", "timezone", "start_date", "end_date"}, ...],
  }
  ```

---

## Task 2: `rest_api_ingestion.provision_weather_airbyte`

- **File:** `iris-airflow/iris_ingestion_dags/tasks/open_meteo_archive.py`
- **Function:** `provision_weather_airbyte(config, tenant_name, **context)`
- **What it does:**
  1. Calls `_runtime_metadata(context)` to pull Task 1's return dict from XCom (`rest_api_ingestion.validate_and_fetch_stores`).
  2. Deep-copies `config` and injects `partitions` and `load_id` into `source["config"]`.
  3. Calls `airbyte.provision_connection(tenant_name, region, connection)` (`iris-airflow/iris_ingestion_dags/tasks/airbyte.py`).
     - Authenticates to Airbyte with OAuth credentials from AWS Secrets Manager.
     - Creates/updates the custom REST API source (`banjos_rest_api_open_meteo_daily...`) with the new `partitions` and `load_id`.
     - Ensures the Snowflake destination (`RAW_WEATHER`) and connection exist.
- **Returns (saved to XCom):** The Airbyte `connection_id` string.

---

## Task 3: `rest_api_ingestion.trigger_sync`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `airbyte.trigger_task(...)`
- **What it does:**
  1. Reads the `connection_id` from Task 2's XCom via Jinja template.
  2. Triggers an Airbyte sync job for that connection and waits until it finishes (`asynchronous: false`, timeout `3600s`, polls every `30s`).
  3. Airbyte loops over every partition in `config['partitions']`, calls `https://api.open-meteo.com/v1/forecast?...`, and appends the JSON responses into `RAW_WEATHER.OPEN_METEO_DAILY_RAW` with a fresh `_AIRBYTE_EXTRACTED_AT`.

---

## Task 4: `grant_select_to_roles`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `airbyte.grant_select_task(...)` → `snowflake.grant_select(...)` (`iris-airflow/iris_ingestion_dags/connectors/snowflake.py`)
- **What it does:**
  1. Connects to Snowflake as `AIRBYTE_USER` / `AIRBYTE_ROLE`.
  2. Runs `GRANT USAGE ON SCHEMA ... TO ROLE DBT_ROLE` (ignores permission warning if already granted / not owner).
  3. Runs `GRANT SELECT ON TABLE ...OPEN_METEO_DAILY_RAW TO ROLE DBT_ROLE` so dbt can always read the table.

---

## Task 5: `publish_ingestion_asset`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py`
- **What it does:** Empty marker task that emits the Airflow asset event (`iris://banjos/ingestion/rest_api_open_meteo_daily_to_snowflake_daily`). Because `schedules_dbt: false` is set in `rest_api_open_meteo_daily.yml`, the daily dbt DAG does **not** wait for it — dbt picks up the new weather rows on its next scheduled run.
