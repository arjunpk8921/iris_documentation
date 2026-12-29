# D365 Business Central (Wiise) — Endpoint Selection Plan & Shortlist

This document shows, in **plain English and full detail**:
1. **How we filtered** `652` API endpoints + `172` Web Services down to **only the ~29 endpoints we actually need** (`5` already live + `24` planned/optional).
2. **All endpoint groups available** from this Business Central source (and what each group is).
3. **Every endpoint we plan to use**, with its **exact API path**, **sync mode**, **plain-English purpose**, and **what other tables it joins to** (both inside D365 and in Banjo's existing Snowflake marts).
4. **A clean ER Diagram** containing **only the endpoints we actually use** (plus where they connect to existing Banjo's tables).

For raw discovery details, see [d365_bc_discovery_findings.md](./d365_bc_discovery_findings.md).  
For the full multi-domain ER map, see [d365_bc_er_diagram.md](./d365_bc_er_diagram.md).  
For open questions for Lead/Finance, see [d365_clarifications_tracker.md](./d365_clarifications_tracker.md).

---

## Part 1 — The Exact Filtering Funnel (How 824 Items Became ~29 Endpoints)

We started with **824 total items** exported from Business Central Production (`Saxby Group`):
- **652** API endpoints (`API Overview`)
- **172** Web Services (`ODataV4` / `SOAP`)

Here is the **exact step-by-step filter** we used to shrink that huge list down to only what matters:

| Step | Rule Applied (Plain English) | Removed | Remaining |
|---|---|---:|---:|
| **Start** | All `API Overview` (`652`) + all `Web Services` (`172`) | — | **824** |
| **Filter 1 — Drop Codeunits** | Codeunits are *buttons/actions* (like "send email" or "check license"), **not** data tables. | −16 | **808** |
| **Filter 2 — Drop Web Service duplicates** | Most `ODataV4` Web Services (`*_Excel`, `ExcelTemplate*`, `Power_BI_*`, `CS_*`, `workflow*`) are older copies of tables we already get cleanly via REST APIs. *(We only keep `CS_DimensionValues` & `G_LBudgetEntries` in mind as emergency backups if the REST API fails.)* | −156 | **652** |
| **Filter 3 — Drop old API versions (`v1.0` / `beta` duplicates)** | Microsoft keeps older `v1.0` (44) and `beta` (2) copies alongside `v2.0`. Always use `v2.0`. | −46 | **606** |
| **Filter 4 — Drop unused / admin / setup modules** | Skip modules Banjo's finance analytics does not need right now: `expense/beta` (54), `automation/*` (26), `subsBilling` (16), `sustainability` (9), `cloudMigration` (6), `edocument` (5), `reportInbox` (4), `kbiz` (4), `runtime` (3), `admin`/`dataverse`/`powerbi` (3), plus `automate` (2 — duplicates `v2.0` invoices). | −132 | **474** |
| **Filter 5 — Park workflow / approval / intercompany apps for later** | `continia/one` (55 — Document Capture approvals), `signupSoftwareAB/*` ExFlow (32 — invoice approval cycle times), `microsoft/intercompany` (18), `microsoft/reportsFinance/beta` (15). Useful *only* if Finance later asks for approval-speed or intercompany workflow metrics. | −120 | **354** |
| **Filter 6 — Remove duplicate publisher copies** | `microsoft/analytics/v1.0`, `wiise/powerBI/v1.0`, `wiise/wiiseAPI/v1.1`, `binarystream/bssiMem`, and `binarystream/bssiICBridge` expose **second, third, and fourth copies** of `accounts`, `vendors`, `customers`, `items`, `generalLedgerEntries`, `purchaseInvoices`, etc. Keep **one canonical publisher per table** (prefer `v2.0` first; use `microsoft/analytics/v1.0`, `wiise/powerBI/v1.0`, or `bssiMem` *only* for tables that don't exist in `v2.0`). | −~235 | **~119** |
| **Filter 7 — Drop niche operational / archive / draft tables** | Skip manufacturing routing, assembly orders, warehouse bins/picks, quotes, blanket orders, and archived versions (`salesQuoteArchives`, `purchaseOrderArchives`, `pictures`, `attachments`, etc.) unless Finance specifically asks. | −~90 | **~29** |

**Final result:**
- **5 endpoints** → **Already LIVE** in `IRIS_BANJOS_DEV_DB.RAW_D365`
- **~24 endpoints** → **Shortlist** to test (`?$top=1`) and add in clean phases (`master` → `purchasing` → `sales` → `inventory` → `finance`)

> **Do we need to call all 652 endpoints?** **No!** We only run **1 `$metadata` call per API publisher** (to inspect column names) and **`?$top=1`** on the **~24 shortlisted endpoints** below.

---

## Part 2 — Complete Map of ALL Endpoint Groups Available From This Source

Every single row of `API Overview` (`652` endpoints) belongs to one of these groups:

| Publisher / API Path | Count | Plain-English Meaning | Decision |
|---|---:|---|---|
| **Standard `v2.0`** | **144** | Official Microsoft ERP tables (GL, accounts, vendors, customers, items, invoices, orders, bank accounts, fixed assets, locations, item ledger). | **USE (Primary source)** |
| **`microsoft/analytics/v1.0`** | **105** | Microsoft Power BI analytics queries — includes tables **missing from `v2.0`** like `vendorLedgerEntries`, `customerLedgerEntries`, `itemValueEntries`, `generalLedgerBudgetEntries`. | **USE (Selectively)** |
| **`wiise/powerBI/v1.0`** | **29** | Wiise BI queries — notably exposes `bankAccountLedgerEntries` and `glBudgetEntries`. | **USE (Selectively)** |
| **`binarystream/bssiMem/v1.0`** | **25** | Multi-Entity Management (MEM) — explains why 10 legal entities share `Saxby Group`; gives `bssiMEMEntitySetup` & `bssiDimensionValues`. | **USE (Selectively)** |
| **`wiise/wiiseAPI/v1.1`** | **16** | Wiise helper APIs (duplicates most of `v2.0`, has `powerBiDimensionValues` & `powerBiBudgetEntries`). | **BACKUP only** |
| **`continia/one/v1.0`** | **55** | Continia Document Capture / Expense Management / Approvals (has `dimensionValues` backup). | **LATER / BACKUP** |
| **`signupSoftwareAB/*` (ExFlow)** | **32** | ExFlow AP automation (invoice approval speed, PO qty diffs, audit log). | **LATER** (if AP workflow needed) |
| **`binarystream/bssiICBridge/v1.0`** | **35** | Intercompany bridge setup & sync queries. | **SKIP** (duplicates) |
| **`microsoft/reportsFinance/beta`** | **15** | Beta finance reporting APIs (has `dimensionValues` backup). | **BACKUP only** |
| **`microsoft/intercompany/v1.0`** | **18** | Standard intercompany inbox/setup. | **LATER** |
| **Standard `v1.0` & `beta`** | **46** | Older versions of `v2.0`. | **SKIP** |
| **`microsoft/expense/beta`** | **54** | Expense reports & travel policies. | **SKIP** |
| **`microsoft/automation/*`** | **26** | Users, permissions, extensions, config packages. | **SKIP** |
| **`microsoft/subsBilling/v1.0`** | **16** | Subscription billing contracts & deferrals. | **SKIP** |
| **`microsoft/sustainability/v1.0`** | **9** | Carbon / ESG tracking. | **SKIP** |
| **`microsoft/cloudMigration/v1.0`** | **6** | Cloud migration metadata. | **SKIP** |
| **`microsoft/edocument/v1.0`** | **5** | E-invoicing payloads. | **SKIP** |
| **`wiise/kbiz/v1.0`** | **4** | Internal Wiise bank feed / Azure setup. | **SKIP** |
| **`microsoft/reportInbox/v1.0`** | **4** | Saved report files. | **SKIP** |
| **`microsoft/runtime/beta`** | **3** | Webhook / route diagnostics. | **SKIP** |
| **`microsoft/automate/v1.0`** | **2** | Duplicate posted invoice pages. | **SKIP** |
| **`admin` / `dataverse` / `powerbi`** | **3** | Misc metadata. | **SKIP** |
| **Total** | **652** | | |

---

## Part 3 — Exact Endpoint Shortlist (What We Add, Why, and What It Joins To)

> **How sync modes work in `d365.yml`:**
> - **Full refresh (`overwrite`)** → small reference/master tables (fast, put under `master` group).
> - **Incremental (`append_dedup`)** → large transaction tables with a `cursor` (put under domain groups like `gl`, `purchasing`, `sales`, `inventory`, `finance`).

### Group 0 — Already LIVE (`RAW_D365`, Phase 1 & 2 Complete)

| # | Endpoint | API Path | Sync Mode | Exact Purpose | Joins To |
|---:|---|---|---|---|---|
| 1 | `companies` | `v2.0` | Full refresh | Master legal company row (`1` row: `Saxby Group`). | All D365 tables (`company_id`) |
| 2 | `dimensions` | `v2.0` | Full refresh | Lists the 4 reporting tag types (`DEPARTMENT`, `ENTITY`, `PROJECT`, `YEAR`). | `dimensionValues`, `GENERAL_LEDGER_ENTRIES.dimensionSetLines` |
| 3 | `accounts` | `v2.0` | Full refresh | Chart of Accounts (`903` rows, 5-digit codes, categories, `Posting` vs `Begin-Total`). | `generalLedgerEntries`, `glBudgetEntries`, `purchaseInvoiceLines`, `salesInvoiceLines` |
| 4 | `accountingPeriods` | `v2.0` | Full refresh | Fiscal month/year boundaries (`96` rows, AU Jul–Jun). | `generalLedgerEntries` (`postingDate`), `dim_date` |
| 5 | `generalLedgerEntries` *(+ `$expand=dimensionSetLines`)* | `v2.0` | Incremental (`lastModifiedDateTime`) | Every accounting debit/credit (`280,581` rows) with embedded `ENTITY`, `DEPARTMENT`, `PROJECT`, `YEAR` + `valueDisplayName`. Powers **P&L** and **Balance Sheet**. | `accounts`, `accountingPeriods`, `companies`, `fact_profit_and_losses`, `fact_balance_sheet`, `fact_retail_transaction`, `fact_tanda_shift_pay_line`, `fact_ncogs` |

---

### Group 1 — `master` (Small Reference Tables — Add First After Phase 3)

| # | Endpoint | API Path | Sync Mode | Exact Purpose (Plain English) | Joins To (D365 + Banjo's Marts) |
|---:|---|---|---|---|---|
| 6 | `bssiMEMEntitySetup` | `binarystream/bssiMem/v1.0` | Full refresh | Official master list of the **10 Binary Stream MEM legal entities** (`BAPL`, `CORP`, `BRIV`, `MSFT`, `BBSC`, `BFIT`, `BAYF`, `SFPL`, `BFIN`, `BHUT`). | `GENERAL_LEDGER_ENTRIES` (`entity_code`), `dimensionValues` |
| 7 | `dimensionValues` *(gated on `403`)* | `v2.0` *(backups: `bssiMem`, `wiiseAPI`, `reportsFinance`, `continia`, `CS_DimensionValues`)* | Full refresh | Complete master list of all `ENTITY`, `DEPARTMENT`, `PROJECT`, `YEAR` codes & names — including unused/newly added codes with zero GL rows yet. | `dimensions`, `GENERAL_LEDGER_ENTRIES`, `xref_store` *(store subset of `DEPARTMENT`)* |
| 8 | `vendors` | `v2.0` | Full refresh | Supplier master (names, ABN/tax no., payment terms). Tells us *who* we paid. | `purchaseOrders`, `purchaseInvoices`, `purchaseCreditMemos`, `vendorPayments`, `vendorLedgerEntries` |
| 9 | `customers` | `v2.0` | Full refresh | Customer master (franchisees, wholesale, B2B, property tenants). Tells us *who* owes us money. | `salesOrders`, `salesInvoices`, `salesCreditMemos`, `customerPayments`, `customerLedgerEntries`, `dim_franchisees`, `dim_client_account` |
| 10 | `items` | `v2.0` | Full refresh | Stock/ingredient/product master (`number`, name, unit cost, inventory). | `itemCategories`, `unitsOfMeasure`, `purchaseInvoiceLines`, `salesInvoiceLines`, `itemLedgerEntries`, `dim_ingredient` *(check `stock_code` overlap!)* |
| 11 | `itemCategories` | `v2.0` | Full refresh | Groups items into clean categories (ingredients, packaging, resale, etc.). | `items` |
| 12 | `unitsOfMeasure` | `v2.0` | Full refresh | Unit definitions (kg, box, carton, each) so unit prices compare apples-to-apples. | `items`, `dim_ingredient` (`buying_unit`, `stock_unit`) |
| 13 | `locations` | `v2.0` | Full refresh | Physical warehouses / store locations configured inside BC. Helps double-check `DEPARTMENT` store codes. | `itemLedgerEntries`, `dim_store` *(verify overlap)* |
| 14 | `bankAccounts` | `v2.0` | Full refresh | List of Saxby Group bank accounts (currency, code, name). | `bankAccountLedgerEntries` |
| 15 | `fixedAssets` | `v2.0` | Full refresh | Equipment, ovens, vehicles, property fitouts owned by Saxby Group. | `generalLedgerEntries` (depreciation), `fact_safety_culture_issue` *(optional R&M analysis)* |

---

### Group 2 — `purchasing` (Accounts Payable — **#1 Highest-Value Non-GL Unlock**)

| # | Endpoint | API Path | Sync Mode | Exact Purpose (Plain English) | Joins To (D365 + Banjo's Marts) |
|---:|---|---|---|---|---|
| 16 | `purchaseInvoices` *(+ `$expand=purchaseInvoiceLines`)* | `v2.0` | Incremental (`lastModifiedDateTime`) | Every supplier bill header **and line item**: exact vendor, item, quantity, **actual unit price**, tax, due date. Answers **why** COGS moved (e.g. flour went up \$2/bag). | `vendors`, `items`, `accounts`, `dim_ingredient.cost_exc_tax`, `fact_ncogs`, `fact_finished_product_cost` |
| 17 | `purchaseCreditMemos` *(+ `$expand=purchaseCreditMemoLines`)* | `v2.0` | Incremental (`lastModifiedDateTime`) | Supplier refunds / returns / price corrections so net spend isn't overstated. | `vendors`, `items`, `accounts`, `purchaseInvoices` |
| 18 | `purchaseOrders` *(+ `$expand=purchaseOrderLines`)* | `v2.0` | Incremental (`lastModifiedDateTime`) | Open/ordered supplier commitments before an invoice arrives (upcoming cash need & PO-vs-invoice check). | `vendors`, `items`, `purchaseInvoices` |
| 19 | `vendorPayments` | `v2.0` | Incremental (`lastModifiedDateTime`) | Actual outgoing payments made to suppliers. | `vendors`, `vendorLedgerEntries` |
| 20 | `vendorLedgerEntries` | `microsoft/analytics/v1.0` | Incremental / Full *(verify cursor)* | **Accounts Payable (AP) sub-ledger**: what bills are still unpaid (`open`), `dueDate`, `remainingAmountLCY`. Powers AP ageing & DPO. | `vendors`, `purchaseInvoices`, `vendorPayments`, `generalLedgerEntries` |

---

### Group 3 — `sales` (Accounts Receivable — Wholesale, Franchisees, Rent)

| # | Endpoint | API Path | Sync Mode | Exact Purpose (Plain English) | Joins To (D365 + Banjo's Marts) |
|---:|---|---|---|---|---|
| 21 | `salesInvoices` *(+ `$expand=salesInvoiceLines`)* | `v2.0` | Incremental (`lastModifiedDateTime`) | Every non-till invoice (franchisee royalties, B2B/catering, property rent, wholesale). | `customers`, `items`, `accounts`, `fact_client_account_transaction`, `fact_retail_transaction` *(reconciliation)* |
| 22 | `salesCreditMemos` *(+ `$expand=salesCreditMemoLines`)* | `v2.0` | Incremental (`lastModifiedDateTime`) | Customer refunds / credit adjustments so invoiced revenue is accurate net. | `customers`, `items`, `accounts`, `salesInvoices` |
| 23 | `salesOrders` *(+ `$expand=salesOrderLines`)* | `v2.0` | Incremental (`lastModifiedDateTime`) | Open customer orders not yet invoiced. | `customers`, `items`, `salesInvoices` |
| 24 | `customerPayments` | `v2.0` | Incremental (`lastModifiedDateTime`) | Actual incoming payments received from customers/franchisees. | `customers`, `customerLedgerEntries` |
| 25 | `customerLedgerEntries` | `microsoft/analytics/v1.0` | Incremental / Full *(verify cursor)* | **Accounts Receivable (AR) sub-ledger**: who still owes money, overdue amounts, DSO ageing. | `customers`, `salesInvoices`, `customerPayments`, `generalLedgerEntries` |

---

### Group 4 — `inventory` (Actual Stock Movements & Valuation)

| # | Endpoint | API Path | Sync Mode | Exact Purpose (Plain English) | Joins To (D365 + Banjo's Marts) |
|---:|---|---|---|---|---|
| 26 | `itemLedgerEntries` | `v2.0` | Incremental (`lastModifiedDateTime`) | Every physical stock movement (purchase in, sale out, transfer, adjustment, waste). | `items`, `locations`, `valueEntries`, `fact_stocktake_summary`, `fact_wastages`, `fact_ncogs` |
| 27 | `itemValueEntries` | `microsoft/analytics/v1.0` | Incremental / Full *(verify cursor)* | Dollar cost & sales value attached to every `itemLedgerEntries` row (explains inventory write-downs & actual COGS). | `itemLedgerEntries`, `items`, `generalLedgerEntries` |

---

### Group 5 — `finance` (Cash, Banking & Budgets)

| # | Endpoint | API Path | Sync Mode | Exact Purpose (Plain English) | Joins To (D365 + Banjo's Marts) |
|---:|---|---|---|---|---|
| 28 | `bankAccountLedgerEntries` | `wiise/powerBI/v1.0` | Incremental / Full *(verify cursor)* | Every deposit and withdrawal per bank account — reconciles actual cash vs Balance Sheet `cash` account. | `bankAccounts`, `generalLedgerEntries`, `fact_balance_sheet.cash` |
| 29 | `generalLedgerBudgetEntries` *(gated — currently `0.00`)* | `microsoft/analytics/v1.0` *(or `wiise/powerBI/v1.0/glBudgetEntries`)* | Full refresh *(small)* | Monthly MTD/YTD budget amounts by G/L account, `ENTITY`, `DEPARTMENT`. **Wait until Finance confirms `DEFAULT` budget is loaded (`Q-02`).** | `accounts`, `accountingPeriods`, `generalLedgerEntries` (`fact_d365_pnl_month`) |

---

## Part 4 — ER Diagram (ONLY the ~29 Endpoints We Use + Existing Banjo's Marts)

Solid lines (`||--o{`) are **direct Business Central joins**.  
Dashed lines (`||..o{`) are **cross-source analytical joins / reconciliations** to existing Banjo's Snowflake marts (verified only after `xref_store` / `stock_code` / Finance mapping confirmation).

```mermaid
erDiagram
    %% === CORE D365 LIVE ===
    COMPANIES ||--o{ ACCOUNTS : "companyId"
    COMPANIES ||--o{ ACCOUNTING_PERIODS : "companyId"
    COMPANIES ||--o{ DIMENSIONS : "companyId"
    COMPANIES ||--o{ BSSI_MEM_ENTITY_SETUP : "10 MEM entities"

    DIMENSIONS ||--o{ DIMENSION_VALUES : "dimensionCode (403)"
    BSSI_MEM_ENTITY_SETUP ||..|| DIMENSION_VALUES : "ENTITY codes"

    ACCOUNTS ||--o{ GENERAL_LEDGER_ENTRIES : "accountNumber"
    ACCOUNTING_PERIODS ||--o{ GENERAL_LEDGER_ENTRIES : "postingDate range"
    DIMENSION_VALUES ||..o{ GENERAL_LEDGER_ENTRIES : "embedded dimensionSetLines"

    %% === BUDGETS (currently 0.00) ===
    ACCOUNTS ||--o{ GL_BUDGET_ENTRIES : "glAccountNo"
    ACCOUNTING_PERIODS ||--o{ GL_BUDGET_ENTRIES : "budget date"

    %% === PURCHASING / AP ===
    VENDORS ||--o{ PURCHASE_ORDERS : "vendorNumber"
    VENDORS ||--o{ PURCHASE_INVOICES : "vendorNumber"
    VENDORS ||--o{ PURCHASE_CREDIT_MEMOS : "vendorNumber"
    VENDORS ||--o{ VENDOR_PAYMENTS : "vendorNumber"
    VENDORS ||--o{ VENDOR_LEDGER_ENTRIES : "vendorNo"
    PURCHASE_INVOICES ||--|{ PURCHASE_INVOICE_LINES : "documentId"
    PURCHASE_INVOICE_LINES }o--|| ACCOUNTS : "accountId"
    PURCHASE_INVOICE_LINES }o--o| ITEMS : "itemId"
    VENDOR_LEDGER_ENTRIES ||..o{ GENERAL_LEDGER_ENTRIES : "reconciles AP"

    %% === SALES / AR ===
    CUSTOMERS ||--o{ SALES_ORDERS : "customerNumber"
    CUSTOMERS ||--o{ SALES_INVOICES : "customerNumber"
    CUSTOMERS ||--o{ SALES_CREDIT_MEMOS : "customerNumber"
    CUSTOMERS ||--o{ CUSTOMER_PAYMENTS : "customerNumber"
    CUSTOMERS ||--o{ CUSTOMER_LEDGER_ENTRIES : "customerNo"
    SALES_INVOICES ||--|{ SALES_INVOICE_LINES : "documentId"
    SALES_INVOICE_LINES }o--|| ACCOUNTS : "accountId"
    SALES_INVOICE_LINES }o--o| ITEMS : "itemId"
    CUSTOMER_LEDGER_ENTRIES ||..o{ GENERAL_LEDGER_ENTRIES : "reconciles AR"

    %% === INVENTORY & BANKING ===
    ITEM_CATEGORIES ||--o{ ITEMS : "itemCategoryCode"
    UNITS_OF_MEASURE ||--o{ ITEMS : "baseUnitOfMeasureCode"
    ITEMS ||--o{ ITEM_LEDGER_ENTRIES : "itemNo"
    LOCATIONS ||--o{ ITEM_LEDGER_ENTRIES : "locationCode"
    ITEM_LEDGER_ENTRIES ||--o{ ITEM_VALUE_ENTRIES : "itemLedgerEntryNo"
    BANK_ACCOUNTS ||--o{ BANK_ACCOUNT_LEDGER_ENTRIES : "bankAccountNo"
    BANK_ACCOUNT_LEDGER_ENTRIES ||..o{ GENERAL_LEDGER_ENTRIES : "reconciles cash"
    FIXED_ASSETS ||..o{ GENERAL_LEDGER_ENTRIES : "depreciation"

    %% === EXISTING BANJO'S SNOWFLAKE MARTS (CROSS-SOURCE) ===
    ACCOUNTING_PERIODS ||..|| DIM_DATE : "AU Jul-Jun FY"
    DIMENSION_VALUES ||..o| DIM_STORE : "store subset of DEPARTMENT (confirm Q-07)"
    GENERAL_LEDGER_ENTRIES ||..o{ FACT_PROFIT_AND_LOSSES : "vs BTIL Excel P&L"
    GENERAL_LEDGER_ENTRIES ||..o{ FACT_BALANCE_SHEET : "vs BTIL Excel BS"
    GENERAL_LEDGER_ENTRIES ||..o{ FACT_RETAIL_TRANSACTION : "POS sales & GST check"
    GENERAL_LEDGER_ENTRIES ||..o{ FACT_TANDA_SHIFT_PAY_LINE : "wages & super check"
    GENERAL_LEDGER_ENTRIES ||..o{ FACT_GOOGLE_ADS_STORE_DAILY : "ad spend vs marketing GL"
    PURCHASE_INVOICE_LINES ||..o{ DIM_INGREDIENT : "actual vs recipe unit cost"
    ITEMS ||..o{ DIM_INGREDIENT : "number vs stock_code"
    ITEM_LEDGER_ENTRIES ||..o{ FACT_STOCKTAKE_SUMMARY : "stocktake & waste check"
    ITEM_VALUE_ENTRIES ||..o{ FACT_NCOGS : "actual vs notional COGS"
    SALES_INVOICES ||..o{ FACT_CLIENT_ACCOUNT_TRANSACTION : "B2B / royalty AR check"
    FIXED_ASSETS ||..o{ FACT_SAFETY_CULTURE_ISSUE : "equipment R&M (optional)"
```

---

## Part 5 — Recommended Rollout Order (Don't Add All 24 At Once!)

1. **Step 1 (Now):** Finish **Phase 3 dbt marts** on the **5 live tables** (`dim_d365_*`, `fact_d365_gl_entry`, `fact_d365_pnl_month`, `fact_d365_balance_sheet_period`).
2. **Step 2:** Run **`?$top=1`** using API credentials on the **24 shortlisted endpoints** to verify `200` vs `403`, row count, and `lastModifiedDateTime` support.
3. **Step 3:** Add **Group 1 (`master`)** — small, fast full-refresh tables (`bssiMEMEntitySetup`, `vendors`, `customers`, `items`, `itemCategories`, `unitsOfMeasure`, `locations`, `bankAccounts`, `fixedAssets`, plus `dimensionValues` once unblocked).
4. **Step 4:** Add **Group 2 (`purchasing`)** — **#1 business value** (supplier invoices & actual ingredient costs vs `recipe_app`).
5. **Step 5:** Add **Group 3 (`sales`)** → **Group 4 (`inventory`)** → **Group 5 (`finance`)** one group at a time (add `generalLedgerBudgetEntries` only after Finance confirms budget numbers are loaded into BC).
