# D365 Business Central (Wiise) — Table-by-Table Study Guide

A complete, **one-table-at-a-time** learning guide for all **29 shortlisted endpoints** (`5` already live in Snowflake + `24` planned/gated). Written in plain, everyday English with **exact facts separated from anything still waiting to be verified** — zero guessing.

> [!NOTE]
> For the **5 live tables**, row counts and behavior are verified from `IRIS_BANJOS_DEV_DB.RAW_D365`.  
> For the **24 planned tables**, exact column names, row counts, and `lastModifiedDateTime` support will be confirmed when we run `$metadata` + `?$top=1` (marked clearly as **`Verify on test`**).

Related docs:
- Shortlist & filtering funnel: [d365_endpoint_selection_plan.md](./d365_endpoint_selection_plan.md)
- Visual ER diagram: [d365_bc_er_diagram.md](./d365_bc_er_diagram.md)
- Open questions: [d365_clarifications_tracker.md](./d365_clarifications_tracker.md)

---

## How to Read Each Table Card

Every table below answers the same 7 questions:
1. **What it is (in everyday English)** — what a human accountant uses it for.
2. **One row = (Grain)** — what a single row represents.
3. **Key / Sync** — primary key, API path, and how we load it (`overwrite` = full refresh, `append_dedup` = incremental).
4. **How it connects (Relationships)** — parent tables it points to, child tables that point to it, and Banjo's Snowflake marts it can compare against.
5. **What question it answers** — why Banjo's actually wants it.
6. **Illustrative example** — a simple made-up row to help you picture it.
7. **Gotchas / To verify** — known traps or facts we must still confirm.

---

## GROUP 0 — Already LIVE in `IRIS_BANJOS_DEV_DB.RAW_D365` (5 Tables)

### Table 1 of 29 — `companies`
- **Status:** LIVE (`1` row verified: `Saxby Group`)
- **What it is:** The master "business shell" record in Business Central. Everything else lives inside it.
- **One row =** 1 Business Central company (`93fbd6c7-d362-f011-8eed-6045bde66221`).
- **Key / Sync:** `id` | `v2.0` | Full refresh (`overwrite`).
- **Relationships:**
  - **Parent of:** Almost every other table (`accounts`, `dimensions`, `accountingPeriods`, `generalLedgerEntries`, `vendors`, `customers`, `items`, etc.).
  - **Banjo's connection:** Confirms D365 scope is **`Saxby Group`** — verify with Lead/Finance (`Q-06`) whether this covers company-owned entities only or franchisees too.
- **Question it answers:** Which legal company does this data belong to?
- **Gotcha:** Even though there are **10 legal entities** (`BAPL`, `CORP`, `BRIV`, etc.), there is only **1** `companies` row because **Binary Stream Multi-Entity Management (MEM)** puts all 10 inside `Saxby Group`.

---

### Table 2 of 29 — `dimensions`
- **Status:** LIVE (`4` rows verified: `DEPARTMENT`, `ENTITY`, `PROJECT`, `YEAR`)
- **What it is:** The list of **tag categories** (labels) attached to accounting entries so you can slice money by legal entity, store/department, project, or year.
- **One row =** 1 tag category (not the values inside it).
- **Key / Sync:** `id` | `v2.0` | Full refresh (`overwrite`).
- **Relationships:**
  - **Child of:** `companies`.
  - **Parent of:** `dimensionValues` (all allowed values under each category) and referenced by `GENERAL_LEDGER_ENTRIES.DIMENSIONSETLINES`.
- **Question it answers:** What ways can we slice our financial numbers?
- **Example:** Row 1 = `ENTITY`, Row 2 = `DEPARTMENT`, Row 3 = `PROJECT`, Row 4 = `YEAR`.
- **Gotcha:** Do **not** confuse `dimensions` (only 4 rows: the *category names*) with `dimensionValues` (the actual list of values like `BAPL`, `CORP`, `SORELL`, `HOBART`).

---

