# D365 Business Central Development Plan

A simple, step-by-step plan for building the D365 Business Central (Wiise) → Snowflake pipeline based on the lead's decision: **move forward with the endpoints that are available today and see what we can build from them.**

For the task-by-task code trace, see [d365_daily_dag_flow.md](./d365_daily_dag_flow.md).  
For the high-level flow and diagram, see [d365_overview.md](./d365_overview.md).

---

## What We Are Building

Two accounting reports for **Saxby Group** (1 company in Business Central):

1. **Profit & Loss (P&L):** money in (sales, rent, interest) minus money out (COGS, wages, overheads) = profit.
   - Needs MTD (month-to-date) and YTD (year-to-date) actuals, prior year, budget, variance, and % of sales (excluding misc and interest).
2. **Balance Sheet:** assets, liabilities, and equity at two period ends (current year and prior year).

---

## What We Have Right Now vs. What Waits

| Status | Endpoint | Rows | Notes |
|---|---|---|---|
| Already in DAG (`master`) | `companies` | 1 | Saxby Group (full refresh / `overwrite`) |
| Already in DAG (`master`) | `dimensions` | 4 | `DEPARTMENT`, `ENTITY`, `PROJECT`, `YEAR` (full refresh / `overwrite`) |
| Already in DAG (`gl`) | `generalLedgerEntries` | 280,581 *(238,319 loaded from `2025-12-01`)* | Incremental on `lastModifiedDateTime` (`append_dedup` by `id`); `start_date` updated to `2023-01-01T00:00:00Z` (commit `88be250`) |
| Ready to add in Phase 2 | `accounts` | 903 | Chart of Accounts (5-digit code, name, category, type; full refresh) |
| Ready to add in Phase 2 | `accountingPeriods` | 96 | Fiscal year and month boundaries for MTD/YTD (full refresh) |
| Needs manifest update (Phase 2) | `generalLedgerEntries` with `$expand=dimensionSetLines` | same as GL | Adds `DEPARTMENT`, `ENTITY`, and `PROJECT` tags to each GL entry |
| Blocked (`403` permission) | `dimensionValues` | — | Human-readable names of entity/department/project values; waiting on BC permission |
| Not in API `v2.0` | `Budget` | — | Needed for MTD/YTD budget columns; needs a separate source later |
| Excluded for now | `trialBalances`, `balanceSheets`, `incomeStatements` | 903 / 83 / 64 | Not included — lead confirmed that data was shared separately |

---

## Phase 1 — Run & Verify the Current `D365-dev` DAG in Dev *(Current Phase)*

**Goal:** Prove the existing 3-table DAG (`companies`, `dimensions`, `generalLedgerEntries`) works end-to-end with automatic Airbyte provisioning and writes clean flattened rows to Snowflake.

1. **Confirm AWS Secrets Manager keys** *(dev now uses AWS Secrets Manager — no local `dev.json` needed)*:
   - Secret: `arn:aws:secretsmanager:ap-southeast-2:039293892564:secret:iris-stg-airflow-mMKiJM`
   - Verify exact key names match: `D365_TENANT_ID`, `D365_CLIENT_ID`, `D365_CLIENT_SECRET`, `BANJOS_SNOWFLAKE_PRIVATE_KEY`, and Airbyte OAuth credentials.
2. **Set Airflow Variables in dev Airflow UI (`Admin → Variables`):**
   - `banjos_d365_to_snowflake` = contents of `iris_ingestion_dags/config/airflow_variables/banjos_d365_to_snowflake.yml` (already aligned to `d365_source_dev`, `snowflake_destination_d365_dev`, and `JEZRWJE-QE23832.snowflakecomputing.com`)
   - `iris_dev_secrets` = contents of `iris_ingestion_dags/config/airflow_variables/iris_dev_secrets.yml` (`source: aws`) — *only needed if `iris_environment` is set to `dev`; otherwise AWS is already the default.*
3. **`start_date` updated (done):** Changed in `d365.yml` from `2025-12-01T00:00:00Z` to **`2023-01-01T00:00:00Z`** (commit `88be250`) to pull earlier GL history.
4. **Clean up old dev prototype tables** in `IRIS_BANJOS_DEV_DB.RAW_D365`:
   - Drop/truncate the old Dec 1 single-row envelope tables (`{@ODATA.CONTEXT, VALUE}`) so the new sync writes clean flattened rows.
