# D365 Business Central — Data Integrity & Testing Guide

A plain-English testing guide for validating `RAW_D365` data in Snowflake. Each test set clearly states **what it compares against**, **why we run it**, the **SQL to run**, and the **pass criteria**.

*(Quick note: run `DESCRIBE TABLE RAW_D365.GENERAL_LEDGER_ENTRIES;` first if any column name like `DEBITAMOUNT`, `CREDITAMOUNT`, or `ACCOUNTNUMBER` differs slightly in Snowflake.)*

---

## QA Test Levels (`UT`, `SIT`, `UAT`) — Explained Simply

### 1. UT — Unit Testing *(checking one small piece at a time)*
- **What it means:** Test each file, script, or single table **by itself** before connecting anything else.
- **When we run it:** On every code change (Python) and right after each table loads into Snowflake.
- **What we check:**
  - **Code unit tests** (`tests/test_d365.py`, `test_airbyte.py`, `test_ingestion_dags.py`, `test_secrets.py` — 217+ tests passing): checks YAML parsing, DAG task wiring, `expand` parameter, `schedules_dbt`, `grant_select_to_roles`, and AWS secret fallback.
  - **Set 2 — Uniqueness:** No table has duplicate `ID` rows.
  - **Set 3 — Double-Entry Balance:** Total debits minus total credits in `GENERAL_LEDGER_ENTRIES` equals `0.00`.
  - **Set 6 — Nulls & Date Bounds:** No empty `ID`, `POSTINGDATE`, or `ACCOUNTNUMBER`; record `MIN(POSTINGDATE)` (`2025-07-01`) and `MAX(POSTINGDATE)` (`2027-05-01`).

### 2. SIT — System Integration Testing *(checking all systems working together)*
- **What it means:** Test the **whole connected pipeline** end to end — `Business Central API → Airbyte → Airflow → Snowflake → DBT_ROLE grants` — to make sure every handoff works.
- **When we run it:** When deploying to Dev DB and again when deploying to Stage DB.
- **What we check:**
  - **Airflow + Airbyte run:** `provision_connection` uploads `d365_bc_dynamic_manifest.yaml` automatically, `$metadata` succeeds, `d365_master.sync` and `d365_gl.sync` start in parallel, all table sensors turn green, `grant_select_to_roles` gives `DBT_ROLE` `SELECT` access, and `publish_ingestion_asset` succeeds without triggering dbt (`schedules_dbt: false`).
  - **Set 1 — Completeness (Snowflake vs BC API):** Exact row counts match Business Central (`1`, `4`, `903`, `96`, `280,581`).
  - **Set 4 — Referential Integrity (GL vs `ACCOUNTS`):** Every GL entry matches a real `Posting` account (zero orphan or `Begin-Total` heading rows).
  - **Set 5 — `DIMENSIONSETLINES` (GL JSON vs `DIMENSIONS`):** Entity, department, and project tags and `valueDisplayName` are filled in cleanly.
  - **Set 7 — Dev DB vs Stage DB parity:** Row counts, total debits, and total credits match between `IRIS_BANJOS_DEV_DB` and `<STAGE_DB>`.
  - **Incremental re-run check:** With `general_ledger_entries_replay_history: false`, the next scheduled/manual run finishes quickly and adds zero duplicate rows.

