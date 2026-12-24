# D365 Business Central Deep-Dive Reference

Plain-English, step-by-step reference covering how the D365 Business Central (Wiise) ingestion pipeline works end to end — complementing the concise execution flow in [`d365_daily_dag_flow.md`](./d365_daily_dag_flow.md).

---

## 1. End-to-End Architecture

```
d365.yml + Airflow Variable (banjos_d365_to_snowflake)
        │
        ▼ (parse time: expand_streams → configure_streams → grouped_connections)
DAG: banjos_d365_to_snowflake_daily_ingestion
        │
        ├─► provision_connection
        │     ├─ Resolves secrets (dev.json or AWS Secrets Manager)
        │     ├─ Calls Airbyte API to create/update declarative connector definition
        │     ├─ Creates/updates Airbyte source (d365_source_dev) & Snowflake destination
        │     └─ Creates/updates one Airbyte connection per group (master, gl)
        │
        ├─► d365_master.sync (async) ─► companies, dimensions (sensors) ─┐
        │                                                                 ├─► grant_select_to_roles (DBT_ROLE)
        └─► d365_gl.sync (async)     ─► general_ledger_entries (sensor)  ─┴─► publish_ingestion_asset
```

- **Branch:** `D365-dev` (rebased onto `origin/production` `dd135b5`, `0.0.27-prd`).
- **Source manifest:** `airbyte/d365_bc_dynamic_manifest.yaml` (Airbyte low-code CDK `7.27.0`, `type: DeclarativeSource`).
- **Target Snowflake schema:** `IRIS_BANJOS_DEV_DB.RAW_D365`.
- **Why not `rest_api` DSL?** D365 uses the same lifecycle hooks as `rest_api.py` (`CUSTOM_DEFINITION = True` + `declarative_manifest()`), while keeping its own `connectors/d365.py` for dynamic `$metadata` streams, `companies` substream partitioning, grouped syncs, and `SEED_CURSOR = False`.

---

## 2. Authentication (OAuth 2.0 Client Credentials)

Airbyte logs in **as an app (not a human user)** using Microsoft Entra ID (Azure AD):

- **Method:** `POST` (`client_credentials` grant)
- **URL:**
  ```
  https://login.microsoftonline.com/<D365_TENANT_ID>/oauth2/v2.0/token
  ```
- **Credentials sent:**
  - `client_id`: `<D365_CLIENT_ID>`
  - `client_secret`: `<D365_CLIENT_SECRET>`
  - `scope`: `https://api.businesscentral.dynamics.com/.default`
- Airbyte attaches the returned Bearer `access_token` to every Business Central request and refreshes it automatically.

---

## 3. Secrets & Where Credentials Live

No credentials are stored in git — only `${PLACEHOLDER}` names:

| Placeholder | Purpose |
|---|---|
| `D365_TENANT_ID` | Microsoft Entra ID (Azure AD) Tenant ID |
| `D365_CLIENT_ID` | App Registration Client ID (with BC API permissions) |
| `D365_CLIENT_SECRET` | App Registration Client Secret |
| `BANJOS_SNOWFLAKE_PRIVATE_KEY` | Snowflake key-pair private key for `AIRBYTE_USER` |
| Airbyte OAuth credentials | Client ID/secret used by Airflow to call Airbyte's API |

Where `utils/secrets.py` reads them **at task runtime**:

- **Local `dev`** (`iris_environment` = `dev` and `iris_dev_secrets.source` = `file`): reads a single JSON object from `/opt/airflow/secrets/dev.json` (kept outside git) with the same key names as AWS Secrets Manager.
- **`stage`, `prod`, unset, or unknown value:** always reads AWS Secrets Manager (`arn:aws:secretsmanager:ap-southeast-2:039293892564:secret:iris-stg-airflow-mMKiJM`, region `ap-southeast-2`).

> Note: `environment` inside `banjos_d365_to_snowflake.yml` is the **Business Central environment name** (`Production`, or a BC sandbox name).

---

## 4. Automatic Connector Provisioning (No Manual Airbyte UI Step)

Previously, custom declarative connectors required importing and publishing `d365_bc_dynamic_manifest.yaml` manually in Airbyte's Builder UI and pasting the generated `source_definition_id` UUID into every environment's Airflow Variable.