5. **Trigger `banjos_d365_to_snowflake_daily_ingestion` manually** and verify:
   - `provision_connection` uploads `airbyte/d365_bc_dynamic_manifest.yaml` automatically via Airbyte's `declarative_sources` API (`d365_source_dev`, no manual Builder UI import).
   - Airbyte runs `$metadata` schema discovery cleanly with no unmapped type errors.
   - `d365_master.sync` and `d365_gl.sync` start in parallel and return `job_id`s.
   - All 3 table sensors (`d365_master.companies`, `d365_master.dimensions`, `d365_gl.general_ledger_entries`) turn green.
   - `grant_select_to_roles` grants `USAGE` on `RAW_D365` and `SELECT` on each table to `DBT_ROLE`.
   - `publish_ingestion_asset` succeeds (dbt does not wait on it yet because `schedules_dbt: false`).
   - Snowflake `RAW_D365` contains proper flattened rows (one row per record, not one row per API response).

### Snowflake Verification Checklist & SQL (End of Phase 1)

Run these in Snowflake against `IRIS_BANJOS_DEV_DB.RAW_D365` after the DAG completes:

1. **Check tables exist:**
   ```sql
   SHOW TABLES IN SCHEMA IRIS_BANJOS_DEV_DB.RAW_D365;
   ```
   *(Expect `COMPANIES`, `DIMENSIONS`, and `GENERAL_LEDGER_ENTRIES` — note that old prototype tables like `ACCOUNTS`, `CUSTOMERS`, `VENDORS`, `SALES_INVOICES`, `PURCHASE_INVOICES` are untouched until Phase 2 or dropped manually.)*

2. **Check row counts match Business Central:**
   ```sql
   SELECT 'COMPANIES' AS table_name, COUNT(*) AS row_count FROM IRIS_BANJOS_DEV_DB.RAW_D365.COMPANIES
   UNION ALL
   SELECT 'DIMENSIONS', COUNT(*) FROM IRIS_BANJOS_DEV_DB.RAW_D365.DIMENSIONS
   UNION ALL
   SELECT 'GENERAL_LEDGER_ENTRIES', COUNT(*) FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES;
   ```
   *(Expected roughly: `COMPANIES` = `1`, `DIMENSIONS` = `4`, `GENERAL_LEDGER_ENTRIES` = up to `280,581`.)*

3. **Confirm rows are flattened (NOT the old `{@ODATA.CONTEXT, VALUE}` single-row envelope):**
   ```sql
   SELECT * FROM IRIS_BANJOS_DEV_DB.RAW_D365.COMPANIES LIMIT 5;
   SELECT * FROM IRIS_BANJOS_DEV_DB.RAW_D365.DIMENSIONS LIMIT 10;
   SELECT * FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES LIMIT 10;
   ```
   *(Check that columns are real Business Central fields like `ID`, `NAME`, `CODE`, `DISPLAY_NAME`, `LAST_MODIFIED_DATE_TIME`, plus `_AIRBYTE_*` metadata — NOT a single `VALUE` array column.)*

4. **Check GL date range and freshness (`start_date: 2023-01-01`):**
   ```sql
   SELECT
     MIN("lastModifiedDateTime") AS min_modified,
     MAX("lastModifiedDateTime") AS max_modified,
     MAX(_AIRBYTE_EXTRACTED_AT) AS last_extracted
   FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES;
   ```
   *(Adjust column casing if Snowflake created unquoted uppercase column names — check with `DESCRIBE TABLE`.)*

5. **Check no duplicate `ID`s after `append_dedup`:**
   ```sql
   SELECT COUNT(*) AS total_rows, COUNT(DISTINCT ID) AS distinct_ids
   FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES;
   ```
   *(Both numbers should match.)*

6. **Confirm `DBT_ROLE` has `SELECT` grants (from `grant_select_to_roles`):**
   ```sql
   SHOW GRANTS ON TABLE IRIS_BANJOS_DEV_DB.RAW_D365.COMPANIES;
   SHOW GRANTS ON TABLE IRIS_BANJOS_DEV_DB.RAW_D365.DIMENSIONS;
   SHOW GRANTS ON TABLE IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES;
   ```

---

## Phase 2 — Add the Remaining Ready Tables & Dimension Splits

**Goal:** Load all remaining D365 data that is already accessible today.

