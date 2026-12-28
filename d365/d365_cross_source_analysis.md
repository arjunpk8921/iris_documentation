# D365 Business Central (Wiise) — Cross-Source Analysis & API Expansion Plan

A repo-grounded analysis of how the new **Dynamics 365 Business Central (Wiise)** data source (`IRIS_BANJOS_DEV_DB.RAW_D365`) relates to existing sources and mart tables in `iris-airflow/iris_dbt_dags/dbt-stag/`, which additional BC API `v2.0` entity sets add the most value beyond the initial P&L and Balance Sheet reports, and the key grain/join-key challenges to resolve.

For ingestion details, see [d365_overview.md](./d365_overview.md).  
For the phased build plan and Phase 3 dbt blueprint, see [d365_development_plan.md](./d365_development_plan.md).

---

## Current D365 State (Phase 1 & 2 Complete)

Ingested into `IRIS_BANJOS_DEV_DB.RAW_D365` (config: `iris_ingestion_dags/config/tenants/banjos/source/d365.yml`):

| Table | Rows | Sync Mode | Notes |
|---|---|---|---|
| `COMPANIES` | `1` | Full refresh (`overwrite`) | Saxby Group |
| `DIMENSIONS` | `4` | Full refresh (`overwrite`) | `DEPARTMENT`, `ENTITY`, `PROJECT`, `YEAR` |
| `ACCOUNTS` | `903` | Full refresh (`overwrite`) | 5-digit codes, categories, `Posting` vs `Begin-Total` |
| `ACCOUNTING_PERIODS` | `96` | Full refresh (`overwrite`) | Fiscal month boundaries |
| `GENERAL_LEDGER_ENTRIES` | `280,581` | Incremental (`append_dedup` by `id`) | `$expand=dimensionSetLines` backfilled; includes `valueDisplayName` (bypasses `dimensionValues` `403`) |

**Key data notes:**
- `MIN(POSTINGDATE) = 2025-07-01` — FY2026 onward only (no FY2025 prior-year GL data in BC yet).
- `MAX(POSTINGDATE) = 2027-05-01` — future-dated entries exist; always filter `posting_date <= period_end_date`.
- `Budget` is not among the ~150 standard BC API `v2.0` entity sets.
- Old Dec 1 prototype tables (`ACCOUNTS`, `CUSTOMERS`, `VENDORS`, `SALES_INVOICES`, `PURCHASE_INVOICES`, 1 row each) remain untouched in `RAW_D365`.

**Planned Phase 3 dbt marts:**
- Dimensions: `dim_d365_company`, `dim_d365_account`, `dim_d365_accounting_period`, `dim_d365_dimension_value`
- Facts: `fact_d365_gl_entry`, `fact_d365_pnl_month`, `fact_d365_balance_sheet_period`

---

## Architecture Overview

```mermaid
flowchart LR
    subgraph D365["D365 Business Central (RAW_D365)"]
        GL["GENERAL_LEDGER_ENTRIES + DIMENSIONSETLINES"]
        ACC["ACCOUNTS / ACCOUNTING_PERIODS"]
        NEW["Future v2.0: vendors, items, purchaseInvoices, salesInvoices, itemLedgerEntries"]
    end

    subgraph XREF["Identity Layer"]
        XS["xref_store (+ D365 ENTITY)"]
        DD["dim_date (AU Jul-Jun FY)"]
    end

    subgraph MARTS["Existing Operational Marts"]
        FIN["BTIL P&L / BS (Excel): fact_profit_and_losses, fact_balance_sheet"]
        POS["BTIL POS: fact_retail_transaction, fact_end_of_day, fact_client_account_transaction"]
        COST["recipe_app: fact_ncogs, fact_finished_product_cost, dim_ingredient, fact_stocktake_summary"]
        LAB["tanda: fact_tanda_shift_pay_line, fact_tanda_leave_day"]
        MKT["google_ads: fact_google_ads_store_daily"]
        OPS["safety_culture: fact_safety_culture_store_day / issue / action"]
    end

    GL --> XS
    ACC --> DD
    XS --> FIN
    XS --> POS
    XS --> COST
    XS --> LAB
    XS --> MKT
    XS --> OPS
    NEW -. "cost / AR / AP / stock" .-> COST
    NEW -. "AR / wholesale" .-> POS
```

---

## 1. Where D365 Connects to & Enriches Existing Marts

### A. Existing Finance / Franchisee P&L & Balance Sheet (`raw_btil`) — Direct Benchmark
The repo already contains **Excel-uploaded** P&L and Balance Sheet facts from BTIL:
- `models/marts/facts/fact_pl_bs_accounts.sql` — submission metadata (`excel_file`, `store_id`, `month`, `year`, `date`, `status`)
- `models/marts/facts/fact_profit_and_losses.sql` — wraps `stg_btil_profit_and_losses`
- `models/marts/facts/fact_balance_sheet.sql` — includes `cash`, `stock`, `debtors`, `creditors`, `gst_payable_net`, `employee_entitlements`, `loans_from_nab`, `retained_earnings`, `current_year_earnings`, `store_id`, `period_date`, `period_year`, `period_month`, `submission_status`