With `CUSTOM_DEFINITION = True` and `declarative_manifest()` in `connectors/d365.py`:
1. `provision_connection` calls `ensure_declarative_source_definition()`.
2. Airflow talks directly to `workspaces/{workspace}/definitions/declarative_sources`.
3. If `definition_name: d365_source_dev` does not exist yet → Airbyte **creates it** from the repo YAML.
4. If it already exists and the repo YAML changed → Airbyte **updates it automatically** (`PUT`).
5. Airflow receives the `definitionId` and uses it for the source actor — no manual UI import and no `source_definition_id` UUID required.

---

## 5. Dynamic Schema Discovery (`$metadata`)

Instead of hard-coding column lists in Python or YAML, Airbyte fetches Business Central's XML blueprint during discovery:

```
GET https://api.businesscentral.dynamics.com/v2.0/<tenant>/<env>/api/v2.0/$metadata
Accept: application/xml
```

### Example response (simplified)
```xml
<edmx:Edmx>
  <edmx:DataServices>
    <Schema>
      <EntityType Name="dimension">
        <Property Name="id" Type="Edm.Guid" />
        <Property Name="code" Type="Edm.String" />
        <Property Name="displayName" Type="Edm.String" />
        <Property Name="lastModifiedDateTime" Type="Edm.DateTimeOffset" />
      </EntityType>
    </Schema>
  </edmx:DataServices>
</edmx:Edmx>
```

### How Airbyte processes it (`metadata_schema_loader`)
1. `XmlDecoder` parses the XML into nested objects.
2. `DpathExtractor` navigates `edmx:Edmx` → `edmx:DataServices` → `Schema` → `EntityType`.
3. `RecordFilter` selects only the `<EntityType>` where `@Name == parameters.entity` (e.g., `company`, `dimension`, `generalLedgerEntry`).
4. `SchemaTypeIdentifier` loops over each `<Property>`, reading `@Name` as the column name and mapping `@Type` via `types_mapping`:

| Business Central XML `@Type` | Airbyte Type |
|---|---|
| `Edm.Guid`, `Edm.String`, `Edm.Stream` | `string` |
| `Edm.Boolean` | `boolean` |
| `Edm.Int32`, `Edm.Int64` | `integer` |
| `Edm.Decimal` | `number` |
| `Edm.Date` | `date` |
| `Edm.DateTimeOffset` | `timestamp_with_timezone` |
| `Microsoft.NAV.*` enums (e.g., `customerBlocked`) | `string` |

5. `schema_transformations` (`AddFields`) explicitly adds `"@odata.etag": { "type": ["null", "string"] }`, because Business Central includes `@odata.etag` on JSON records even though it is not listed in `$metadata`.

> If a custom BC API introduces a new `Microsoft.NAV.*` enum not listed in `types_mapping`, discovery fails with `"Invalid Airbyte data type"` — add a `TypesMap` entry with `target_type: string` in `airbyte/d365_bc_dynamic_manifest.yaml`.

---

## 6. How Each Stream Runs

All data endpoints return an **OData JSON envelope**:
```json
{
  "@odata.context": ".../$metadata#companies",
  "value": [
    { "id": "aaa-111", "name": "Banjos Bakery", "@odata.etag": "..." },
    { "id": "bbb-222", "name": "Banjos Cafe",   "@odata.etag": "..." }
  ],
  "@odata.nextLink": "https://api.businesscentral.dynamics.com/...?$skiptoken=..."
}
```

- **Unboxing rows:** `RecordSelector` (`DpathExtractor`, `field_path: [value]`) extracts each object inside `value` as its own row and discards `@odata.context`.
  - *Pitfall:* if a connector lacks `field_path: [value]`, Airbyte writes the entire envelope as **1 row** with `@ODATA.CONTEXT` and a `VALUE` array column.