1. Add **`accounts`** (`903` rows, full refresh) under `master` in `iris_ingestion_dags/config/tenants/banjos/source/d365.yml`.
2. Add **`accountingPeriods`** (`96` rows, full refresh) under `master` in `d365.yml`.
3. Add **`$expand=dimensionSetLines`** support in `airbyte/d365_bc_dynamic_manifest.yaml` (and `connectors/d365.py` if needed) so every `generalLedgerEntries` record includes its `DEPARTMENT`, `ENTITY`, and `PROJECT` tags.
   - Verify Airbyte discovers and stores the nested `dimensionSetLines` array column cleanly in Snowflake.
4. Re-run `banjos_d365_to_snowflake_daily_ingestion` and verify:
   - `COMPANIES`: 1 row
   - `DIMENSIONS`: 4 rows
   - `ACCOUNTS`: 903 rows
   - `ACCOUNTING_PERIODS`: 96 rows
   - `GENERAL_LEDGER_ENTRIES`: ~280,581 rows with `dimensionSetLines` populated

### Snowflake Verification Checklist & SQL (End of Phase 2)

1. **Check all 5 tables exist & inspect row counts:**
   ```sql
   SHOW TABLES IN SCHEMA IRIS_BANJOS_DEV_DB.RAW_D365;

   SELECT 'COMPANIES' AS table_name, COUNT(*) AS row_count FROM IRIS_BANJOS_DEV_DB.RAW_D365.COMPANIES
   UNION ALL
   SELECT 'DIMENSIONS', COUNT(*) FROM IRIS_BANJOS_DEV_DB.RAW_D365.DIMENSIONS
   UNION ALL
   SELECT 'ACCOUNTS', COUNT(*) FROM IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTS
   UNION ALL
   SELECT 'ACCOUNTING_PERIODS', COUNT(*) FROM IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTING_PERIODS
   UNION ALL
   SELECT 'GENERAL_LEDGER_ENTRIES', COUNT(*) FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES;
   ```
   *(Expected: `COMPANIES` = `1`, `DIMENSIONS` = `4`, `ACCOUNTS` = `903`, `ACCOUNTING_PERIODS` = `96`, `GENERAL_LEDGER_ENTRIES` = `280,581`.)*

2. **Check flattened columns on the 2 new tables (not old `{@ODATA.CONTEXT, VALUE}`):**
   ```sql
   SELECT * FROM IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTS LIMIT 10;
   SELECT * FROM IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTING_PERIODS LIMIT 10;
   ```

3. **Check `DIMENSIONSETLINES` column on `GENERAL_LEDGER_ENTRIES`:**
   ```sql
   DESCRIBE TABLE IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES;

   SELECT
     COUNT(*) AS total_rows,
     COUNT_IF(DIMENSIONSETLINES IS NOT NULL) AS rows_with_dims
   FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES;

   SELECT ID, POSTINGDATE, DIMENSIONSETLINES
   FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES
   WHERE DIMENSIONSETLINES IS NOT NULL
   LIMIT 5;
   ```
   *(Note: if `rows_with_dims` is `0` or low because GL is incremental and already caught up to `2026-12-24`, trigger a one-time stream reset/refresh on `general_ledger_entries` in Airbyte to backfill `DIMENSIONSETLINES` for all `280,581` rows.)*

4. **Confirm `DBT_ROLE` has `SELECT` grants on the 2 new tables:**
   ```sql
   SHOW GRANTS ON TABLE IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTS;
   SHOW GRANTS ON TABLE IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTING_PERIODS;
   ```

---

## Phase 3 — Validate & Build Actuals in Snowflake / dbt

**Goal:** Confirm what reporting logic we can build using only the available data.

1. Run data quality checks on `RAW_D365`:
   - Row counts match API totals.
   - No duplicate `id`s after `append_dedup`.
   - Check GL date range covers prior year and historical running totals.
   - Spot-check `dimensionSetLines` parsing (entity, department, project codes).
2. Build initial staging/intermediate models using what we have:
   - **MTD actuals** and **YTD actuals** (using `accountingPeriods` for real fiscal boundaries).
   - **Prior-year actuals** and year-over-year variance. *(Note from Phase 1: `MIN(POSTINGDATE)` is `2025-07-01`, so FY2025 prior-year data is not in BC yet — confirm with Finance.)*
   - **Exclude future-dated entries:** Always filter `POSTINGDATE <= period_end` *(Note from Phase 1: rows exist up to `2027-05-01`, so unfiltered sums would include future months in current totals).*
   - **Balance sheet running totals** by account and category (using `accounts`).
   - **Dimension breakdowns** using codes (`DEPARTMENT`, `ENTITY`, `PROJECT`).
