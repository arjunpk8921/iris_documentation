# D365 Business Central Daily DAG Execution Flow

**DAG ID:** `banjos_d365_to_snowflake_daily_ingestion`  
**Schedule:** Daily cadence (configured in `iris_airflow_settings` under `cadences.daily`, `"30 3 * * *"` in `Australia/Sydney` timezone)  
**Built by:** `build_ingestion_dag()` and `build_grouped_tasks()` in `iris-airflow/iris_ingestion_dags/ingestion_dags.py`  
**Config source:** `iris-airflow/iris_ingestion_dags/config/tenants/banjos/source/d365.yml` merged with Airflow Variable `banjos_d365_to_snowflake` *(with `connection.streams` and `connection.groups` skipped during deep merge in `cfg/loader.py`)*  
**Branch:** `D365-dev` (rebased onto `origin/production` `dd135b5`, `0.0.27-prd`) — aligned with `schedules_dbt`, `grant_select_to_roles`, and automatic `declarative_manifest()` provisioning; includes dev local secrets switch (`iris_dev_secrets`)

## Task Order

```
provision_connection
  ├── d365_master.sync
  │     ├── d365_master.companies  ──┐
  │     └── d365_master.dimensions ──┼── grant_select_to_roles ──┐
  └── d365_gl.sync                   │                           ├── publish_ingestion_asset
        └── d365_gl.general_ledger_entries ──────────────────────┘
```

*(Note: D365 uses opt-in **grouped mode** because streams define `group` via `connection.groups`. Compared to sibling ingestion DAGs: there is no outer `<source>_ingestion` TaskGroup wrapper (each group is its own top-level `TaskGroup` named `d365_<group>`), and no `discover_cursors` task (`SEED_CURSOR = False` because cursors are per-company in Airbyte state). `grant_select_to_roles` runs after the table sensors (`trigger_rule="all_done"`) because `destination.grant_select_to_roles: [DBT_ROLE]` is set. `publish_ingestion_asset` is always emitted, while `schedules_dbt: false` in `d365.yml` keeps dbt DAGs from waiting on it.)*

---

## Pre-Task: Config Expansion & Secret Resolution

- **Files:** `iris-airflow/iris_ingestion_dags/cfg/loader.py`, `iris-airflow/iris_ingestion_dags/connectors/d365.py`, `iris-airflow/iris_ingestion_dags/connectors/registry.py`, `iris-airflow/iris_ingestion_dags/utils/secrets.py`
- **Config expansion (at DAG parse time, no secrets read):**
  1. `apply_connection_details_override()` merges Airflow Variable `banjos_d365_to_snowflake` onto `d365.yml`, skipping `("connection", "streams")` and `("connection", "groups")`, and verifies credential placeholders exist for `d365` (`client_id`, `client_secret`).
  2. `d365.expand_streams(conn, name)` converts `connection.groups` into a flat stream list and deletes `connection["groups"]`:
     - Groups default to `refresh_frequency: daily`.
     - Endpoints with `cursor` (e.g. `generalLedgerEntries` with `lastModifiedDateTime`) become `sync_mode: incremental` + `destination_sync_mode: append_dedup`.
     - Endpoints without `cursor` (e.g. `companies`, `dimensions`) become `sync_mode: full_refresh` + `destination_sync_mode: overwrite`.
     - Default `primary_key` is `["id"]`; default `table` is the endpoint converted from camelCase to `snake_case` (`generalLedgerEntries` → `general_ledger_entries`).
     - Rejects setting both `groups` and `streams`, unknown keys, or empty groups/endpoints.
  3. `d365.configure_streams(config, streams, name)` runs **before** the cadence split so every cadence/group shares one Airbyte source. It builds `source.config.endpoints` from all non-built-in streams (skips `companies`, which is built into the manifest and rejected if marked incremental), validates endpoint names match `[A-Za-z][A-Za-z0-9]*`, and checks for duplicate `source_table` or `(api_path, endpoint)` entries.
  4. `grouped_connections()` splits streams by `refresh_frequency` (currently all `daily` → single DAG `banjos_d365_to_snowflake_daily_ingestion`).
  5. `dbt_dags.py` skips connections with `schedules_dbt: false`, keeping D365 out of dbt schedules until dbt models read `RAW_D365`.
