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

### B. Store Identity — `ENTITY` Is **NOT** a Retail Store List (Verified in Snowflake)

> [!IMPORTANT]
> **Verified Finding (2026-12-28):** Querying `GENERAL_LEDGER_ENTRIES` showed only **10 distinct `ENTITY` values** covering **280,544 of 280,581 GL rows** (37 rows have no `ENTITY` tag). **`ENTITY` is a legal-entity / trust / property dimension — NOT a list of Banjo's retail stores.**

| `ENTITY_CODE` | `ENTITY_NAME` | `GL_ROW_COUNT` | `MIN_POSTING_DATE` | `MAX_POSTING_DATE` | Likely Type |
|---|---|---:|---|---|---|
| `BAPL` | Banjo's Australia | 122,172 | 2025-09-30 | 2027-03-01 | Corporate / Franchisor |
| `CORP` | Banjo's Corporation | 111,289 | 2025-07-01 | 2027-01-01 | Corporate |
| `BRIV` | Banjo's Riverside | 21,800 | 2025-09-30 | 2026-12-24 | Possible company-owned store (verify) |
| `MSFT` | M & S Saxby Family Trust | 19,553 | 2025-09-30 | 2027-05-01 | Family Trust |
| `BBSC` | Blackmans Bay Shopping Centre | 3,064 | 2025-09-30 | 2027-04-01 | Property / Centre or store (verify) |
| `BFIT` | BFIT Technology | 1,287 | 2025-09-30 | 2026-12-14 | Technology entity |
| `BAYF` | Bayfield Property Trust | 1,022 | 2025-09-30 | 2027-01-01 | Property Trust |
| `SFPL` | Saxby Family Pty Ltd | 179 | 2025-09-30 | 2026-12-15 | Holding / Family company |
| `BFIN` | Banjo's Finance | 143 | 2025-09-30 | 2026-12-15 | Finance entity |
| `BHUT` | Breadville Hobart Unit Trust | 35 | 2025-09-30 | 2026-09-30 | Unit Trust |

**Implication:**
- **Do NOT blindly map `ENTITY` into `xref_store` / `dim_store`.** Only `BRIV` (and possibly `BBSC`) might correspond to a retail store — confirm with Lead/Finance first.
- **Verified `DEPARTMENT` finding (2026-12-28):** `DEPARTMENT` + `PROJECT` have **53 distinct rows** total (`64.2%` `DEPARTMENT` / `35.8%` `PROJECT`). **`DEPARTMENT` actually holds a MIX of:**
  - **Real retail store names** (high GL volume): `CAMPBELL TOWN` (`27,415`), `SORELL` (`26,775`), `LAUNCESTON` (`26,697`), `HOBART` (`25,129`), `SALAMANCA` (`9,106`), etc.
  - **Corporate / head office cost centres:** `ADMINISTRATION` (`22,970`), `IT` (`13,714`), `MARKETING` (`12,045`), `PROCUREMENT` (`7,155`), `INCOME` (`6,992`), `DIRECTORS` (`6,548`), `OPERATIONS` (`6,340`)
  - **Properties / other businesses:** `GALLERIA` (`Salamanca Hotel`, `4,730`), `118 Liverpool St`, `216-220 New Town Rd, New Town Tas`
- **What this means for `xref_store.sql`:** We **can** map the **store subset of `DEPARTMENT`** (and `ENTITY = 'BRIV'` if confirmed) to `dim_store.retail_store_id` via `xref_store` — while leaving corporate departments and properties cleanly outside `dim_store` (unmatched / classified as corporate or property). Always run the `DIM_STORE` comparison query on `DEPARTMENT` (not `ENTITY`) to verify exact 1:1 matches!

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

---

## Plain-English Guide: What We Are Actually Planning to Do (Maximum Detail)

### The Big Picture in One Paragraph

Right now, your warehouse has two separate worlds:
1. **Operational systems** that tell you *what happened in the stores*: how many pies were sold (`BTIL POS`), what ingredients *should* cost (`recipe_app`), how many hours staff worked and what they were rostered/paid (`tanda`), how much was spent on ads (`google_ads`), and what maintenance/safety issues happened (`safety_culture`).
2. **Financial accounting** in **Dynamics 365 Business Central (Wiise)** that tells you *what actually hit the bank, invoices, payroll ledger, and financial statements* for **Saxby Group**.