**Cross-source value:**
- For Saxby Group / company-owned stores, `fact_d365_pnl_month` and `fact_d365_balance_sheet_period` can **validate, replace, or sit alongside** the manual Excel submissions in `fact_profit_and_losses` and `fact_balance_sheet`.
- Mapping 5-digit `account_number` values to the same report lines enables automated reconciliation of `cash`, `stock`, `debtors`, `creditors`, `gst_payable_net`, and `employee_entitlements`.

### B. Store Identity — Extending `xref_store.sql`
`models/intermediate/xref/xref_store.sql` already maps `TANDA`, `RECIPE_APP`, `GOOGLE_ADS`, `SUMMIT`, and `SAFETY_CULTURE` to BTIL `retail_store_id` using normalized names, confidence scores, and `xref_store_unmatched` monitoring.

**Recommended pattern:**
- Add a `'D365'` branch in `xref_store` reading `dim_d365_dimension_value` where `dimension_code = 'ENTITY'`, matching `value_display_name` (e.g. `"Blackmans Bay Shopping Centre"`) via the existing `normalize_store_match_name` macro and `match_confidence` tiers.
- This plugs D365 directly into `models/marts/dimensions/dim_store.sql` consistently with every other source.
- Non-retail entities (head office, corporate, property, intercompany) should stay outside `dim_store` rather than forcing artificial matches.

### C. Retail Sales & End-of-Day Reconciliation (`BTIL POS`)
Relevant existing tables:
- `models/marts/facts/fact_retail_transaction.sql` (`retail_store_id`, `sub_total_exc_tax`, `tax_amount`, `discount_amount`, `total_net_amount`, `grand_total_amount`, `rounding_amount`, `delivery_fee`, `surcharge_amount`, `stripe_fee`, `web_order_fee`, `third_party_merchant_tip_amount`)
- `models/marts/facts/fact_end_of_day.sql` (daily Z-read / store close totals)
- `models/marts/facts/fact_payment_line_item.sql` (tender mix)
- `models/marts/facts/fact_client_account_transaction.sql` (`client_account_id`, `transaction_amount`, `settlement_date`, `running_balance`)
- `models/marts/facts/fact_gift_card_sales.sql`, `fact_gift_card_transactions.sql`, `fact_loyalty_card_balance_month.sql`

**Cross-source value:**
- Reconcile **POS net sales vs GL Revenue** (ex-GST) by store and fiscal month.
- Reconcile **POS GST collected vs GL GST Payable**.
- Reconcile **Stripe / web order / delivery fees vs GL merchant & delivery expenses**.
- Reconcile **client account & gift card balances vs GL AR / liability accounts**.

### D. COGS, Recipe Costing & Inventory (`recipe_app` + BTIL)
Relevant existing tables:
- `models/marts/facts/fact_ncogs.sql` (theoretical/notional COGS by `retail_store_id`, `product_id`, `activity_date`)
- `models/marts/facts/fact_finished_product_cost.sql` (`ingredient_cost_per_batch`, `ingredient_cost_per_item`, `overhead_cost`, `overhead_costs`, `margin_per_item_exc_gst`, `costing_start_date`, `costing_end_date`)
- `models/marts/dimensions/dim_ingredient.sql` (`stock_code`, `cost_exc_tax`, `cost_inc_tax`, `buying_unit`, `stock_unit`)
- `models/marts/facts/fact_stocktake_summary.sql` (`total_stock_amount`, `submission_date`, `retail_store_id`) and `fact_stocktake_item.sql`
- `models/marts/facts/fact_wastages.sql`, `fact_wastage_items.sql`, `fact_recipe_app_wastages.sql`

**Cross-source value:**
- **Theoretical vs Actual COGS** (`fact_ncogs` + `fact_finished_product_cost` vs D365 GL COGS accounts).
- **Stocktake vs GL Inventory Asset** (`fact_stocktake_summary.total_stock_amount` vs D365 stock account).
- **Supplier price drift** (once BC `purchaseInvoices` + lines are loaded): compare actual invoiced ingredient unit prices against `dim_ingredient.cost_exc_tax`.

### E. Labour (`tanda`)
Relevant existing tables:
- `models/marts/facts/fact_tanda_shift_pay_line.sql` (`cost`, `paid_work_hours`, `pay_category`, `department_id`, `location_id`, `retail_store_id`, `line_date`, `pay_period_start`)
- `models/marts/facts/fact_tanda_shift.sql`, `fact_tanda_leave_day.sql`, `fact_tanda_roster_variance_daily.sql`