### Table 3 of 29 — `accounts`
- **Status:** LIVE (`903` rows verified)
- **What it is:** The **Chart of Accounts** — the master menu of every bucket money can go into (sales, flour purchases, baker wages, rent, bank cash, GST payable, loans, equity).
- **One row =** 1 account code (5-digit code like `40010` or `50003`).
- **Key / Sync:** `id` (unique business code: `number`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:**
  - **Child of:** `companies`.
  - **Parent of:** `generalLedgerEntries`, `glBudgetEntries`, `purchaseInvoiceLines`, `salesInvoiceLines`.
  - **Banjo's connection:** Will eventually join Finance's 5-digit `report_row` mapping (`Q-01`) to line up with `fact_profit_and_losses` and `fact_balance_sheet`.
- **Question it answers:** What *kind* of money is this row — income, cost of goods, wages, overhead, asset, liability, or equity?
- **Example:** `40010` = `Retail Sales` (`Income`, `Posting`); `40000` = `Income` (`Begin-Total` heading).
- **Gotcha:** **Always filter `account_type = 'Posting'`** (`is_posting_account = true`). If you include `Begin-Total` / `End-Total` rows, you will **double-count** totals!

---

### Table 4 of 29 — `accountingPeriods`
- **Status:** LIVE (`96` rows verified)
- **What it is:** The **financial calendar** showing when each accounting month and fiscal year starts.
- **One row =** 1 fiscal month starting date (`startingDate`).
- **Key / Sync:** `id` | `v2.0` | Full refresh (`overwrite`).
- **Relationships:**
  - **Child of:** `companies`.
  - **Joins to:** `generalLedgerEntries` (by checking `postingDate BETWEEN period_start_date AND period_end_date`) and `glBudgetEntries`.
  - **Banjo's connection:** Lines up with `dim_date` (which already uses an Australian **July–June** fiscal year!).
- **Question it answers:** Which fiscal month and fiscal year (`FY2026-P09`, etc.) does a transaction belong to?
- **Gotcha:** Raw BC only gives `startingDate`. In dbt (`int_d365_accounting_periods`), we use `LEAD(startingDate) - 1 day` to create `period_end_date` so range joins never overlap.

---

### Table 5 of 29 — `generalLedgerEntries` *(with `$expand=dimensionSetLines`)*
- **Status:** LIVE (`280,581` rows verified; `DIMENSIONSETLINES` backfilled)
- **What it is:** **The heart of accounting** — every single posted debit and credit ever recorded in Saxby Group. Both the **P&L** and the **Balance Sheet** are built from this table.
- **One row =** 1 posted accounting line (debit or credit to 1 G/L account on 1 date).
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:**
  - **Child of:** `companies`, `accounts` (on `accountNumber`), `accountingPeriods` (on `postingDate`).
  - **Contains embedded:** `DIMENSIONSETLINES` JSON array holding `ENTITY`, `DEPARTMENT`, `PROJECT`, `YEAR` **plus `valueDisplayName`** (bypasses `dimensionValues` `403`!).
  - **Reconciles against:** `vendorLedgerEntries`, `customerLedgerEntries`, `bankAccountLedgerEntries`, `itemValueEntries` (sub-ledgers).
  - **Banjo's connections (after Finance confirms `Q-05`–`Q-07`):**
    - `fact_profit_and_losses` & `fact_balance_sheet` (BTIL Excel uploads)
    - `fact_retail_transaction` (POS sales & GST check)
    - `fact_tanda_shift_pay_line` (wages & super check)
    - `fact_google_ads_store_daily` (ad spend vs marketing GL)
- **Question it answers:** How much money moved, when, which account, and which entity/department/project?
- **Gotchas (All Verified!):**
  1. `MIN(POSTINGDATE) = 2025-07-01` → **FY2026 only** (no FY2025 prior-year data yet).
  2. `MAX(POSTINGDATE) = 2027-05-01` → **future-dated entries exist**; always filter `posting_date <= period_end_date`.
  3. **`ENTITY` is 10 legal/trust/property entities** (`280,544` tagged, `37` untagged) — **not** retail stores.
  4. **`DEPARTMENT` is mixed:** retail store names (`CAMPBELL TOWN`, `SORELL`, `LAUNCESTON`, `HOBART`, `SALAMANCA`) + head office (`IT`, `MARKETING`, `ADMINISTRATION`, etc.) + properties (`GALLERIA`, `118 Liverpool St`, etc.).
  5. Confirm debit/credit sign rules with Finance (`Q-05`).

---

## GROUP 1 — `master` Reference Tables (10 Planned Tables)

### Table 6 of 29 — `bssiMEMEntitySetup`
- **Status:** Planned (`binarystream/bssiMem/v1.0` — **verify with `?$top=1`**)
- **What it is:** The official master list of **Binary Stream Multi-Entity Management (MEM)** entities inside `Saxby Group`.
- **One row =** 1 legal entity setup record (expected ~10 rows: `BAPL`, `CORP`, `BRIV`, `MSFT`, `BBSC`, `BFIT`, `BAYF`, `SFPL`, `BFIN`, `BHUT`).
- **Key / Sync:** Verify on test | Full refresh (`overwrite`).
- **Relationships:** Child of `companies`; matches `GENERAL_LEDGER_ENTRIES` `entity_code` and `ENTITY` dimension values.
- **Question it answers:** What is the official list of legal entities, even if an entity has zero GL rows this year?
- **Gotcha:** Custom Binary Stream table — verify exact columns and `primary_key` in `binarystream/bssiMem/v1.0/$metadata`.

---

### Table 7 of 29 — `dimensionValues`
- **Status:** **Gated (`403` in `v2.0`)** — waiting on BC Admin Read access to Table Data `349` (`Dimension Value`). *(Backup endpoints to test: `bssiDimensionValues`, `powerBiDimensionValues`, `reportsFinance/dimensionValues`, `continia/dimensionValues`, `CS_DimensionValues`.)*
- **What it is:** The complete official master list of every allowed code and human-readable name under `ENTITY`, `DEPARTMENT`, `PROJECT`, and `YEAR`.
- **One row =** 1 allowed value inside 1 dimension (e.g. `DEPARTMENT` / `CAMPBELL TOWN` / `Campbell Town`).
- **Key / Sync:** `id` | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Child of `dimensions`; matches `GENERAL_LEDGER_ENTRIES.DIMENSIONSETLINES`. Store subset of `DEPARTMENT` can later feed `xref_store` → `dim_store` (after `Q-07`).
- **Question it answers:** What are *all* valid dimension codes (including newly created or unused ones)?
- **Gotcha:** **Not a blocker** for Phase 3 because `DIMENSIONSETLINES.valueDisplayName` already gives us names for every posted GL entry.

---

### Table 8 of 29 — `vendors`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Your **supplier address book** (flour suppliers, dairy, packaging, electricity, contractors, landlords).
- **One row =** 1 supplier.
- **Key / Sync:** `id` (business key: `number`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Parent of `purchaseOrders`, `purchaseInvoices`, `purchaseCreditMemos`, `vendorPayments`, `vendorLedgerEntries`.
- **Question it answers:** *Who* are we buying from, what are their payment terms, and what is their ABN/tax registration?
- **Gotcha:** Verify whether all 10 entities share one vendor list or filter by entity in MEM.

---

### Table 9 of 29 — `customers`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Your **customer address book** for non-till billing (franchisees, wholesale buyers, B2B catering, commercial property tenants).
- **One row =** 1 billed customer.
- **Key / Sync:** `id` (business key: `number`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Parent of `salesOrders`, `salesInvoices`, `salesCreditMemos`, `customerPayments`, `customerLedgerEntries`. Can later compare against `dim_franchisees` and `dim_client_account`.
- **Question it answers:** *Who* owes us money outside regular POS walk-in sales?
- **Gotcha:** Walk-in bakery customers at the till are **not** here — they live in BTIL POS (`dim_customer`).

---

### Table 10 of 29 — `items`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** The master catalog of products, ingredients, packaging, and resale items tracked in Business Central.
- **One row =** 1 item code (`number`).
- **Key / Sync:** `id` (business key: `number`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Child of `itemCategories` and `unitsOfMeasure`. Parent of `purchaseInvoiceLines`, `salesInvoiceLines`, `itemLedgerEntries`, `itemValueEntries`. Cross-source candidate to compare against `dim_ingredient` (`stock_code`).
- **Question it answers:** What items does BC track, what is their standard unit cost, and how much stock does BC think we have?
- **Gotcha:** **Do not assume `items.number = dim_ingredient.stock_code`** — we must check overlap first once loaded!

---

### Table 11 of 29 — `itemCategories`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Simple grouping folders for `items` (e.g. Ingredients, Packaging, Resale Drinks, Equipment).
- **One row =** 1 item category.
- **Key / Sync:** `id` (business key: `code`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Parent of `items`.
- **Question it answers:** How are stock items grouped for spend and inventory reporting?

---

### Table 12 of 29 — `unitsOfMeasure`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Defines units like `KG`, `BOX`, `CARTON`, `L`, `EACH`.
- **One row =** 1 unit of measure code.
- **Key / Sync:** `id` (business key: `code`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Parent of `items`. Compare against `dim_ingredient` (`buying_unit`, `stock_unit`) when comparing supplier prices vs recipe prices.
- **Question it answers:** Is a price per **kg** or per **12-pack carton**? (Prevents fake "price jumped 12x!" alerts.)

---

### Table 13 of 29 — `locations`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Physical places where stock sits in BC (warehouses, central bakery, stores).
- **One row =** 1 inventory location code.
- **Key / Sync:** `id` (business key: `code`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Parent of `itemLedgerEntries`. Helps cross-check which physical sites exist vs `DEPARTMENT` and `dim_store`.
- **Question it answers:** Where is stock physically stored?

---

### Table 14 of 29 — `bankAccounts`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Master list of Saxby Group bank accounts (operating accounts, savings, loan/clearing accounts).
- **One row =** 1 bank account.
- **Key / Sync:** `id` (business key: `number`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Parent of `bankAccountLedgerEntries`.
- **Question it answers:** Which bank accounts exist and what currency is each in?

---

### Table 15 of 29 — `fixedAssets`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Register of big long-term assets owned by the business (ovens, fridges, cars, shop fitouts, buildings).
- **One row =** 1 physical fixed asset.
- **Key / Sync:** `id` (business key: `number`) | `v2.0` | Full refresh (`overwrite`).
- **Relationships:** Relates to `generalLedgerEntries` (depreciation / disposal accounts like `62000`, `91001`). Optionally relates to `fact_safety_culture_issue` if tracking equipment breakdowns vs asset age.
- **Question it answers:** What major equipment/assets do we own, and which assets are driving depreciation?

---

## GROUP 2 — `purchasing` / Accounts Payable (5 Planned Tables — #1 Non-GL Unlock)

### Table 16 of 29 — `purchaseInvoices` *(+ `$expand=purchaseInvoiceLines`)*
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** **Every posted supplier bill** — header (vendor, invoice date, due date, total) **plus every line item** (what was bought, quantity, **actual unit price**).
- **One row =** 1 supplier invoice (with nested line items array from `$expand`).
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:**
  - **Child of:** `vendors`.
  - **Lines point to:** `items` (if stock/ingredient) or `accounts` (if service/utility/rent/marketing).
  - **Banjo's connection:** Compare actual unit cost against **`dim_ingredient.cost_exc_tax`**, **`fact_ncogs`**, and **`fact_finished_product_cost`**.
- **Question it answers:** **WHY** did COGS or expenses go up? Which vendor, which item, what price, which store?
- **Gotcha:** Note whether `$expand=purchaseInvoiceLines` makes payloads large — if needed, ingest `purchaseInvoiceLines` as a separate stream (`v2.0/purchaseInvoiceLines`).

---

### Table 17 of 29 — `purchaseCreditMemos` *(+ `$expand=purchaseCreditMemoLines`)*
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** **Supplier refunds / returns / price corrections** (negative bills).
- **One row =** 1 supplier credit memo (with lines).
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:** Child of `vendors`; lines point to `items` / `accounts`; offsets `purchaseInvoices`.
- **Question it answers:** How much did suppliers credit back to us so our spend is **net**, not overstated?

---

### Table 18 of 29 — `purchaseOrders` *(+ `$expand=purchaseOrderLines`)*
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Open purchase commitments **placed with suppliers before the invoice arrives**.
- **One row =** 1 purchase order (with lines).
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:** Child of `vendors`; lines point to `items` / `accounts`; eventually becomes `purchaseInvoices`.
- **Question it answers:** How much have we *already ordered* that hasn't hit the bills or P&L yet?

---

### Table 19 of 29 — `vendorPayments`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Actual outgoing payments made to suppliers.
- **One row =** 1 payment line/record to a supplier.
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:** Child of `vendors`; clears open items in `vendorLedgerEntries`.
- **Question it answers:** When did we actually pay each supplier, and how much cash left the bank?

---

### Table 20 of 29 — `vendorLedgerEntries`
- **Status:** Planned (`microsoft/analytics/v1.0` — **verify cursor & columns with `$metadata` + `?$top=1`**)
- **What it is:** The **Accounts Payable (AP) sub-ledger** — the official list of every supplier bill, credit, and payment, showing **what is still unpaid (`open`) and overdue (`dueDate`)**.
- **One row =** 1 vendor ledger transaction.
- **Key / Sync:** Verify on test (`entryNo` typical in BC) | `microsoft/analytics/v1.0`.
- **Relationships:** Child of `vendors`; ties directly to `generalLedgerEntries` (AP control account) and `fact_balance_sheet.creditors`.
- **Question it answers:** How much do we owe suppliers right now, and which bills are overdue (30 / 60 / 90+ days)?
- **Gotcha:** Not available in standard `v2.0` — that's why we pull it from `microsoft/analytics/v1.0`.

---

## GROUP 3 — `sales` / Accounts Receivable (5 Planned Tables)

### Table 21 of 29 — `salesInvoices` *(+ `$expand=salesInvoiceLines`)*
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Every **non-till posted invoice** sent to customers (franchisee royalties, B2B catering, wholesale, property rent).
- **One row =** 1 customer invoice (with line items).
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:** Child of `customers`; lines point to `items` / `accounts`. Compare against `fact_client_account_transaction` and `fact_retail_transaction` (to separate POS vs invoiced revenue).
- **Question it answers:** How much did we bill franchisees, tenants, and B2B clients — and for what?

---

### Table 22 of 29 — `salesCreditMemos` *(+ `$expand=salesCreditMemoLines`)*
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Customer refunds / invoice reversals (negative sales invoices).
- **One row =** 1 customer credit memo (with lines).
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:** Child of `customers`; offsets `salesInvoices`.
- **Question it answers:** What is our **net** invoiced revenue after credits/refunds?

---

### Table 23 of 29 — `salesOrders` *(+ `$expand=salesOrderLines`)*
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Open customer orders placed but not yet fully invoiced.
- **One row =** 1 sales order (with lines).
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:** Child of `customers`; converts into `salesInvoices`.
- **Question it answers:** What invoiced revenue is already in the pipeline?

---

### Table 24 of 29 — `customerPayments`
- **Status:** Planned (`v2.0` — verify with `?$top=1`)
- **What it is:** Incoming payments received from customers / franchisees / tenants.
- **One row =** 1 customer payment record.
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime`).
- **Relationships:** Child of `customers`; clears open items in `customerLedgerEntries`.
- **Question it answers:** Who paid us, when, and how much cash came in?

---

### Table 25 of 29 — `customerLedgerEntries`
- **Status:** Planned (`microsoft/analytics/v1.0` — **verify cursor & columns with `$metadata` + `?$top=1`**)
- **What it is:** The **Accounts Receivable (AR) sub-ledger** — every invoice, credit, and payment per customer, showing **who still owes us money and what is overdue**.
- **One row =** 1 customer ledger transaction.
- **Key / Sync:** Verify on test (`entryNo` typical in BC) | `microsoft/analytics/v1.0`.
- **Relationships:** Child of `customers`; reconciles to `generalLedgerEntries` (AR control account) and `fact_balance_sheet.debtors`.
- **Question it answers:** Which franchisees/clients have overdue balances (30 / 60 / 90+ days)?
- **Gotcha:** Not in standard `v2.0` — pulled from `microsoft/analytics/v1.0`.

---

## GROUP 4 — `inventory` / Stock Movements (2 Planned Tables)

### Table 26 of 29 — `itemLedgerEntries`
- **Status:** Planned (`v2.0` — verify with `?$top=1` & row volume)
- **What it is:** Every **physical movement of stock** (quantity in or out: purchase receipt, sale, transfer between sites, adjustment, waste/write-off).
- **One row =** 1 stock movement event.
- **Key / Sync:** `id` | `v2.0` | Incremental (`append_dedup`, cursor: `lastModifiedDateTime` — verify on test).
- **Relationships:** Child of `items` and `locations`; parent of `itemValueEntries`. Cross-source comparison vs `fact_stocktake_summary` and `fact_wastages`.
- **Question it answers:** How many units actually moved in/out, and how much was written off/adjusted?
- **Gotcha:** Only stores **quantities** — for dollar cost, you join `itemValueEntries`!

---

### Table 27 of 29 — `itemValueEntries`
- **Status:** Planned (`microsoft/analytics/v1.0` — **verify cursor & columns with `$metadata` + `?$top=1`**)
- **What it is:** The **dollar value** attached to every physical stock movement in `itemLedgerEntries` (actual cost, sales amount, freight/landed cost adjustments).
- **One row =** 1 valuation entry for an item movement.
- **Key / Sync:** Verify on test (`entryNo` typical in BC) | `microsoft/analytics/v1.0`.
- **Relationships:** Child of `itemLedgerEntries` and `items`; reconciles to `generalLedgerEntries` (Inventory Asset & COGS accounts). Compare vs `fact_ncogs` (theoretical COGS).
- **Question it answers:** What did those stock movements and adjustments *actually cost in dollars*?

---

## GROUP 5 — `finance` / Cash & Budgets (2 Planned Tables)

### Table 28 of 29 — `bankAccountLedgerEntries`
- **Status:** Planned (`wiise/powerBI/v1.0` — **verify cursor & columns with `$metadata` + `?$top=1`**)
- **What it is:** Every deposit and withdrawal posted to each bank account in BC.
- **One row =** 1 bank ledger transaction.
- **Key / Sync:** Verify on test (`entryNo` typical in BC) | `wiise/powerBI/v1.0`.
- **Relationships:** Child of `bankAccounts`; reconciles to `generalLedgerEntries` (cash accounts) and `fact_balance_sheet.cash`.
- **Question it answers:** What cash came in and went out of each bank account, and does it match the Balance Sheet?
- **Gotcha:** Not in standard `v2.0` — pulled from `wiise/powerBI/v1.0`.

---

### Table 29 of 29 — `generalLedgerBudgetEntries`
- **Status:** **Gated (`Q-02`)** — endpoint exists in `microsoft/analytics/v1.0` (and `wiise/powerBI/v1.0/glBudgetEntries`), **BUT `Budget Matrix` is currently `0.00` for every row in Jan–Dec 2026 under `DEFAULT`!**
- **What it is:** Monthly budget target amounts per G/L account, `ENTITY`, and `DEPARTMENT`.
- **One row =** 1 budget line (account × date × entity × department × budget name).
- **Key / Sync:** Verify on test | Full refresh *(small table)*.
- **Relationships:** Child of `accounts` and `accountingPeriods`; joins `fact_d365_pnl_month` to populate `mtd_budget`, `ytd_budget`, and `variance`.
- **Question it answers:** Are we ahead of or behind budget this month and year-to-date?
- **Gotcha:** Do **not** ingest until Finance confirms whether official budgets will be loaded into BC or kept in Excel (`Q-02`).

---

## Quick Study Cheat Sheet — How All 29 Tables Group Together

- **5 Core GL Tables (LIVE):** `companies`, `dimensions`, `accounts`, `accountingPeriods`, `generalLedgerEntries` → *Already enough for P&L and Balance Sheet actuals!*
- **10 Master Tables:** Who (`vendors`, `customers`, `bssiMEMEntitySetup`), What (`items`, `itemCategories`, `unitsOfMeasure`, `fixedAssets`), Where (`locations`, `dimensionValues`), Cash (`bankAccounts`).
- **5 Purchasing / AP Tables:** What we bought, from whom, at what real price, and what we still owe (`purchaseInvoices`, `purchaseCreditMemos`, `purchaseOrders`, `vendorPayments`, `vendorLedgerEntries`).
- **5 Sales / AR Tables:** What we billed outside the till, and who still owes us (`salesInvoices`, `salesCreditMemos`, `salesOrders`, `customerPayments`, `customerLedgerEntries`).
- **2 Inventory Tables:** Units moved (`itemLedgerEntries`) + dollar cost (`itemValueEntries`).
- **2 Finance Tables:** Real cash ledger (`bankAccountLedgerEntries`) + budget targets (`generalLedgerBudgetEntries`, once loaded).