- **Pagination:** if `@odata.nextLink` is present, Airbyte follows that URL until it disappears (`stop_condition: not response.get('@odata.nextLink')`).
- **Page size:** `Prefer: odata.maxpagesize=1000` (default; configurable via `page_size`).
- **Concurrency:** `concurrency_level: 2` (stays safely below BC's ~5 concurrent request limit per app).

### Stream A: `companies` (built-in parent stream, group `master`)
- **URL:** `GET .../api/v2.0/companies`
- **Mode:** `full_refresh` + `overwrite` → replaces `RAW_D365.COMPANIES` every run.
- **Primary key:** `["id"]`.
- **Two jobs:** loads `RAW_D365.COMPANIES` **and** supplies every `company_id` to all dynamic streams via `SubstreamPartitionRouter` (`parent_key: id` → `partition_field: company_id`). Also used by Airbyte's `CheckStream` credential test.

### Stream B: `dimensions` (dynamic stream, group `master`)
- **URL:** `GET .../api/v2.0/companies(<company_id>)/dimensions` (runs once per company, max 2 in parallel).
- **Mode:** `full_refresh` + `overwrite` → replaces `RAW_D365.DIMENSIONS` every run (no `$filter`).
- **Primary key:** `["id"]`.
- **Entity in `$metadata`:** `dimension` (auto-derived by stripping trailing `s`).

### Stream C: `generalLedgerEntries` (dynamic incremental stream, group `gl`)
- **URL (page 1 per company):**
  ```
  GET .../api/v2.0/companies(<company_id>)/generalLedgerEntries?$filter=lastModifiedDateTime gt <start_time>
  ```
  - **First run:** `<start_time>` = `start_date` (`2025-12-01T00:00:00Z`).
  - **Later runs:** `<start_time>` = Airbyte's saved cursor **for that specific company**.
  - **Page 2+:** follows `@odata.nextLink` without appending a new `$filter` (`and not next_page_token`).
- **Mode:** `incremental` + `append_dedup` → appends new/changed rows into `RAW_D365.GENERAL_LEDGER_ENTRIES` and deduplicates by `primary_key: ["id"]`.
- **Entity in `$metadata`:** `generalLedgerEntry` (auto-derived `ies` → `y`).
- **No Snowflake cursor seeding (`SEED_CURSOR = False`):** each company has its own cursor in Airbyte state. A table-wide `MAX(lastModifiedDateTime)` from Snowflake would mix companies and could skip older rows from another company.

---

## 7. Snowflake Loading, Grants & Scheduling

- **Tables in `IRIS_BANJOS_DEV_DB.RAW_D365`:**
  - `COMPANIES` (`full_refresh` / `overwrite`)
  - `DIMENSIONS` (`full_refresh` / `overwrite`)
  - `GENERAL_LEDGER_ENTRIES` (`incremental` / `append_dedup`)
- Each table gets Airbyte metadata columns (`_AIRBYTE_RAW_ID`, `_AIRBYTE_EXTRACTED_AT`, `_AIRBYTE_META`, `_AIRBYTE_GENERATION_ID`) plus all BC columns from `$metadata` and `@odata.etag`.
- **`grant_select_to_roles`** (`trigger_rule="all_done"`): grants `USAGE` on `RAW_D365` and `SELECT` on each table to `DBT_ROLE` after every sync (since `overwrite` syncs replace the table and drop prior grants).
- **`publish_ingestion_asset`**: always emits `iris://banjos/ingestion/d365_to_snowflake_daily`; `schedules_dbt: false` in `d365.yml` ensures no dbt DAG waits on it yet.

---

## 8. Adding New Endpoints or Groups

Everything is a YAML edit in `iris_ingestion_dags/config/tenants/banjos/source/d365.yml` — no Python or Airbyte UI changes required:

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

| Endpoint option | Default | Purpose |
|---|---|---|
| `cursor` | *(omit)* | Sets `incremental` + `append_dedup` (usually `lastModifiedDateTime`); omit for `full_refresh` + `overwrite` |
| `primary_key` | `["id"]` | Primary key for dedup |
| `table` | camelCase → `snake_case` | Overrides Snowflake table & Airflow task name |
| `entity` | Auto-derived singular | `$metadata` `<EntityType Name="...">` override |
| `api_path` | `v2.0` | Custom APIs only: `<publisher>/<group>/<version>` |

- Adding a new key under `groups` creates a new `d365_<group>` `TaskGroup` and Airbyte connection on the next `provision_connection` run.
- Moving an endpoint between groups automatically removes it from the old group's Airbyte connection.
- Setting `refresh_frequency` on a group splits it into its own cadence DAG while still sharing the single Airbyte source.