**Cross-source value:**
- Reconcile **Tanda operational wage cost vs GL Wages / Super / On-costs** by store and fiscal month.
- Track payroll accruals and leave provision movements against `fact_balance_sheet.employee_entitlements` and D365 liability accounts.

### F. Marketing & Operations (`google_ads`, `safety_culture`)
Relevant existing tables:
- `models/marts/facts/fact_google_ads_store_daily.sql` and `models/marts/reports/rpt_google_ads_store_revenue_lift.sql`
- `models/marts/facts/fact_safety_culture_store_day.sql`, `fact_safety_culture_issue.sql`, `fact_safety_culture_action.sql`

**Cross-source value:**
- Compare **Google Ads `spend_amount` vs GL Marketing Expense**, and extend store marketing scorecards from gross margin to **store-level EBITDA / P&L contribution**.
- Correlate **equipment / R&M GL spend** (or purchasing invoices) against recurring SafetyCulture issues and corrective actions per store.

---

## 2. High-Value BC API `v2.0` Entity Sets to Consider Next

All standard endpoints plug into `iris_ingestion_dags/config/tenants/banjos/source/d365.yml` with YAML-only changes (small full-refresh tables under `master`; large incremental tables under new domain groups so each group runs in its own parallel Airbyte connection/TaskGroup).

| Domain | Suggested BC API `v2.0` Entity Sets | Suggested Group / Mode | Cross-Source Value Unlocked |
|---|---|---|---|
| **Master** | `vendors`, `customers`, `items`, `itemCategories`, `locations`, `employees`, `paymentTerms`, `paymentMethods`, `taxGroups`, `unitsOfMeasure` | `master` (full refresh / `overwrite`) | Canonical vendor/customer/item master; `items` + `unitsOfMeasure` enables matching against `dim_ingredient.stock_code`; `locations` helps validate `ENTITY` → store; `customers` maps to `dim_franchisees` / `dim_client_account`. |
| **Purchasing (AP)** | `purchaseInvoices` *(+ `$expand=purchaseInvoiceLines`)*, `purchaseCreditMemos`, `purchaseOrders`, `vendorPayments` | `purchasing` (incremental on `lastModifiedDateTime`) | **Highest-value non-GL unlock.** Actual supplier spend & unit cost vs `dim_ingredient.cost_exc_tax` and `fact_ncogs`; price-variance tracking; vendor concentration; AP ageing; R&M/utility/marketing invoice drill-down. |
| **Sales (AR)** | `salesInvoices` *(+ `$expand=salesInvoiceLines`)*, `salesCreditMemos`, `salesOrders`, `customerPayments` | `sales` (incremental on `lastModifiedDateTime`) | Franchisee royalties, wholesale/commissary billing, B2B catering; reconcile against `fact_client_account_transaction` and `fact_retail_transaction`; AR ageing & DSO. |
| **Inventory** | `itemLedgerEntries` *(high volume)* | `inventory` (incremental on `lastModifiedDateTime`) | Actual inventory movements (purchases, adjustments, transfers, waste) vs `fact_stocktake_summary`, `fact_wastages`, and `fact_ncogs`. |
| **Banking / Journals / AR Health** | `bankAccounts`, `generalLedgerSetup`, `journals` / `journalLines`, `customerFinancialDetails` | `master` or `finance` | Bank cash position by account; `journals` explains manual accrual/prepayment batches (including future-dated 2027 entries); `customerFinancialDetails` exposes overdue AR directly from BC. |

> **Check first:** Verify each endpoint exists and is permitted in this tenant's `api/v2.0/$metadata` before adding it (some entities like `dimensionValues` return `403`, and Wiise-specific objects may require custom API pages).

---

## 3. Key Grain, Join-Key & Reconciliation Challenges

1. **Store mapping (`ENTITY` → `retail_store_id`)**
   - D365 `ENTITY` codes (e.g. `BBSC`) have no foreign key to BTIL's numeric `retail_store_id`.
   - Use `value_display_name` from `DIMENSIONSETLINES` inside `xref_store` rather than hardcoding codes.
   - Classify non-store entities (`head office`, `corporate`, `property`, `intercompany`) explicitly, and verify whether every retail `ENTITY` maps 1:1 to a single `dim_store` row.

2. **Fiscal vs calendar dates**
   - `models/marts/dimensions/dim_date.sql` **already uses an Australian July–June fiscal year** (`dateadd(month, 6, full_date)` → `fiscal_year`, `fiscal_period`, `fiscal_period_label`, `fiscal_quarter`).
   - `fact_d365_pnl_month` is **monthly fiscal grain**, while POS, Tanda, and Google Ads facts are **daily local-date grain** — always roll daily operational facts up to fiscal month before joining.
   - Always apply `posting_date <= period_end_date` so future-dated GL entries (up to `2027-05-01`) never leak into earlier months or Balance Sheet snapshots.