- **Secret resolution (at task runtime only, via `utils/secrets.py`):**
  1. `environment()` reads Airflow Variable `iris_environment` as **plain text** (never YAML-parsed, because dbt DAGs share it). Values map to `dev` (`dev`, `development`, `local`), `stage` (`stage`, `stag`, `stg`, `staging`), or `prod` (`prod`, `prd`, `production`).
  2. `secret_source()` decides where **all** ingestion secrets (Airbyte login + `${KEY}` placeholders such as `D365_TENANT_ID`, `D365_CLIENT_ID`, `D365_CLIENT_SECRET`, `BANJOS_SNOWFLAKE_PRIVATE_KEY`) come from:
     - `iris_environment` = `dev` → reads Airflow Variable `iris_dev_secrets` (template: `config/airflow_variables/iris_dev_secrets.yml`):
       - `source: file` *(default)* → reads one JSON object from `file` (default `/opt/airflow/secrets/dev.json`), reused for every `secret_name`. Fails with `RuntimeError`/`ValueError` if missing, invalid JSON, or not a JSON object.
       - `source: aws` → reads AWS Secrets Manager.
     - `stage`, `prod`, unset, or any unknown value → always reads AWS Secrets Manager (`boto3.client("secretsmanager", region_name=region).get_secret_value(SecretId=name)` via worker IAM role; logs a warning for unknown values).
  3. `fill()` substitutes `${KEY}` placeholders from the resolved secret dict first, then `os.environ`, preserving the original JSON type when the entire value is a single placeholder.

---

## Task 1: `provision_connection`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `provision(...)` → `iris-airflow/iris_ingestion_dags/tasks/airbyte.py` (`provision_connection()`, `ensure_declarative_source_definition()`, `provision_grouped_connections()`) → `iris-airflow/iris_ingestion_dags/connectors/d365.py` (`validate()`, `manifest()`, `declarative_manifest()`)
- **Function:** `provision_connection(tenant_name, region, connection)` → `ensure_declarative_source_definition(...)` → `provision_grouped_connections(...)`
- **Step-by-step calls / What it does:**
  1. Validates connection and stream config (`validate_connection()`): enforces unique task suffixes across all groups and rejects any stream named `sync` (reserved for `GROUP_SYNC_TASK_ID`).
  2. Resolves secrets for Airbyte, D365, and Snowflake at runtime (using `iris_dev_secrets` in `dev` or AWS Secrets Manager otherwise).
  3. Validates `d365` source config via `d365.validate()`: ensures `tenant_id`, `client_id`, `client_secret`, `environment`, `start_date` are present and `start_date` matches `%Y-%m-%dT%H:%M:%SZ` (e.g. `"2025-12-01T00:00:00Z"`).
  4. Because `d365.CUSTOM_DEFINITION = True` and `d365.declarative_manifest(source)` returns a deepcopy of `airbyte/d365_bc_dynamic_manifest.yaml` (cached once per process via `@lru_cache`, checked for `type == "DeclarativeSource"`), `ensure_declarative_source_definition()` creates or updates the connector definition automatically via `workspaces/{workspace}/definitions/declarative_sources` using `definition_name: d365_source_dev` (no manual Airbyte Builder import or `source_definition_id` UUID needed).
     - The manifest authenticates via OAuth client credentials (`https://login.microsoftonline.com/{{ config['tenant_id'] }}/oauth2/v2.0/token`, scope `https://api.businesscentral.dynamics.com/.default`), sets `concurrency_level: 2` (BC limits ~5 concurrent requests per app), loads schemas dynamically from BC `$metadata` XML, extracts rows from `value` (`DpathExtractor`, `field_path: [value]`), maps `Edm.*` and `Microsoft.NAV.*` enum types to Airbyte types, and partitions company-scoped endpoints over parent stream `companies`.
  5. Creates or updates the Airbyte source (`d365_source_dev`) and Snowflake destination (`snowflake_destination_d365_stg`, DB `IRIS_BANJOS_DEV_DB`, schema `RAW_D365`, Key Pair Auth, `cdc_deletion_mode: Soft delete`).
  6. Because `stream_groups(connection)` is non-empty, delegates to `provision_grouped_connections()`:
     - Builds one Airbyte connection unit per group (`<base_name>_master`, `<base_name>_gl`) containing **only** that group's streams (so moving a table between groups stops syncing it in the old group).
     - Calls `validate_catalog()` **only** when a group connection is missing or lacks any of its configured streams.
     - Creates missing connections or `PATCH`es existing ones (excluding `sourceId`/`destinationId`) if their configuration differs; `schedule.schedule_type` is `manual`.
- **Returns (saved to XCom):** Dict mapping each group key to its Airbyte `connectionId`, e.g. `{"master": "<connection_id>", "gl": "<connection_id>"}`.

---

