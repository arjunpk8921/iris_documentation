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
| Already in DAG (`gl`) | `generalLedgerEntries` | 280,581 *(238,319 loaded from `2025-12-01`)* | Incremental on `lastModifiedDateTime` (`append_dedup` by `id`); moving `start_date` earlier to capture all rows |
| Ready to add in Phase 2 | `accounts` | 903 | Chart of Accounts (5-digit code, name, category, type; full refresh) |
| Ready to add in Phase 2 | `accountingPeriods` | 96 | Fiscal year and month boundaries for MTD/YTD (full refresh) |
| Needs manifest update (Phase 2) | `generalLedgerEntries` with `$expand=dimensionSetLines` | same as GL | Adds `DEPARTMENT`, `ENTITY`, and `PROJECT` tags to each GL entry |
| Blocked (`403` permission) | `dimensionValues` | — | Human-readable names of entity/department/project values; waiting on BC permission |
| Not in API `v2.0` | `Budget` | — | Needed for MTD/YTD budget columns; needs a separate source later |
| Excluded for now | `trialBalances`, `balanceSheets`, `incomeStatements` | 903 / 83 / 64 | Not included — lead confirmed that data was shared separately |

---

## Phase 1 — Run & Verify the Current `D365-dev` DAG in Dev *(Current Phase)*

**Goal:** Prove the existing 3-table DAG (`companies`, `dimensions`, `generalLedgerEntries`) works end-to-end with automatic Airbyte provisioning and writes clean flattened rows to Snowflake.

1. **Create the local secrets file** (never commit to git):
   - Path: `/opt/airflow/secrets/dev.json`
   - Keys needed:
     - `D365_TENANT_ID`, `D365_CLIENT_ID`, `D365_CLIENT_SECRET` (from lead)
     - `BANJOS_SNOWFLAKE_PRIVATE_KEY` (for `AIRBYTE_USER`)
     - Airbyte OAuth credentials (same keys used in staging secret `iris-stg-airflow-mMKiJM`)
2. **Set Airflow Variables in dev Airflow UI (`Admin → Variables`):**
   - `iris_environment` = `dev` *(plain text, no comments)*
   - `iris_dev_secrets` = `source: file` and `file: /opt/airflow/secrets/dev.json`
   - `banjos_d365_to_snowflake` = contents of `iris_ingestion_dags/config/airflow_variables/banjos_d365_to_snowflake.yml` (already aligned to `d365_source_dev`, `snowflake_destination_d365_dev`, and `JEZRWJE-QE23832.snowflakecomputing.com`)
3. **Update `start_date` in `d365.yml`** to an earlier date *(exact date to be confirmed)* so all **280,581** GL rows are pulled instead of stopping at `2025-12-01` (238,319 rows; ~42,262 older rows missing).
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
   - **Prior-year actuals** and year-over-year variance.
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
- **Local secrets safety:** Keep `/opt/airflow/secrets/dev.json` outside git; `iris_dev_secrets` is only used when `iris_environment` is `dev` (never in `stage`/`prod`).