### 3. UAT / Reconciliation — User Acceptance Testing *(checking with Business / Finance)*
- **What it means:** Prove to the data lead and Finance team that our Snowflake numbers match **Business Central's official reports** to the exact cent.
- **When we run it:** Before signing off the data for P&L and Balance Sheet reporting.
- **What we check:**
  - **Set 8 — Financial Reconciliation (Snowflake GL vs Lead's BC exports):** Compare net balance per account up to a closed period end date against the separate **`trialBalances`**, **`balanceSheets`**, and **`incomeStatements`** exports shared by the lead.
  - Confirm sign convention (whether revenue/liabilities/equity should be flipped `* -1` for display).

---

## Overview — What Each Test Set Compares Against

| Test Set | Compares... | Purpose |
|---|---|---|
| **Set 1: Completeness** | Snowflake `RAW_D365` **vs** Business Central API totals | Confirm no rows were missed during sync |
| **Set 2: Uniqueness** | Inside each Snowflake table (self-check) | Confirm Airbyte `append_dedup` created zero duplicates |
| **Set 3: Double-Entry Balance** | Total Debits **vs** Total Credits inside `GENERAL_LEDGER_ENTRIES` | Confirm the accounting ledger balances (`0.00` difference) |
| **Set 4: Referential Integrity** | `GENERAL_LEDGER_ENTRIES` **vs** `ACCOUNTS` | Confirm every GL entry maps to a valid `Posting` account |
| **Set 5: `DIMENSIONSETLINES` Coverage** | Flattened `DIMENSIONSETLINES` **vs** `DIMENSIONS` (and itself) | Confirm entity/department/project tags and display names loaded cleanly |
| **Set 6: Nulls & Date Bounds** | Inside `GENERAL_LEDGER_ENTRIES` (self-check) | Confirm no missing keys/dates and track future-dated rows (`2027-05-01`) |
| **Set 7: Dev DB vs Stage DB** | `IRIS_BANJOS_DEV_DB.RAW_D365` **vs** `<STAGE_DB>.RAW_D365` | Confirm the stage load matches dev identically |
| **Set 8: Financial Reconciliation** | Snowflake GL totals **vs** Lead's separate `trialBalances` / `balanceSheets` / `incomeStatements` | Gold-standard check: confirm our numbers match Business Central's own reports to the cent |

---

## Set 1 — Completeness *(Snowflake vs Business Central API)*

**Why:** Confirms every table pulled all expected rows from Business Central.

```sql
SELECT 'COMPANIES' AS tbl, COUNT(*) AS row_count FROM RAW_D365.COMPANIES
UNION ALL SELECT 'DIMENSIONS', COUNT(*) FROM RAW_D365.DIMENSIONS
UNION ALL SELECT 'ACCOUNTS', COUNT(*) FROM RAW_D365.ACCOUNTS
UNION ALL SELECT 'ACCOUNTING_PERIODS', COUNT(*) FROM RAW_D365.ACCOUNTING_PERIODS
UNION ALL SELECT 'GENERAL_LEDGER_ENTRIES', COUNT(*) FROM RAW_D365.GENERAL_LEDGER_ENTRIES;
```

**Pass criteria:** `COMPANIES` = `1`, `DIMENSIONS` = `4`, `ACCOUNTS` = `903`, `ACCOUNTING_PERIODS` = `96`, `GENERAL_LEDGER_ENTRIES` = `280,581` *(or higher if new entries were posted in BC)*.

---

## Set 2 — Uniqueness *(Self-check inside Snowflake)*

**Why:** Confirms Airbyte `append_dedup` / `overwrite` did not create duplicate rows.

```sql
SELECT 'COMPANIES' AS tbl, COUNT(*) AS total, COUNT(DISTINCT ID) AS distinct_ids FROM RAW_D365.COMPANIES
UNION ALL SELECT 'DIMENSIONS', COUNT(*), COUNT(DISTINCT ID) FROM RAW_D365.DIMENSIONS
UNION ALL SELECT 'ACCOUNTS', COUNT(*), COUNT(DISTINCT ID) FROM RAW_D365.ACCOUNTS
UNION ALL SELECT 'ACCOUNTING_PERIODS', COUNT(*), COUNT(DISTINCT ID) FROM RAW_D365.ACCOUNTING_PERIODS
UNION ALL SELECT 'GENERAL_LEDGER_ENTRIES', COUNT(*), COUNT(DISTINCT ID) FROM RAW_D365.GENERAL_LEDGER_ENTRIES;
```

**Pass criteria:** `total = distinct_ids` for every table.

---

## Set 3 — Double-Entry Balance *(Debits vs Credits inside GL)*

**Why:** In double-entry accounting, every journal entry must balance — total debits minus total credits must equal `0.00`.

```sql
SELECT
  ROUND(SUM(DEBITAMOUNT), 2) AS total_debits,
  ROUND(SUM(CREDITAMOUNT), 2) AS total_credits,
  ROUND(SUM(DEBITAMOUNT) - SUM(CREDITAMOUNT), 2) AS net_diff
FROM RAW_D365.GENERAL_LEDGER_ENTRIES;
```

**Pass criteria:** `net_diff = 0.00`. *(If non-zero, group by `POSTINGDATE` or `DOCUMENTNUMBER` to find the unbalanced entry.)*

---

## Set 4 — Referential Integrity *(`GENERAL_LEDGER_ENTRIES` vs `ACCOUNTS`)*

**Why:** Confirms no GL entry points to a missing account or a heading/subtotal (`Begin-Total`) row.

```sql
-- 1. GL entries with no matching account in ACCOUNTS (expect 0)
SELECT COUNT(*) AS orphan_account_rows
FROM RAW_D365.GENERAL_LEDGER_ENTRIES gl
LEFT JOIN RAW_D365.ACCOUNTS a
  ON gl.ACCOUNTNUMBER = a.NUMBER
WHERE a.NUMBER IS NULL;

-- 2. GL entries posted to non-Posting accounts (expect 0)
SELECT COUNT(*) AS non_posting_rows
FROM RAW_D365.GENERAL_LEDGER_ENTRIES gl
JOIN RAW_D365.ACCOUNTS a
  ON gl.ACCOUNTNUMBER = a.NUMBER
WHERE a.ACCOUNTTYPE != 'Posting';
```

**Pass criteria:** Both return `0`.

---

## Set 5 — `DIMENSIONSETLINES` Coverage *(`DIMENSIONSETLINES` vs `DIMENSIONS`)*

**Why:** Confirms `$expand=dimensionSetLines` populated tags and `valueDisplayName` (which bypasses the `dimensionValues` `403` block).

```sql
-- 1. Overall coverage across all GL rows
SELECT
  COUNT(*) AS total_rows,
  COUNT_IF(DIMENSIONSETLINES IS NOT NULL) AS has_dim_array,
  COUNT_IF(ARRAY_SIZE(DIMENSIONSETLINES) > 0) AS has_at_least_1_dim
FROM RAW_D365.GENERAL_LEDGER_ENTRIES;

-- 2. Breakdown by dimension code (expect ENTITY, DEPARTMENT, PROJECT, YEAR)
SELECT
  d.value:code::STRING AS dim_code,
  COUNT(*) AS tag_count,
  COUNT(DISTINCT d.value:valueCode::STRING) AS distinct_codes,
  COUNT_IF(d.value:valueDisplayName::STRING IS NULL OR d.value:valueDisplayName::STRING = '') AS missing_display_name
FROM RAW_D365.GENERAL_LEDGER_ENTRIES gl,
LATERAL FLATTEN(input => gl.DIMENSIONSETLINES) d
GROUP BY 1
ORDER BY 1;
```

**Pass criteria:** High/expected coverage on `ENTITY`, `DEPARTMENT`, and `PROJECT`; `missing_display_name` is `0` (or low and explainable).

---

## Set 6 — Nulls & Date Bounds *(Self-check inside `GENERAL_LEDGER_ENTRIES`)*

**Why:** Catches missing critical fields and tracks future-dated rows (`POSTINGDATE > CURRENT_DATE()`).

```sql
SELECT
  COUNT_IF(ID IS NULL) AS null_ids,
  COUNT_IF(POSTINGDATE IS NULL) AS null_posting_dates,
  COUNT_IF(ACCOUNTNUMBER IS NULL) AS null_accounts,
  COUNT_IF(POSTINGDATE > CURRENT_DATE()) AS future_dated_rows,
  MIN(POSTINGDATE) AS min_posting_date,
  MAX(POSTINGDATE) AS max_posting_date,
  MIN(LASTMODIFIEDDATETIME) AS min_modified,
  MAX(LASTMODIFIEDDATETIME) AS max_modified
FROM RAW_D365.GENERAL_LEDGER_ENTRIES;
```

**Pass criteria:** `null_ids = 0`, `null_posting_dates = 0`, `null_accounts = 0`; `min_posting_date` = `2025-07-01` (FY2026 start); `max_posting_date` = `2027-05-01` (confirms why Phase 3 must filter `POSTINGDATE <= period_end_date`).

---

## Set 7 — Dev DB vs Stage DB Parity *(`IRIS_BANJOS_DEV_DB` vs `<STAGE_DB>`)*

**Why:** Confirms the Stage DB rollout loaded the exact same data and totals as Dev DB. *(Replace `<STAGE_DB>` with the real stage DB name.)*

```sql
SELECT 'DEV' AS env, COUNT(*) AS row_count, ROUND(SUM(DEBITAMOUNT), 2) AS debits, ROUND(SUM(CREDITAMOUNT), 2) AS credits
FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES
UNION ALL
SELECT 'STAGE', COUNT(*), ROUND(SUM(DEBITAMOUNT), 2), ROUND(SUM(CREDITAMOUNT), 2)
FROM <STAGE_DB>.RAW_D365.GENERAL_LEDGER_ENTRIES;
```

**Pass criteria:** `row_count`, `debits`, and `credits` match between `DEV` and `STAGE` (accounting for any new entries posted in BC between the two run times).

---

## Set 8 — Financial Reconciliation *(Snowflake GL vs Lead's BC Reports)*

**Why:** Gold-standard check — proves our raw GL math matches Business Central's own **`trialBalances`**, **`balanceSheets`**, and **`incomeStatements`** reports (shared separately by the lead).

```sql
-- Example: net balance by account up to a chosen period end date
SELECT
  gl.ACCOUNTNUMBER,
  a.DISPLAYNAME AS account_name,
  a.CATEGORY,
  ROUND(SUM(gl.DEBITAMOUNT), 2) AS total_debits,
  ROUND(SUM(gl.CREDITAMOUNT), 2) AS total_credits,
  ROUND(SUM(gl.DEBITAMOUNT - gl.CREDITAMOUNT), 2) AS net_balance
FROM RAW_D365.GENERAL_LEDGER_ENTRIES gl
JOIN RAW_D365.ACCOUNTS a
  ON gl.ACCOUNTNUMBER = a.NUMBER
WHERE gl.POSTINGDATE <= '2026-11-30'   -- replace with report period end date
GROUP BY 1, 2, 3
ORDER BY 1;
```

**Pass criteria:** Totals match the lead's Business Central report exports to the cent (confirm sign convention if credits/revenue/liabilities appear negative).