Today, those two worlds don't talk to each other. Our plan is to:
1. **Clean and shape D365 GL data** so it produces trustworthy monthly Profit & Loss and Balance Sheet numbers automatically (replacing manual Excel exports/checks).
2. **Link each D365 store tag (`ENTITY`) to the same `retail_store_id`** that every other system already uses (`xref_store` → `dim_store`).
3. **Line up D365 actuals against every operational source** at the same store × fiscal month grain, so Finance and Ops can immediately spot where reality disagrees with the till, recipe sheet, or roster.
4. **Expand D365 beyond the General Ledger** (adding vendors, items, purchase invoices, sales invoices, and stock movements) so we don't just see *total* money spent — we see *who* we paid, *which ingredient* got more expensive, *which store* bought it, and *whether it was paid on time*.

---

### Real-World Example: Following One Store for One Month

Imagine **Blackmans Bay Shopping Centre** (`ENTITY = BBSC` in D365) for **March 2026** (which is `FY2026-P09` in Australia's July–June fiscal year):

| Question | Operational Source Says | D365 Says | What We Learn When We Join Them |
|---|---|---|---|
| **Did all till sales make it into the accounts?** | `fact_retail_transaction` (ex-GST `sub_total_exc_tax`) says the store sold **\$100,000**. | `fact_d365_pnl_month` (Income accounts, `BBSC`, `FY2026-P09`) says **\$97,200**. | **\$2,800 gap.** Usually explained by timing (March 31 Z-read posted April 1), UberEats/Stripe fees netted out before banking, rounding, or gift card redemptions. Now Finance sees it immediately instead of hunting in spreadsheets. |
| **Did GST match?** | `fact_retail_transaction.tax_amount` says **\$10,000** GST collected. | D365 GST Payable GL account shows **\$9,720**. | Confirms the same timing/netting gap and validates BAS preparation. |
| **Are food costs real or theoretical?** | `fact_ncogs` + `fact_finished_product_cost` say ingredients *should* have cost **\$28,000** based on recipes. | D365 GL COGS accounts show **\$32,500**. | **\$4,500 extra cost.** That is either waste/spoilage (`fact_wastages`), theft/portioning, an outdated recipe price in `dim_ingredient`, or a supplier charging more than expected. |
| **Why was COGS higher?** *(after adding `purchaseInvoices`)* | `dim_ingredient.cost_exc_tax` thinks butter is **\$6.00/kg**. | D365 `purchaseInvoices` lines show we actually paid **\$7.20/kg**. | Pinpoints the exact **vendor + item + invoice** causing the margin squeeze — so Purchasing can renegotiate or update recipe prices. |
| **Does payroll match Tanda?** | `fact_tanda_shift_pay_line.cost` says shifts cost **\$25,000**. | D365 GL Wages + Super accounts show **\$29,200**. | Explains the **\$4,200 gap**: superannuation, payroll tax, workers comp, annual leave accrual (`employee_entitlements`), or manual bonus adjustments not in Tanda shift lines. |
| **Did stock count match the books?** | `fact_stocktake_summary.total_stock_amount` says **\$18,000** of stock on the shelf. | D365 Balance Sheet Inventory asset account says **\$21,400**. | **\$3,400 stock write-down / missing invoices / unrecorded waste.** |
| **Did Google Ads actually earn profit?** | `fact_google_ads_store_daily` shows **\$1,500** ad spend and POS gross margin lift. | D365 GL shows **\$1,650** marketing expense (includes agency fee/GST/other campaigns) and full store **EBITDA** after rent, power, and wages. | Moves reporting from "ad clicks vs till sales" to **true store bottom-line profit**. |
| **Are manual Excel P&L/BS uploads right?** | `fact_profit_and_losses` & `fact_balance_sheet` (Excel files uploaded via BTIL) report one set of numbers. | `fact_d365_pnl_month` & `fact_d365_balance_sheet_period` come straight from the accounting system. | Automatically catches typos, stale Excel uploads, or missing months for Saxby Group stores. |

*(Numbers above are illustrative examples to show how the reconciliation works in practice.)*

---

### Stage-by-Stage Execution Plan (From Today to Full Cross-Source Analytics)

#### Stage 0 — Quick Reality Checks in Snowflake *(Before Writing dbt Models)*
- **What we do:** Run the 4 exploratory SQL queries above on `IRIS_BANJOS_DEV_DB.RAW_D365`.
- **Why:** We never guess column names, sign conventions, or store mappings.
- **What we specifically verify:**
  1. Exact column names and data types on all 5 raw tables.
  2. Exact values of `DIMENSIONSETLINES` (`ENTITY`, `DEPARTMENT`, `PROJECT`, `YEAR`) — how many `ENTITY` codes are real stores vs head office/corporate/property?
  3. Exact `ACCOUNTS` category strings and which account ranges are Sales vs Misc/Interest vs COGS vs Wages vs Assets/Liabilities/Equity.
  4. What the future-dated GL entries (`2026-12-29` → `2027-05-01`) actually represent (prepayments, depreciation, scheduled journals) and confirm `posting_date <= period_end_date` cleanly excludes them from current reports.

#### Stage 1 — Build the Core D365 Finance Marts *(Phase 3 dbt)*
- **What we build:**
  - **Stage (`stg_d365_*`):** Clean 1-to-1 views of the 5 raw tables (`companies`, `dimensions`, `accounts`, `accounting_periods`, `general_ledger_entries`), flagging `is_posting_account = true` so subtotal/header rows (`Begin-Total`) can **never** double-count money.
  - **Intermediate (`int_d365_*`):**
    - `int_d365_accounting_periods`: turns raw starting dates into clean `[period_start_date, period_end_date]` ranges with `fiscal_year` (`FY2026`, etc.) and `period_number` (`1`–`12`).
    - `int_d365_gl_dimension_lines`: unpacks the nested `DIMENSIONSETLINES` JSON array into 1 flat row per GL entry (`entity_code`, `entity_name`, `department_code`, `department_name`, `project_code`, `project_name`, `year_code`). Uses `valueDisplayName` directly — no waiting on the `dimensionValues` `403` permission fix.
    - `int_d365_gl_entries`: joins GL + unpacked dimensions + accounts + fiscal periods + company into one clean wide table, with `is_future_entry` flagged.
  - **Marts (`dim_d365_*` / `fact_d365_*`):**
    - `dim_d365_company` (1 row — Saxby Group)
    - `dim_d365_account` (903 rows — chart of accounts, plus `report_row` placeholder for Finance's mapping sheet)
    - `dim_d365_accounting_period` (96 rows — fiscal periods)
    - `dim_d365_dimension_value` (distinct `ENTITY` / `DEPARTMENT` / `PROJECT` codes + display names)
    - `fact_d365_gl_entry` (all 280,581 GL rows enriched with surrogate keys)
    - `fact_d365_pnl_month` (monthly P&L: `mtd_actual`, `ytd_actual`, with `NULL` placeholders ready for Budget, Prior Year, Variance, and `% of Sales`)
    - `fact_d365_balance_sheet_period` (cumulative Balance Sheet balance up to each `period_end_date`, never mixing in future-dated entries)
- **What this unlocks immediately:** Automated, auditable P&L and Balance Sheet actuals in Snowflake, cross-checked against the reconciliation files from the lead.

#### Stage 2 — Connect D365 Stores to the Rest of the Warehouse (`xref_store`)
- **What we do:** Add `'D365'` as a source in `models/intermediate/xref/xref_store.sql` matching `dim_d365_dimension_value` (`ENTITY` / `value_display_name`) to BTIL `retail_store_id`.
- **Why this matters:** Once an `ENTITY` code resolves to `retail_store_id` (and `dim_store.retail_store_key`), **every single D365 fact becomes joinable to POS, Tanda, `recipe_app`, Google Ads, SafetyCulture, and BTIL Excel P&L/BS** using the exact same key already used across the repo.
- **How we handle edge cases:**
  - Non-store entities (head office, corporate, property, intercompany) are tagged clearly and **not** forced into `dim_store`.
  - Low-confidence or ambiguous name matches automatically show up in `xref_store_unmatched` for human review instead of silently joining the wrong store.

#### Stage 3 — First Cross-Source Reconciliation Views (Using Only Today's 5 Tables!)
Even **without** adding a single new BC API endpoint, Stage 1 + Stage 2 immediately lets us build monthly store reconciliation views comparing:
1. **D365 P&L/BS vs BTIL Excel P&L/BS** (`fact_profit_and_losses`, `fact_balance_sheet`)
2. **D365 GL Revenue & GST vs BTIL POS** (`fact_retail_transaction`, `fact_end_of_day`)
3. **D365 GL COGS & Inventory vs `recipe_app`** (`fact_ncogs`, `fact_finished_product_cost`, `fact_stocktake_summary`, `fact_wastages`)
4. **D365 GL Wages & Leave vs `tanda`** (`fact_tanda_shift_pay_line`, `fact_tanda_leave_day`)
5. **D365 GL Marketing vs `google_ads`** (`fact_google_ads_store_daily`)

**Important limitation to remember at Stage 3:** GL only gives us the *summary dollar amount* per account/entity/month — it tells you **"COGS is \$4,500 higher than recipe cost"**, not **"which supplier raised the price of butter."** That's why Stage 4 exists.

#### Stage 4 — Add High-Value BC API `v2.0` Endpoints (Move From "What" to "Why")
Once Stage 1–3 are solid and trusted, add endpoints to `d365.yml` in small, focused steps:
1. **`master` reference tables** (small, fast, full refresh):
   - `vendors` → know *who* we paid.
   - `customers` → know *who* owes us money (wholesale/franchisees/B2B).
   - `items` & `unitsOfMeasure` → match BC stock items against `dim_ingredient.stock_code`.
   - `locations` → double-check physical stores/warehouses against `ENTITY`.
   - `bankAccounts` → track cash balances per bank account.
2. **`purchasing` group** (large, incremental on `lastModifiedDateTime`):
   - `purchaseInvoices` *(+ `$expand=purchaseInvoiceLines`)*, `purchaseCreditMemos`, `vendorPayments`.
   - **Why it's the #1 non-GL unlock:** Tells you exact **vendor × item × unit price × quantity × store** — answering *why* COGS drifted, catching duplicate/overdue invoices, and showing real R&M/utility/marketing vendor spend.
3. **`sales` group** (large, incremental on `lastModifiedDateTime`):
   - `salesInvoices` *(+ `$expand=salesInvoiceLines`)*, `salesCreditMemos`, `customerPayments`.
   - **Why it matters:** Covers non-till B2B/wholesale/franchisee royalty revenue, overdue AR ageing, and reconciliation against `fact_client_account_transaction`.
4. **`inventory` / `finance` (later, only if needed):**
   - `itemLedgerEntries` (every stock movement in/out/waste/adjustment) to compare against `fact_stocktake_summary` and `fact_wastages`.
   - `journals` / `journalLines` to explain manual accruals and future-dated 2027 entries.

#### Stage 5 — External Inputs Needed for the Final Executive P&L & Balance Sheet (Phase 4)
Three items live outside the standard BC API `v2.0` today and get plugged in once Finance provides them:
1. **5-digit account mapping (`report_row`)** from Banjo's Finance → rolls 903 accounts into the exact executive P&L and Balance Sheet rows (and defines which income accounts are "Sales" vs "Misc/Interest" for `% of Sales`).
2. **Budget source** (custom BC API, OData web service, or Finance CSV/Excel) → fills `mtd_budget`, `ytd_budget`, and `variance`.
3. **FY2025 prior-year history** (loaded into BC or bridged from historical BTIL/legacy reports) → fills `mtd_prior_year`, `ytd_prior_year`, and YoY comparisons.

---

### What We Are Deliberately *NOT* Doing Yet (Keeping Scope Safe)

- **Not turning on `schedules_dbt: true`** in `d365.yml` until dbt models actually depend on `RAW_D365` (so a D365 hiccup never blocks POS/Tanda/recipe/Ads pipelines).
- **Not adding 20 new BC API endpoints at once** — we prove the 5 ingested tables in Phase 3 first, verify which stores belong to Saxby Group, and then add `master` → `purchasing` → `sales` one group at a time.
- **Not guessing store matches, account mappings, or sign conventions** — every mapping rule gets verified against Snowflake data and Finance confirmation first.
- **Not replacing `fact_profit_and_losses` / `fact_balance_sheet` blindly** — until scope (Saxby Group company-owned stores vs franchisees) is confirmed, D365 facts live alongside them as `fact_d365_*`.
- **Not trying to force `Budget` through standard BC `v2.0`** — it isn't exposed there, so we keep clean `NULL` placeholder columns ready until the business chooses a budget source.

