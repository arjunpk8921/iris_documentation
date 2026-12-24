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

### Script for Data Lead (Tight, Simple English, Full Detail)

> "Here is the D365 Business Central pipeline end to end.
>
> **Config (`d365.yml`):** We request 3 actual Business Central tables in 2 groups, starting from `2025-12-01T00:00:00Z`. We split them by size and sync mode: **`master`** holds small, full-refresh (`overwrite`) reference data — **`companies`** (legal entities) and **`dimensions`** (business reporting tags like store/department, not technical schema metadata) — while **`gl`** isolates the high-volume incremental (`append_dedup`) **`generalLedgerEntries`** table so a slow or failing ledger load never blocks master data. Airflow merges `d365.yml` with the `banjos_d365_to_snowflake` Variable and builds one daily DAG (`banjos_d365_to_snowflake_daily_ingestion`, `03:30` `Australia/Sydney`). `schedules_dbt: false` keeps dbt from waiting on it yet.
>
> **Task 1 — `provision_connection`:** Reads secrets (`/opt/airflow/secrets/dev.json` in `dev`, AWS Secrets Manager `iris-stg-airflow-mMKiJM` in `stage`/`prod`), validates config, and auto-uploads `airbyte/d365_bc_dynamic_manifest.yaml` via Airbyte's `declarative_sources` API (`d365_source_dev`, no manual Builder UI step). It creates/updates the source and Snowflake destination (`IRIS_BANJOS_DEV_DB.RAW_D365`), runs an OAuth health check on `companies`, calls **`$metadata`** (the XML column/type blueprint) **once** for the environment only if a connection is new or a table was added, and creates/updates two manual Airbyte connections (`master` and `gl`).
>
> **Task 2 — `d365_master.sync` & `d365_gl.sync` (parallel, `async=True`):**
> - **`master`** fetches `companies` → overwrites `RAW_D365.COMPANIES` → then loops per `company_id` (max 2 concurrent) for `dimensions` → overwrites `RAW_D365.DIMENSIONS`.
> - **`gl`** fetches `companies` for IDs only (doesn't write it) → fetches `generalLedgerEntries` per company with `$filter=lastModifiedDateTime gt <cursor_or_start_date>` and `@odata.nextLink` pagination → appends & dedupes by `id` into `RAW_D365.GENERAL_LEDGER_ENTRIES`. (`SEED_CURSOR = False` keeps cursors per-company inside Airbyte state.)
>
> **Task 3 — Table sensors** (`d365_master.companies`, `d365_master.dimensions`, `d365_gl.general_ledger_entries`): reschedule every 60s, check job status then stream status, turn green as soon as their table completes, or fail immediately if the job ends without it.
>
> **Task 4 — `grant_select_to_roles` (`all_done`):** re-grants `USAGE` on `RAW_D365` and `SELECT` on all tables to `DBT_ROLE` (since `overwrite` drops grants).
>
> **Task 5 — `publish_ingestion_asset`:** emits the Airflow asset event without triggering dbt yet.
>
> **Adding future endpoints (YAML only):** Put small full-refresh tables (`vendors`, `customers`, `accounts`) under `master` to join that TaskGroup; put large incremental tables (`salesInvoices`, `purchaseInvoices`) under a new domain group (e.g. `sales`) to get their own TaskGroup, Airbyte connection, and parallel job — or add `refresh_frequency` to give a group its own DAG schedule. Next run handles `$metadata`, tasks, and Snowflake tables automatically.
>
> **Status on `D365-dev`:** Rebased cleanly onto `origin/production` (`dd135b5`), aligned with `schedules_dbt`, `grant_select_to_roles`, automatic `declarative_manifest()`, and `_dev` naming — all 217 unit tests pass. Before dev testing: confirm D365 Entra ID keys (`D365_TENANT_ID`, `D365_CLIENT_ID`, `D365_CLIENT_SECRET`) are in secrets, and verify Airbyte's `declarative_sources` API accepts `dynamic_streams` and replaces the old Dec 1 single-row envelope tables with flattened rows."

---

### How to Add a New Endpoint (Quick Reference)

Edit `connection.groups` in `iris_ingestion_dags/config/tenants/banjos/source/d365.yml` — **no Python or Airbyte UI changes needed**:

```yaml
connection:
  schedules_dbt: false
  groups:
    master:
      endpoints:
        companies: {}
        dimensions: {}
        vendors: {}                                    # new full-refresh table in d365_master
        trialBalances: {primary_key: [accountId]}      # custom primary key
    gl:
      endpoints:
        generalLedgerEntries: {cursor: lastModifiedDateTime}
    sales:                                             # new TaskGroup: d365_sales
      refresh_frequency: daily                         # optional (default: daily)
      endpoints:
        salesInvoices: {cursor: lastModifiedDateTime}  # new incremental table
```

- **Endpoint options:** `cursor` (makes it `incremental` / `append_dedup`; omit for `full_refresh` / `overwrite`), `primary_key` (default `[id]`), `table` (overrides Snowflake/task name; default is `snake_case`), `entity` (only if `$metadata` name cannot be derived), `api_path` (default `v2.0`; custom APIs use `<publisher>/<group>/<version>`).
- **What happens automatically on the next run:** `configure_streams()` adds the endpoint to the Airbyte source, `provision_connection` re-runs `$metadata` to discover its columns, updates/creates the group Airbyte connection, creates the `d365_<group>.<table>` sensor task, and writes the new table in `RAW_D365` (with `SELECT` granted to `DBT_ROLE`).
- **One caveat:** If a custom API introduces a new `Microsoft.NAV.*` enum type, schema discovery will fail until you add a `TypesMap` entry (`target_type: string`) in `airbyte/d365_bc_dynamic_manifest.yaml`.

---

### Open Question for Lead

- When a custom Business Central API introduces a new `Microsoft.NAV.*` `<EnumType>` (dropdown text label), how would you prefer we handle it: keep adding it manually as `target_type: string` in `airbyte/d365_bc_dynamic_manifest.yaml`, or auto-read `<EnumType>` entries from `$metadata` and map missing ones to `string` during `provision_connection`? *(Unknown non-enum / `Edm.*` types would still fail loudly so nothing gets saved with the wrong column type.)*

### Note for Lead (Aligned with Other REST API Configs)

- In `banjos_d365_to_snowflake.yml`, updated two mismatches to match all 6 `banjos_rest_api_*_to_snowflake.yml` files:
  - `destination.name`: `snowflake_destination_d365_stg` → `snowflake_destination_d365_dev`
  - `destination.config.host`: `RGMJTZU-QE23832.snowflakecomputing.com` → `JEZRWJE-QE23832.snowflakecomputing.com`