## Task 2: `d365_<group>.sync` (`d365_master.sync`, `d365_gl.sync`)

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `airbyte.trigger_task(..., task_id="sync", asynchronous=True)` (`iris-airflow/iris_ingestion_dags/tasks/airbyte.py`)
- **Function:** `trigger_task(connection, connection_id, task_id="trigger_sync", asynchronous=None)` → `SecretsAirbyteTriggerSyncOperator`
- **Step-by-step calls / What it does:**
  1. Pulls the group's `connection_id` from `provision_connection` XCom via Jinja (`connection_id(group)`).
  2. Resolves Airbyte credentials at runtime (dev file or AWS Secrets Manager).
  3. Starts one Airbyte sync job for that group's connection with **`asynchronous=True`** (overrides `asynchronous: false` from the Variable) so the task returns immediately after launching the job instead of blocking a worker slot.
     - `d365_master.sync` runs `companies` (built-in, `full_refresh` / `overwrite`) and `dimensions` (`full_refresh` / `overwrite`).
     - `d365_gl.sync` runs `general_ledger_entries` (`incremental` / `append_dedup`, cursor `lastModifiedDateTime`, partitioned by `company_id` with OData `$filter: lastModifiedDateTime gt <start_time>` on the first page of each partition, paginated via `@odata.nextLink`, `odata.maxpagesize=1000`).
  4. **No cursor seeding:** `d365.SEED_CURSOR = False` prevents `discover_cursors` from running, because a destination-wide `MAX(cursor)` would mix companies and could skip rows. A recreated connection re-reads from `start_date`, and `append_dedup` deduplicates on `primary_key`.
- **Returns (saved to XCom):** Airbyte `job_id` for the group's running job.

---

## Task 3: `d365_<group>.<table>` (Table Sensors)

- Tasks:
  - `d365_master.companies`
  - `d365_master.dimensions`
  - `d365_gl.general_ledger_entries`
- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `airbyte.stream_sensor_task(...)` (`iris-airflow/iris_ingestion_dags/tasks/airbyte.py`) → `iris-airflow/iris_ingestion_dags/tasks/airbyte_sensors.py` (`AirbyteStreamSensor`)
- **Function:** `AirbyteStreamSensor.poke(context)` → `stream_done(hook, connection, connection_id, job_id, stream)`
- **Step-by-step calls / What it does:**
  1. Runs in **`mode="reschedule"`** (`poke_interval = sensor_poke_seconds`, default `60s`; `timeout = airbyte.timeout`, `10800s` in Variable / default `3600s`) so worker slots are freed between pokes.
  2. Resolves Airbyte credentials at runtime and pulls `connection_id` and `job_id` from XCom (`template_fields = ("connection_id", "job_id")`).
  3. Fetches the **job status first** via public API `GET jobs/{job_id}` (so if the job is already terminal, the stream statuses read next are final — avoiding a race condition).
  4. Fetches all stream statuses for the job from Airbyte's **internal API** `POST <internal_api_host>/stream_statuses/list` (defaults to `<host>/api/v1/stream_statuses/list`), paginated in batches of `STREAM_STATUS_PAGE_SIZE = 500`.
  5. Filters statuses matching `streamName == table` and `streamNamespace == source_schema`, sorts by `transitionedAt`, and inspects the latest `runState` (defaults to `"PENDING"` if none).
  6. Outcome branches:
     - `runState == "COMPLETE"` → returns `True` (task turns green immediately when its table finishes, even if other tables in the same job are still running).
     - Job status in `("succeeded", "failed", "cancelled")` and stream is not `COMPLETE` → raises `SyncFailed`, which `AirbyteStreamSensor.poke()` converts to **`AirflowFailException`** (fails immediately without retrying, since the Airbyte job is already over).
     - Otherwise → logs current state and returns `False` to reschedule.

---

## Task 4: `grant_select_to_roles`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py` → `airbyte.grant_select_task(...)` → `snowflake.grant_select(...)` (`iris-airflow/iris_ingestion_dags/connectors/snowflake.py`)
- **What it does:**
  1. Runs with `trigger_rule="all_done"` after all table sensors finish (triggered because `destination.grant_select_to_roles: [DBT_ROLE]` is configured in `banjos_d365_to_snowflake`).
  2. Connects to Snowflake as `AIRBYTE_USER` / `AIRBYTE_ROLE`.
  3. Grants `USAGE` on schema `RAW_D365` and `SELECT` on each synced table to `DBT_ROLE` (since `full_refresh`/`overwrite` syncs replace the table and drop prior grants).

---

## Task 5: `publish_ingestion_asset`

- **File:** `iris-airflow/iris_ingestion_dags/ingestion_dags.py`
- **What it does:** Empty marker task that emits the Airflow asset event (`iris://banjos/ingestion/d365_to_snowflake_daily`).
  - `schedules_dbt: false` is set in `d365.yml`, so the asset is still published, but no dbt DAG waits on it yet.
