# D365 Business Central Ingestion — High-Level Overview

A plain-English walkthrough of how the D365 Business Central (Wiise) → Snowflake pipeline works end to end. For the exact task-by-task code trace, see [d365_daily_dag_flow.md](./d365_daily_dag_flow.md).

## 1. Authentication (OAuth 2.0 Client Credentials)

Airbyte logs in as an app (not a human user) using Microsoft Entra ID:

- **URL:** `POST https://login.microsoftonline.com/<D365_TENANT_ID>/oauth2/v2.0/token`
- **Credentials:** `client_id` (`D365_CLIENT_ID`), `client_secret` (`D365_CLIENT_SECRET`)
- **Scope:** `https://api.businesscentral.dynamics.com/.default`
- Airbyte attaches the returned Bearer token to every Business Central request and refreshes it automatically.

## 2. Exact Order of API Calls & Data Flow

All data calls go to:
`https://api.businesscentral.dynamics.com/v2.0/<D365_TENANT_ID>/<environment>/api/v2.0/...`

1. **Setup & health check (`provision_connection`):**
   - Airflow uploads/updates `airbyte/d365_bc_dynamic_manifest.yaml` in Airbyte automatically via `declarative_sources` (no manual Builder UI step).
   - Airbyte checks credentials by pinging `companies` (`CheckStream`).
2. **Schema discovery — runs *before* data sync (only when a group connection is missing or a new table is added):**
   - `GET .../api/v2.0/$metadata` (`Accept: application/xml`) — called **once for the whole environment**, not per company.
   - Tells Airbyte column names and data types (`Edm.*` and `Microsoft.NAV.*` enums), plus `@odata.etag`.
   - Does **not** decide which tables to sync — `d365.yml` does.
   - Skipped on normal daily runs when nothing changed in `d365.yml`.
3. **Group `master` sync (`d365_master.sync`):**
   - `GET .../api/v2.0/companies` → writes `RAW_D365.COMPANIES` (`full_refresh` / `overwrite`).
   - For each `company_id` returned: `GET .../api/v2.0/companies(<company_id>)/dimensions` (max 2 concurrent requests) → writes `RAW_D365.DIMENSIONS` (`full_refresh` / `overwrite`).
4. **Group `gl` sync (`d365_gl.sync`, runs in parallel with `master`):**
   - Calls `GET .../api/v2.0/companies` internally **only** to get `company_id`s (does not write `RAW_D365.COMPANIES` in this job).
   - For each `company_id`: `GET .../api/v2.0/companies(<company_id>)/generalLedgerEntries?$filter=lastModifiedDateTime gt <last_cursor_or_start_date>` → appends & deduplicates by `id` into `RAW_D365.GENERAL_LEDGER_ENTRIES` (`incremental` / `append_dedup`).
   - First run starts at `start_date` (`2025-12-01T00:00:00Z`); later runs resume from each company's saved cursor.
5. **Finish (`grant_select_to_roles` → `publish_ingestion_asset`):**
   - Restores `USAGE` on `RAW_D365` and `SELECT` on each synced table for `DBT_ROLE` (since `overwrite` syncs replace tables and drop grants).
   - Publishes the Airflow asset; dbt does **not** wait on it yet (`schedules_dbt: false`).

## 3. How Responses Are Unpacked into Snowflake

Business Central returns an OData JSON envelope:

```json
{
  "@odata.context": ".../$metadata#companies(...)/dimensions",
  "value": [ { "id": "...", ... }, { "id": "...", ... } ],
  "@odata.nextLink": "https://... (only if > 1000 rows)"
}
```

- `RecordSelector` (`DpathExtractor`, `field_path: [value]`) extracts **each item in `value` as its own row** (avoiding a single-row `{@ODATA.CONTEXT, VALUE}` table).
- Airbyte follows `@odata.nextLink` until all pages are fetched (`odata.maxpagesize=1000`).
- Target schema: `IRIS_BANJOS_DEV_DB.RAW_D365` (staging/dev Variable template).

## 4. Tables Synced by Current `d365.yml`

| Group | Table | Mode | Primary Key | Cursor |
|---|---|---|---|---|
| `master` | `COMPANIES` | `full_refresh` / `overwrite` | `["id"]` | — |
| `master` | `DIMENSIONS` | `full_refresh` / `overwrite` | `["id"]` | — |
| `gl` | `GENERAL_LEDGER_ENTRIES` | `incremental` / `append_dedup` | `["id"]` | `lastModifiedDateTime` |

To add a table or group, edit `connection.groups` in `iris_ingestion_dags/config/tenants/banjos/source/d365.yml` — no Python or Airbyte UI changes needed.

## 5. Where Secret Keys Come From

No secrets are stored in git — only `${KEY}` placeholders:

- `D365_TENANT_ID`, `D365_CLIENT_ID`, `D365_CLIENT_SECRET` (from the Microsoft Entra ID app registration for Business Central / Wiise)
- `BANJOS_SNOWFLAKE_PRIVATE_KEY` (key-pair auth for `AIRBYTE_USER`)
- Airbyte OAuth login credentials

At runtime (`utils/secrets.py`):
- **`stage` / `prod` / unset:** AWS Secrets Manager (`iris-stg-airflow-mMKiJM`, region `ap-southeast-2`).
- **`dev` (`iris_environment: dev` + `iris_dev_secrets.source: file`):** local JSON file `/opt/airflow/secrets/dev.json` with the same key names.
