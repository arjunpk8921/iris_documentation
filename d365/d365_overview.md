# D365 Business Central Ingestion — High-Level Overview

**Short answer:** **Schema discovery (`$metadata`) happens FIRST**, and fetching the **real `companies` data list happens SECOND**.

*(One small note: when Airbyte checks that your credentials work, the manifest's `check` rule briefly pings `companies` as a connection test. Then actual data syncing starts with `companies`.)*

```mermaid
flowchart TD
    subgraph CFG["Before DAG Runs"]
        YML["d365.yml (groups & endpoints)"]
        VAR["Airflow Variable: banjos_d365_to_snowflake"]
        DAG["Daily DAG: banjos_d365_to_snowflake_daily_ingestion"]
        YML --> DAG
        VAR --> DAG
    end

    T1["Task 1: provision_connection (secrets, manifest, source, dest, $metadata if needed, connections)"]
    DAG --> T1

    subgraph MASTER["TaskGroup: d365_master (overwrite)"]
        MSYNC["Task 2a: d365_master.sync (async Airbyte job)"]
        MC["Task 3a: d365_master.companies (sensor)"]
        MD["Task 3b: d365_master.dimensions (sensor)"]
        MSYNC --> MC
        MSYNC --> MD
    end

    subgraph GL["TaskGroup: d365_gl (append_dedup by id)"]
        GSYNC["Task 2b: d365_gl.sync (async Airbyte job)"]
        GGL["Task 3c: d365_gl.general_ledger_entries (sensor)"]
        GSYNC --> GGL
    end

    T1 --> MSYNC
    T1 --> GSYNC

    GRANT["Task 4: grant_select_to_roles (DBT_ROLE)"]
    PUB["Task 5: publish_ingestion_asset (schedules_dbt: false)"]

    MC --> GRANT
    MD --> GRANT
    GGL --> GRANT
    MC --> PUB
    MD --> PUB
    GGL --> PUB
    GRANT --> PUB

    subgraph SF["Snowflake: IRIS_BANJOS_DEV_DB.RAW_D365"]
        T_COMP["COMPANIES (overwrite)"]
        T_DIM["DIMENSIONS (overwrite)"]
        T_GL["GENERAL_LEDGER_ENTRIES (append_dedup)"]
    end

    MSYNC -. "Airbyte writes" .-> T_COMP
    MSYNC -. "Airbyte writes" .-> T_DIM
    GSYNC -. "Airbyte writes" .-> T_GL
```

Here is the **exact order** when `banjos_d365_to_snowflake_daily_ingestion` runs, step by step:

---

### Step 1: `provision_connection` (Airflow Task 1 — setup, no data loaded yet)

1. **Reads secrets** (from `/opt/airflow/secrets/dev.json` in `dev`, or AWS Secrets Manager in `stage`/`prod` — secret `iris-stg-airflow-mMKiJM`, region `ap-southeast-2`).
2. **Validates config:** checks `tenant_id`, `client_id`, `client_secret`, `environment`, `start_date` (`YYYY-MM-DDTHH:MM:SSZ`), and makes sure no stream is named `sync`.
3. **Uploads/updates the blueprint in Airbyte:** reads `airbyte/d365_bc_dynamic_manifest.yaml` and calls Airbyte's `declarative_sources` API (`definition_name: d365_source_dev`). Creates it if missing, or updates it if the YAML changed.
4. **Creates/updates the Airbyte Source (`d365_source_dev`)** with your credentials, `environment: Production`, `start_date`, and `endpoints: [dimensions, generalLedgerEntries]`.
   - Airbyte runs a quick health check (`CheckStream` → `companies`) using an OAuth token from `login.microsoftonline.com` to confirm the login works.
5. **Creates/updates the Snowflake Destination** pointing to `IRIS_BANJOS_DEV_DB.RAW_D365`.
6. **Runs schema discovery (`$metadata`) — ONLY if a group connection is missing or a new table was added:**
   - Airbyte logs in with OAuth and calls **`GET .../api/v2.0/$metadata`** (once for the whole environment, NOT per company).
   - It reads the XML column names and data types for `companies`, `dimensions`, and `generalLedgerEntries`, maps types (`Edm.*` and `Microsoft.NAV.*` enums), and adds `@odata.etag`.
   - *On normal daily runs where nothing changed in `d365.yml`, Airbyte skips `$metadata` completely.*
7. **Creates/updates 2 Airbyte Connections** (one per group, `schedule: manual`):
   - `banjos_d365_to_snowflake_daily_master` → streams: `companies`, `dimensions`
   - `banjos_d365_to_snowflake_daily_gl` → stream: `generalLedgerEntries`
8. Saves both `connection_id`s to Airflow XCom.

---

### Step 2: `d365_master.sync` AND `d365_gl.sync` (Airflow Task 2 — start both jobs in parallel)

Both tasks fire **immediately in parallel** with `asynchronous=True` (they just press "Start" in Airbyte and return the `job_id` right away):

- **`d365_master.sync`** starts the `master` Airbyte job:
  1. Gets OAuth token from `login.microsoftonline.com`.
  2. Fetches **`GET .../api/v2.0/companies`** (follows `@odata.nextLink` if >1000 rows).
  3. Unpacks the `value` array → **writes one row per company** into `RAW_D365.COMPANIES` (`full_refresh` / `overwrite`).
  4. Loops through every `company_id` from step 2 and fetches **`GET .../api/v2.0/companies(<company_id>)/dimensions`** (max 2 requests at a time).
  5. Unpacks the `value` array → **writes one row per dimension** into `RAW_D365.DIMENSIONS` (`full_refresh` / `overwrite`).

- **`d365_gl.sync`** starts the `gl` Airbyte job:
  1. Gets OAuth token from `login.microsoftonline.com`.
  2. Fetches **`GET .../api/v2.0/companies`** internally (only to get the list of `company_id`s — it does NOT write `COMPANIES` in this job because `companies` isn't in the `gl` group).
  3. Loops through every `company_id` and fetches:
     ```
     GET .../api/v2.0/companies(<company_id>)/generalLedgerEntries?$filter=lastModifiedDateTime gt <last_cursor_or_start_date>
     ```
     *(First run uses `start_date`: `2025-12-01T00:00:00Z`. Later runs use the last saved timestamp **for that company**. Page 2+ follows `@odata.nextLink`.)*
  4. Unpacks the `value` array → **appends and deduplicates by `id`** into `RAW_D365.GENERAL_LEDGER_ENTRIES` (`incremental` / `append_dedup`).

---

### Step 3: Table Sensors (Airflow Task 3 — watch each table finish)

Three sensors run in `reschedule` mode (checking every 60 seconds, freeing Airflow worker slots between checks):
- `d365_master.companies`
- `d365_master.dimensions`
- `d365_gl.general_ledger_entries`

Each sensor:
1. Checks the Airbyte **job status** (`GET jobs/{job_id}`).
2. Checks the **stream status** (`POST /api/v1/stream_statuses/list`).
3. Turns **green** the moment its own table hits `COMPLETE` (even if another table in the same job is still running).
4. Fails immediately (`AirflowFailException`) if the Airbyte job finishes/fails/cancels without its table completing.

---

### Step 4: `grant_select_to_roles` (Airflow Task 4 — restore Snowflake permissions)

Runs after all 3 sensors finish (`trigger_rule="all_done"`):
- Connects to Snowflake as `AIRBYTE_USER` / `AIRBYTE_ROLE`.
- Grants `USAGE` on schema `RAW_D365` and `SELECT` on `COMPANIES`, `DIMENSIONS`, and `GENERAL_LEDGER_ENTRIES` to `DBT_ROLE` (needed because `overwrite` syncs swap in a new table and wipe prior grants).

---

### Step 5: `publish_ingestion_asset` (Airflow Task 5 — final marker)

- Empty task that emits the Airflow asset event `iris://banjos/ingestion/d365_to_snowflake_daily`.
- Because `schedules_dbt: false` is set in `d365.yml`, **no dbt DAG waits on it yet**.

---

### Quick 2-Minute Summary (`d365.yml` → Snowflake, ordered by Airflow task)

- **Before the DAG runs (`d365.yml` + Airflow Variable):** Airflow reads the groups/endpoints from `d365.yml`, merges connection details from `banjos_d365_to_snowflake`, and builds one daily DAG (`banjos_d365_to_snowflake_daily_ingestion`, `03:30` `Australia/Sydney`).
- **Task 1 — `provision_connection`:** Reads secrets, uploads `d365_bc_dynamic_manifest.yaml` automatically to Airbyte (`d365_source_dev`), creates/updates the source & Snowflake destination (`RAW_D365`), runs `$metadata` schema discovery once if a connection is new or changed, and creates one Airbyte connection per group (`master` and `gl`).
- **Task 2 — `d365_master.sync` & `d365_gl.sync` (parallel):**
  - **`d365_master.sync`:** Starts the `master` Airbyte job — fetches `companies`, writes `RAW_D365.COMPANIES`, then fetches `dimensions` for each company and writes `RAW_D365.DIMENSIONS` (full `overwrite`).
  - **`d365_gl.sync`:** Starts the `gl` Airbyte job — fetches `companies` internally for IDs only, then fetches new/changed `generalLedgerEntries` per company since the last saved timestamp and appends/deduplicates into `RAW_D365.GENERAL_LEDGER_ENTRIES` (`append_dedup` by `id`).
- **Task 3 — Table sensors (`d365_master.companies`, `d365_master.dimensions`, `d365_gl.general_ledger_entries`):** Poll Airbyte every 60s and turn green as soon as each table finishes writing to Snowflake (failing immediately if the job ends without it).
- **Task 4 — `grant_select_to_roles`:** Grants `USAGE` on `RAW_D365` and `SELECT` on the synced tables back to `DBT_ROLE` (because `overwrite` syncs replace tables and drop old grants).
- **Task 5 — `publish_ingestion_asset`:** Marks the daily run complete without triggering dbt yet (`schedules_dbt: false`).
- **Where `D365-dev` stands right now:** Rebased onto latest `origin/production` (`dd135b5`), aligned with `schedules_dbt`, `grant_select_to_roles`, and automatic `declarative_manifest()` provisioning (`d365_source_dev`), with all 217 unit tests passing — ready for dev testing once D365 credentials are configured.