3. **Prior-year coverage gap**
   - `MIN(POSTINGDATE) = 2025-07-01` (FY2026 only). Cross-source YoY comparisons involving D365 GL will lack FY2025 until history is loaded into BC or bridged from `fact_profit_and_losses` / `fact_balance_sheet`.

4. **POS vs GL reconciliation noise (expected differences)**
   - **Tax basis:** GL income is ex-GST; `fact_retail_transaction` contains both `sub_total_exc_tax` and `grand_total_amount`.
   - **Timing:** POS uses `end_datetime_local`; GL uses `posting_date` (which may be batched daily/weekly or adjusted in a later period).
   - **Netted postings:** Delivery platforms, Stripe fees, rounding, and gift card liability movements may be posted **net** to clearing/bank accounts in GL rather than gross sales + separate fee expense.
   - **Sign convention & subtotals:** `Income`/`Liabilities`/`Equity` are typically credit-negative in GL; always filter `is_posting_account = true` (exclude `Begin-Total` heading rows).

5. **Ingredient / item key mismatch**
   - `dim_ingredient.stock_code` (free text) vs BC `items.number`. Check overlap before assuming a direct join for recipe-vs-invoice costing.

6. **Multi-company / franchisee scope**
   - `COMPANIES` currently has **1 row (Saxby Group)**. Confirm whether D365 covers company-owned stores only or all franchisees before comparing D365 totals against `dim_store` network totals.

---

## 4. Recommended Snowflake Exploratory Checks (Next Step)

Run these against `IRIS_BANJOS_DEV_DB.RAW_D365` to confirm actual data shapes before starting Phase 3 dbt models:

### 1. Distinct `ENTITY`, `DEPARTMENT`, `PROJECT`, `YEAR` values
```sql
SELECT
  d.value:code::string AS dimension_code,
  d.value:valueCode::string AS value_code,
  d.value:valueDisplayName::string AS value_display_name,
  COUNT(*) AS gl_row_count
FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES g,
     LATERAL FLATTEN(input => g.DIMENSIONSETLINES) d
GROUP BY 1, 2, 3
ORDER BY 1, 4 DESC;
```

### 2. Chart of Accounts categories, types & sign check
```sql
SELECT
  CATEGORY,
  ACCOUNT_TYPE,
  COUNT(*) AS account_count
FROM IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTS
GROUP BY 1, 2
ORDER BY 1, 2;
```
*(Adjust column casing based on `DESCRIBE TABLE IRIS_BANJOS_DEV_DB.RAW_D365.ACCOUNTS`.)*

### 3. GL posting volume by month (especially future-dated `2027` rows)
```sql
SELECT
  DATE_TRUNC('month', POSTINGDATE) AS posting_month,
  COUNT(*) AS row_count,
  SUM(DEBITAMOUNT) AS total_debit,
  SUM(CREDITAMOUNT) AS total_credit
FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES
GROUP BY 1
ORDER BY 1;
```

### 4. Compare D365 `ENTITY` names vs `dim_store`
```sql
-- Check which D365 ENTITY display names match active Banjo's stores
-- and which represent corporate / head office / non-retail entities.
SELECT DISTINCT
  d.value:valueCode::string AS entity_code,
  d.value:valueDisplayName::string AS entity_name
FROM IRIS_BANJOS_DEV_DB.RAW_D365.GENERAL_LEDGER_ENTRIES g,
     LATERAL FLATTEN(input => g.DIMENSIONSETLINES) d
WHERE d.value:code::string = 'ENTITY'
ORDER BY 1;
```

---

## Suggested Priority Order

1. **Phase 3 (current):** Finish exploratory SQL above and build `stg_d365_*`, `int_d365_*`, `dim_d365_*`, `fact_d365_gl_entry`, `fact_d365_pnl_month`, `fact_d365_balance_sheet_period`.
2. **Add `'D365'` to `xref_store.sql`:** Connect `ENTITY` → `retail_store_id` cleanly using existing repo identity resolution.
3. **Add `master` endpoints:** `vendors`, `customers`, `items`, `locations`, `unitsOfMeasure`, `bankAccounts`.
4. **Add `purchasing` group:** `purchaseInvoices` (with `$expand=purchaseInvoiceLines`), `purchaseCreditMemos`, `vendorPayments` — unlocks recipe vs actual cost & AP analytics.
5. **Add `sales` group:** `salesInvoices` (with `$expand=salesInvoiceLines`), `customerPayments` — unlocks wholesale/franchisee AR analytics.