3. Cross-check totals against the separate reconciliation data already shared by the lead.

---

## Phase 4 — Add Blocked / Future Pieces When Ready

**Goal:** Complete the final P&L and Balance Sheet reports once external inputs arrive.

1. **`dimensionValues` (`403` permission):** Once BC admin grants permission, add `dimensionValues: {}` under `master` in `d365.yml` (1-line edit) to replace dimension codes with human-readable names.
2. **Account mapping (Banjo's Finance):** Once Finance provides the mapping from 5-digit D365 account codes → report rows, load it as a seed/table and roll up accounts into final P&L and Balance Sheet rows.
3. **Budget source:** Once a budget source is decided (custom BC API, OData web service, or Finance CSV/Excel), add it and join MTD/YTD budget columns.
4. **Enable dbt scheduling:** Change `schedules_dbt: false` → `schedules_dbt: true` in `d365.yml` once dbt models depend on `RAW_D365`.

---

## Decisions & Notes

- **Reconciliation tables (`trialBalances`, `balanceSheets`, `incomeStatements`):** Intentionally excluded from the DAG for now because the lead confirmed that data was shared separately.
- **Custom `Microsoft.NAV.*` enums:** Open question for lead — keep adding new `<EnumType>` entries manually in `airbyte/d365_bc_dynamic_manifest.yaml` or auto-map them to `string` from `$metadata` (unknown `Edm.*` types should still fail loudly).
- **Secrets in dev:** Dev now uses AWS Secrets Manager (`source: aws` in `iris_dev_secrets.yml`); the local `dev.json` lines remain commented out as an optional fallback.

---

## First Dev Run Notes & Inferences (2026-12-28)

1. **AWS Secrets Manager worked with zero local file needed:**
   - Because `iris_environment` is not set to `dev` in Airflow UI, Airflow read `iris-stg-airflow-mMKiJM` from AWS Secrets Manager automatically.
   - `iris_dev_secrets` was not even required in Airflow UI (and its repo template `iris_dev_secrets.yml` now defaults to `source: aws`).
2. **Automatic Airbyte provisioning succeeded on the first run:**
   - `provision_connection` turned green — confirming Airbyte's `declarative_sources` API accepted `airbyte/d365_bc_dynamic_manifest.yaml` (including `dynamic_streams`, CDK `7.27.0`), created `d365_source_dev`, created `snowflake_destination_d365_dev`, ran `$metadata` schema discovery, and created both manual group connections (`master` and `gl`) without any manual Builder UI step.
3. **Both Airbyte sync jobs launched in parallel:**
   - `d365_master.sync` and `d365_gl.sync` both turned green in a few seconds (`asynchronous=True`), meaning they started the jobs in Airbyte and handed back their `job_id`s right away.
4. **What the blue `Up For Reschedule` status means (normal, NOT an error):**
   - The Airbyte sync jobs keep running **in the background inside Airbyte**.
   - The 3 table tasks (`d365_master.companies`, `d365_master.dimensions`, `d365_gl.general_ledger_entries`) are **`AirbyteStreamSensor`** tasks running in **`mode="reschedule"`** (`poke_interval = 60s`).
   - Instead of holding an Airflow worker slot while waiting, each sensor wakes up for ~1 second to ask Airbyte if its table is `COMPLETE`. If it is still syncing, the sensor goes back to sleep (**`Up For Reschedule`**) to free the worker slot, and checks again 60 seconds later.
   - The moment a table hits `COMPLETE` in Airbyte, its sensor turns **green** — and once all 3 finish, `grant_select_to_roles` and `publish_ingestion_asset` run automatically.
   - If the Airbyte job finishes/fails/cancels without a table completing, that sensor fails immediately (`AirflowFailException`).
5. **Pre-deploy safety check learned:**
   - Before tagging `D365-dev` for staging, we checked the latest staging tag (`0.2.02-stg`, `736d3ee`) and found 11 newer `dbt`/`rpt` commits. Merging `0.2.02-stg` into `D365-dev` first (`4ac6c50`, 0 conflicts, 217/217 tests passing) prevented CI's `aws s3 sync --delete` from reverting those commits on staging.

### Phase 1 Verified Load Results & Date Findings (2026-12-28)

| Table | Rows Loaded | Expected | Status |
|---|---|---|---|
| `COMPANIES` | `1` | `1` | Exact match |
| `DIMENSIONS` | `4` | `4` | Exact match |
| `GENERAL_LEDGER_ENTRIES` | `280,581` | `280,581` | Exact match (100% loaded, ~33 MB) |

*(The 5 old Dec 1 prototype tables — `ACCOUNTS`, `CUSTOMERS`, `PURCHASE_INVOICES`, `SALES_INVOICES`, `VENDORS` — remain untouched at `2026-12-01` / 1 row each.)*

**Recorded GL Dates:**
- **Configured `start_date` (`d365.yml`):** `2023-01-01T00:00:00Z` *(filters on `lastModifiedDateTime`, NOT `postingDate` — keep as-is)*
- **`LASTMODIFIEDDATETIME` range:** `2025-09-30 22:29:47 UTC` → `2026-12-24 01:05:40 UTC`
- **`POSTINGDATE` range:** `2025-07-01` → `2027-05-01`
- **Last extracted:** `2026-12-28 05:59:27 UTC`

**Key Data Inferences for Lead / Phase 3:**
1. **Only FY2026 onward is in Business Central:** `MIN(POSTINGDATE)` is **`2025-07-01`** (start of the Australian FY2026 financial year). There is **no prior-year (`FY2025`) GL data** in BC right now — confirm with Finance whether prior-year comparison numbers live in an older system or are not migrated yet.
2. **Future-dated entries exist up to `2027-05-01`:** Today is `2026-12-28`, yet some GL rows already have a `POSTINGDATE` in **2027** (up to `2027-05-01`, e.g. scheduled/prepaid/recurring accounting entries). When calculating today's MTD / YTD / Balance Sheet totals in Phase 3, our SQL must filter `POSTINGDATE <= period_end` so those future entries are **not** counted in the current month or year.

---

## How to Add Future Endpoints & Choose Their TaskGroup

All tables/endpoints live in **`iris_ingestion_dags/config/tenants/banjos/source/d365.yml`** (never in the Airflow Variable). No Python or Airbyte UI changes are needed for standard endpoints.

```yaml
connection:
  schedules_dbt: false
  groups:
    master:
      endpoints:
        companies: {}
        dimensions: {}
        accounts: {}
        accountingPeriods: {}
        dimensionValues: {}                            # add once BC 403 permission is fixed
    gl:
      endpoints:
        generalLedgerEntries: {cursor: lastModifiedDateTime, expand: dimensionSetLines}
    sales:                                             # new TaskGroup: d365_sales
      refresh_frequency: daily                         # optional (default: daily)
      endpoints:
        salesInvoices: {cursor: lastModifiedDateTime}  # incremental table
```

### Supported endpoint options
- **`cursor`** — makes the table `incremental` + `append_dedup` (omit for `full_refresh` / `overwrite`).
- **`primary_key`** — default `["id"]` (e.g. `[accountId]` for `trialBalances`).
- **`table`** — overrides Snowflake table & Airflow task name (default: camelCase → `snake_case`).
- **`entity`** — `$metadata` entity type name (only if the manifest cannot derive it).
- **`api_path`** — default `v2.0`; custom APIs use `<publisher>/<group>/<version>`.
- **`expand`** — OData `$expand` navigation properties (e.g. `dimensionSetLines`).

### How to decide which TaskGroup it belongs in
- **Put it under `master` (`d365_master`):** small, slow-changing reference/master tables loaded as `full_refresh` / `overwrite` (e.g. `accounts`, `accountingPeriods`, `dimensionValues`, `vendors`, `customers`). Fast and safe to refresh together.
- **Put it under `gl` (`d365_gl`):** only GL ledger data (`generalLedgerEntries`).
- **Create a NEW group key (e.g. `sales`, `purchasing`, `inventory`):** large transactional/fact tables loaded incrementally with `cursor` (e.g. `salesInvoices`, `purchaseInvoices`, `itemLedgerEntries`). Each group gets its own Airflow TaskGroup (`d365_<group>`), its own Airbyte connection, and its own parallel Airbyte job — so one slow or failing table never blocks the others.
- **Need a different schedule?** Set `refresh_frequency: hourly` (or another configured cadence) on that group — Airflow splits it into its own DAG automatically.

### Phase 2 Finding & Replay-History Design Decision (2026-12-28)

- **`$expand=dimensionSetLines` worked on the first run:**
  - Verified in Snowflake `RAW_D365.GENERAL_LEDGER_ENTRIES` — returns nested JSON including `code`, `displayName`, `valueCode`, and **`valueDisplayName`** (e.g. `"Blackmans Bay Shopping Centre"`).
  - **Big bonus:** Because `valueDisplayName` is included directly inside `DIMENSIONSETLINES`, it **bypasses the `dimensionValues` `403` permission blocker** for reporting names.
- **Why only 1 row had `DIMENSIONSETLINES` populated:**
  - `generalLedgerEntries` is `incremental` (`append_dedup` on `id`). Once Airbyte saves a cursor (like `2026-12-24 01:05:40`), it ignores `start_date` and only pulls newly modified rows.
- **Decision — how we will handle one-time backfills (matching `rest_api_tanda.yml`):**
  - Do **not** touch `tasks/airbyte.py` (earlier generic `dag_run.conf.reset_streams` commit `518762c` was reverted cleanly in `5819f11`).
  - Use a per-entity replay flag inside `banjos_d365_to_snowflake.yml` (`source.config`), read directly by `airbyte/d365_bc_dynamic_manifest.yaml`'s `incremental_sync` via `lookback_window` + `is_client_side_incremental: false`:
    - Why `lookback_window` is needed even with `start_date`: `start_date` only applies on the very first run (when there is no saved cursor); `lookback_window` pulls the saved cursor backward to re-read older rows.
    - When `false` (default): `lookback_window` = `PT0S` (normal fast incremental).
    - When `true` (one-time backfill): `lookback_window` = `P5Y` (or `P100Y`) so Airbyte re-reads full history and `append_dedup` on `id` updates rows with zero duplicates.
    - Remember to flip the flag back to `false` after the backfill run completes.
  - Scope: per-entity (`gl_replay_history` / `<table_name>_replay_history`), not a global flag across all incremental streams.

### Implemented Replay-History Flag & Current Airflow Variables (2026-12-28)

- **Implemented (2 files only — no changes to `tasks/airbyte.py` or `connectors/d365.py`):**
  - `airbyte/d365_bc_dynamic_manifest.yaml`: added `is_client_side_incremental: false`, dynamic per-entity `lookback_window` (`{{ 'P5Y' if config.get('<table_name>_replay_history', false) else 'PT0S' }}`), and `general_ledger_entries_replay_history` (boolean, default `false`) to `spec`.
  - `iris_ingestion_dags/config/airflow_variables/banjos_d365_to_snowflake.yml`: added `general_ledger_entries_replay_history: false` under `source.config`.
  - *Why `P5Y` works:* Airbyte requires an ISO-8601 duration (not a date). Stepping back 5 years from `2026-12-24` reaches `2021-12-24`, which is earlier than `start_date` (`2023-01-01`), so it re-reads all rows since `start_date`.

#### Current Airflow Variables Reference

| Variable | Required in dev/stage? | Current value / key settings |
|---|---|---|
| `banjos_d365_to_snowflake` | **Yes** | `source.type: d365`, `source.name: d365_source_dev`, `source.definition_name: d365_source_dev`, `source.config.environment: Production`, **`source.config.general_ledger_entries_replay_history: false`** *(set `true` for one backfill run, then back to `false`)*, `destination.name: snowflake_destination_d365_dev`, `destination.config.host: JEZRWJE-QE23832.snowflakecomputing.com`, `destination.config.database: IRIS_BANJOS_DEV_DB`, `destination.config.schema: RAW_D365`, `destination.grant_select_to_roles: [DBT_ROLE]` |
| `iris_environment` | Optional | Unset defaults to AWS Secrets Manager (only set to `dev` if explicitly overriding dbt/ingestion env) |
| `iris_dev_secrets` | Optional (only if `iris_environment` = `dev`) | `source: aws` (local `dev.json` lines commented out as fallback) |

#### Exact Steps to Backfill `DIMENSIONSETLINES` on All 280,581 GL Rows
1. In **Airflow UI → Admin → Variables → `banjos_d365_to_snowflake`**, under `source.config` set:
   ```yaml
   general_ledger_entries_replay_history: true
   ```
2. Trigger `banjos_d365_to_snowflake_daily_ingestion` once and wait for `d365_gl.general_ledger_entries` to turn green.
3. Verify `COUNT_IF(DIMENSIONSETLINES IS NOT NULL)` in `IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES`.
4. Immediately set `general_ledger_entries_replay_history: false` back in `banjos_d365_to_snowflake` so tomorrow's daily run stays fast and incremental.

### Phase 2 Verified & Completed (2026-12-28)

- All 5 Snowflake tables verified with expected results (`COMPANIES`, `DIMENSIONS`, `ACCOUNTS`, `ACCOUNTING_PERIODS`, `GENERAL_LEDGER_ENTRIES` with `DIMENSIONSETLINES` backfilled via one-time `general_ledger_entries_replay_history: true`).
- **`general_ledger_entries_replay_history` flipped back to `false`** in Airflow Variable `banjos_d365_to_snowflake` — daily runs are back to fast incremental.
- **Note on backfill runtime:** The one-time `$expand=dimensionSetLines` replay took noticeably longer than Phase 1 because Business Central joins and returns nested dimension objects inside all `280,581` rows, and Snowflake `append_dedup` deduplicates the wider payloads against the existing table. Normal daily incremental runs will stay fast.

---

## Phase 3 Detailed Blueprint — Exact Transformations & Expected Tables

This explains **in plain English** how we turn our 5 raw Snowflake tables into the **P&L** and **Balance Sheet** tables your lead asked for.

### 1. What We Start With (5 Raw Tables in `IRIS_BANJOS_DEV_DB.RAW_D365`)

| Raw Table | Rows | What It Gives Us |
|---|---|---|
| `COMPANIES` | `1` | Company ID and name (`Saxby Group`) |
| `DIMENSIONS` | `4` | Tag category names (`DEPARTMENT`, `ENTITY`, `PROJECT`, `YEAR`) |
| `ACCOUNTS` | `903` | 5-digit account number, name, category (`Assets`, `Liabilities`, `Equity`, `Income`, `COGS`, `Expense`), and type (`Posting` vs `Begin-Total`) |
| `ACCOUNTING_PERIODS` | `96` | Fiscal month/year start dates (tells us real MTD & YTD boundaries) |
| `GENERAL_LEDGER_ENTRIES` | `280,581` | Every accounting transaction + `DIMENSIONSETLINES` JSON array containing `ENTITY`, `DEPARTMENT`, `PROJECT` codes **and names (`valueDisplayName`)** |

---

### 2. Step-by-Step Transformations (3 Simple Layers)

#### Layer 1 — Staging (clean each raw table 1-to-1)

1. **`stg_d365_companies`** — rename columns cleanly (`company_id`, `company_name`).
2. **`stg_d365_accounts`** — rename columns (`account_id`, `account_number`, `account_name`, `account_category`, `account_type`).
   - **Important:** keep a flag `is_posting_account = (account_type = 'Posting')` so we never double-count subtotal/heading rows (`Begin-Total`).
3. **`stg_d365_accounting_periods`** — turn each period's `starting_date` into a clean date window:
   - `period_start_date` = `starting_date`
   - `period_end_date` = next period's `starting_date` minus 1 day (using SQL `LEAD()`)
   - Assign `fiscal_year` (e.g. `FY2026` for `2025-07-01` → `2026-06-30`) and `period_number` (`1` to `12`).
4. **`stg_d365_general_ledger_entries`** — clean column names and types (`gl_entry_id`, `account_number`, `posting_date`, `debit_amount`, `credit_amount`, `net_amount = debit_amount - credit_amount`, `description`, `dimension_set_lines`, `last_modified_at`).
   - **Deduplication safety:** already deduped by `id` in Airbyte `append_dedup`, confirmed unique in Phase 1.
5. **`stg_d365_gl_dimensions`** — unpack the nested `DIMENSIONSETLINES` JSON array using Snowflake's `LATERAL FLATTEN(input => dimension_set_lines)` and pivot into **1 clean row per `gl_entry_id`**:
   - `entity_code` & `entity_name` (e.g. `BBSC` / `Blackmans Bay Shopping Centre`)
   - `department_code` & `department_name`
   - `project_code` & `project_name`
   - `year_code` *(if present)*
   - *(This works **without** `dimensionValues` because `valueDisplayName` is already inside `DIMENSIONSETLINES`!)*

#### Layer 2 — Intermediate (join everything into 1 clean fact table)

- **`int_d365_gl_enriched`** — **one row per GL transaction**, joining:
  - `stg_d365_general_ledger_entries`
  - `LEFT JOIN stg_d365_gl_dimensions` on `gl_entry_id`
  - `LEFT JOIN stg_d365_accounts` on `account_number` (filter `is_posting_account = true` for financial totals)
  - `LEFT JOIN stg_d365_accounting_periods` where `posting_date BETWEEN period_start_date AND period_end_date`
  - `LEFT JOIN stg_d365_companies` on `company_id`
- **Important date rule (from Phase 1):** keep a flag `is_future_entry = (posting_date > CURRENT_DATE())` — rows exist up to `2027-05-01`, so report tables **must** filter `posting_date <= period_end_date` so future-dated entries are never mixed into current-period totals.

#### Layer 3 — Expected Output Tables After Phase 3

##### Output Table 1: `mart_d365_pnl_monthly` (Profit & Loss — Actuals)
- **What goes in:** `int_d365_gl_enriched` filtered to P&L categories (`Income`, `Cost of Goods Sold`, `Expense`) and `is_posting_account = true` and `posting_date <= period_end_date`.
- **Grain (1 row per):** fiscal period × entity × department × project × account.
- **How totals are calculated:**
  - `mtd_actual` = `SUM(amount)` for that exact fiscal month (`period_start_date` → `period_end_date`).
  - `ytd_actual` = running `SUM(mtd_actual)` from period 1 of that `fiscal_year` up to that period.
  - `pct_of_sales` = `actual / total_sales_excl_misc_and_interest` *(once Finance confirms which exact 5-digit codes are Sales vs Misc/Interest)*.

| Example Column | Example Value | Ready in Phase 3? |
|---|---|---|
| `fiscal_year` | `FY2026` | Yes |
| `period_name` / `period_end_date` | `Dec 2026` / `2026-12-31` | Yes |
| `entity_code` / `entity_name` | `BBSC` / `Blackmans Bay Shopping Centre` | Yes |
| `department_code` / `department_name` | `DEPT01` / *(from `valueDisplayName`)* | Yes |
| `project_code` / `project_name` | `PROJ01` / *(from `valueDisplayName`)* | Yes |
| `account_number` / `account_name` | `40100` / `Sales Revenue` | Yes |
| `account_category` | `Income` | Yes |
| `report_row` *(P&L line, e.g. Revenue, COGS, Wages)* | *(maps from Finance sheet)* | **Waiting on Finance mapping** |
| `mtd_actual` | `125,400.00` | Yes |
| `ytd_actual` | `780,250.00` | Yes |
| `mtd_prior_year` / `ytd_prior_year` | `NULL` *(no FY2025 in BC yet)* | **Waiting on FY2025 history** |
| `mtd_budget` / `ytd_budget` | `NULL` *(no Budget in API v2.0)* | **Waiting on Budget source** |
| `mtd_variance` / `ytd_variance` | *(computed once budget/prior year exist)* | **Phase 4** |

##### Output Table 2: `mart_d365_balance_sheet` (Balance Sheet — Actuals)
- **What goes in:** `int_d365_gl_enriched` filtered to Balance Sheet categories (`Assets`, `Liabilities`, `Equity`) and `is_posting_account = true`.
- **Grain (1 row per):** period end date × entity × account *(and optionally department/project)*.
- **How totals are calculated:**
  - `balance_amount` = **cumulative running total** of all GL entries with `posting_date <= period_end_date` *(crucial: never includes future-dated rows after `period_end_date`)*.

| Example Column | Example Value | Ready in Phase 3? |
|---|---|---|
| `fiscal_year` | `FY2026` | Yes |
| `period_end_date` | `2026-12-31` | Yes |
| `entity_code` / `entity_name` | `BBSC` / `Blackmans Bay Shopping Centre` | Yes |
| `account_number` / `account_name` | `10100` / `Cash at Bank` | Yes |
| `account_category` | `Assets` | Yes |
| `report_row` *(BS line from Finance)* | *(maps from Finance sheet)* | **Waiting on Finance mapping** |
| `current_period_balance` | `450,120.00` | Yes |
| `prior_year_balance` | `NULL` *(no FY2025 in BC yet)* | **Waiting on FY2025 history** |

---

### 3. What Changes in Phase 4 (Zero Rework Needed)

When the missing pieces arrive, we just **plug them into** these exact tables:
1. **Finance 5-digit account mapping CSV** → `LEFT JOIN` to fill `report_row` (rolling multiple codes into EBITDA → EBIT → Profit After Tax → Retained Income).
2. **Budget source** → `LEFT JOIN` to fill `mtd_budget`, `ytd_budget`, and variance columns.
3. **FY2025 historical data** (if Finance provides it) → automatically fills `mtd_prior_year`, `ytd_prior_year`, and `prior_year_balance`.
4. **Sign convention check:** Verify with Finance/reconciliation sheet whether Revenue/Liabilities/Equity should be flipped (`* -1`) so reports show positive numbers (in accounting GLs, credits are often negative!).
