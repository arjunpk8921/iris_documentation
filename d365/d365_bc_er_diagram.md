# D365 Business Central (Wiise) — Entity-Relationship (ER) Diagrams

Visual map of how the **652 API endpoints** and **172 Web Services** discovered in Saxby Group's Business Central (`Production`) relate to each other.

> [!NOTE]
> Many of the 652 endpoints are **views/copies of the same underlying BC table** exposed by different publishers (`v2.0`, `v1.0`, `microsoft/analytics/v1.0`, `wiise/powerBI/v1.0`, `wiise/wiiseAPI/v1.1`, `binarystream/bssiMem/v1.0`, `continia/one/v1.0`, `signupSoftwareAB/*`). The diagrams below model the **canonical business entities** first, followed by a deduplication guide at the bottom.

For the full endpoint inventory, see [d365_bc_discovery_findings.md](./d365_bc_discovery_findings.md).

---

## 1. High-Level Overview — How Everything Connects

```mermaid
erDiagram
    COMPANIES ||--o{ ACCOUNTS : "has"
    COMPANIES ||--o{ ACCOUNTING_PERIODS : "has"
    COMPANIES ||--o{ DIMENSIONS : "defines"
    COMPANIES ||--o{ BSSI_MEM_ENTITY_SETUP : "MEM legal entities"

    DIMENSIONS ||--o{ DIMENSION_VALUES : "contains"
    DIMENSION_VALUES ||--o{ DIMENSION_SET_LINES : "referenced by"

    ACCOUNTS ||--o{ GENERAL_LEDGER_ENTRIES : "posts to"
    ACCOUNTS ||--o{ GL_BUDGET_ENTRIES : "budgets for"
    ACCOUNTING_PERIODS ||--o{ GENERAL_LEDGER_ENTRIES : "period window"
    DIMENSION_SET_LINES }o--|| GENERAL_LEDGER_ENTRIES : "tags (ENTITY/DEPT/PROJ/YEAR)"
    DIMENSION_SET_LINES }o--|| GL_BUDGET_ENTRIES : "tags"

    VENDORS ||--o{ PURCHASE_ORDERS : "receives"
    VENDORS ||--o{ PURCHASE_INVOICES : "bills"
    VENDORS ||--o{ VENDOR_LEDGER_ENTRIES : "sub-ledger"
    PURCHASE_INVOICES ||--|{ PURCHASE_INVOICE_LINES : "has"
    VENDOR_LEDGER_ENTRIES ||--o{ GENERAL_LEDGER_ENTRIES : "reconciles to"

    CUSTOMERS ||--o{ SALES_ORDERS : "places"
    CUSTOMERS ||--o{ SALES_INVOICES : "billed"
    CUSTOMERS ||--o{ CUSTOMER_LEDGER_ENTRIES : "sub-ledger"
    SALES_INVOICES ||--|{ SALES_INVOICE_LINES : "has"
    CUSTOMER_LEDGER_ENTRIES ||--o{ GENERAL_LEDGER_ENTRIES : "reconciles to"

    ITEMS ||--o{ ITEM_LEDGER_ENTRIES : "moves"
    ITEMS ||--o{ PURCHASE_INVOICE_LINES : "purchased"
    ITEMS ||--o{ SALES_INVOICE_LINES : "sold"
    ITEM_LEDGER_ENTRIES ||--o{ VALUE_ENTRIES : "valued by"
    LOCATIONS ||--o{ ITEM_LEDGER_ENTRIES : "stored at"

    BANK_ACCOUNTS ||--o{ BANK_ACCOUNT_LEDGER_ENTRIES : "records"
    BANK_ACCOUNT_LEDGER_ENTRIES ||--o{ GENERAL_LEDGER_ENTRIES : "reconciles to"

    FIXED_ASSETS ||--o{ FA_LEDGER_ENTRIES : "depreciates"
    PROJECTS ||--o{ JOB_TASKS : "breaks into"
    JOB_TASKS ||--o{ JOB_LEDGER_ENTRIES : "tracks"
```

---

## 2. Core Finance, Budgets & Multi-Entity Management (MEM)

*(Includes the 5 tables already live in `RAW_D365`, plus Budgets & Binary Stream MEM.)*

```mermaid
erDiagram
    COMPANIES {
        guid id PK "93fbd6c7-... (Saxby Group)"
        string name
    }
    BSSI_MEM_ENTITY_SETUP {
        string entityCode PK "BAPL, CORP, BRIV, MSFT, BBSC, ..."
        string entityName
        string companyId FK
    }
    ACCOUNTS {
        guid id PK
        string number UK "5-digit code (40010, 50003, ...)"
        string displayName
        string category "Income / COGS / Expense / Assets / ..."
        string accountType "Posting / Begin-Total / End-Total"
    }
    ACCOUNTING_PERIODS {
        guid id PK
        date startingDate UK
        string name
        bool newFiscalYear
    }
    DIMENSIONS {
        guid id PK
        string code UK "DEPARTMENT, ENTITY, PROJECT, YEAR"
        string displayName
    }
    DIMENSION_VALUES {
        guid id PK
        string dimensionCode FK
        string code UK "e.g. BBSC, CAMPBELL TOWN"
        string displayName
    }
    GENERAL_LEDGER_ENTRIES {
        guid id PK "LIVE in RAW_D365 (280,581 rows)"
        int entryNumber UK
        date postingDate
        string accountNumber FK
        decimal debitAmount
        decimal creditAmount
        json dimensionSetLines "embedded tags + valueDisplayName"
        datetime lastModifiedDateTime "incremental cursor"
    }
    GL_BUDGETS {
        string name PK "DEFAULT"
        string description
        string globalDimension1Code "ENTITY"
        string globalDimension2Code "DEPARTMENT"
    }
    GL_BUDGET_ENTRIES {
        int entryNo PK
        string budgetName FK "DEFAULT"
        string glAccountNo FK
        date date
        decimal amount "Currently all 0.00"
        string globalDimension1Code "ENTITY"
        string globalDimension2Code "DEPARTMENT"
    }
    JOURNALS {
        guid id PK
        string code UK
        string displayName
    }
    JOURNAL_LINES {
        guid id PK
        guid journalId FK
        string accountNumber FK
        date postingDate
        decimal amount
    }

    COMPANIES ||--o{ ACCOUNTS : "owns"
    COMPANIES ||--o{ ACCOUNTING_PERIODS : "owns"
    COMPANIES ||--o{ DIMENSIONS : "owns"
    COMPANIES ||--o{ BSSI_MEM_ENTITY_SETUP : "contains 10 entities"
    DIMENSIONS ||--o{ DIMENSION_VALUES : "lists (403 in v2.0)"
    BSSI_MEM_ENTITY_SETUP ||..|| DIMENSION_VALUES : "ENTITY codes"
    ACCOUNTS ||--o{ GENERAL_LEDGER_ENTRIES : "accountNumber"
    ACCOUNTS ||--o{ GL_BUDGET_ENTRIES : "glAccountNo"
    ACCOUNTING_PERIODS ||--o{ GENERAL_LEDGER_ENTRIES : "postingDate range"
    GL_BUDGETS ||--o{ GL_BUDGET_ENTRIES : "budgetName"
    JOURNALS ||--o{ JOURNAL_LINES : "journalId"
    ACCOUNTS ||--o{ JOURNAL_LINES : "accountNumber"
```

---

## 3. Purchasing / Accounts Payable (AP) + Continia & ExFlow

*(Highest-value non-GL domain: tracks actual supplier spend, unit ingredient cost, approvals, and overdue AP.)*

```mermaid
erDiagram
    VENDORS {
        guid id PK
        string number UK
        string displayName
        string paymentTermsId FK
        string taxRegistrationNumber
    }
    PURCHASE_ORDERS {
        guid id PK
        string number UK
        string vendorNumber FK
        date orderDate
        string status
    }
    PURCHASE_ORDER_LINES {
        guid id PK
        guid documentId FK
        string itemId FK
        string accountId FK
        decimal quantity
        decimal unitCost
    }
    PURCHASE_RECEIPTS {
        guid id PK
        string number UK
        string vendorNumber FK
        date postingDate
    }
    PURCHASE_INVOICES {
        guid id PK
        string number UK
        string vendorNumber FK
        date postingDate
        date dueDate
        decimal totalAmountExcludingTax
        decimal totalAmountIncludingTax
        datetime lastModifiedDateTime
    }
    PURCHASE_INVOICE_LINES {
        guid id PK
        guid documentId FK
        string itemId FK "links to ITEMS"
        string accountId FK "links to ACCOUNTS"
        decimal quantity
        decimal unitCost "compare vs dim_ingredient"
        decimal amountExcludingTax
    }
    PURCHASE_CREDIT_MEMOS {
        guid id PK
        string number UK
        string vendorNumber FK
        date postingDate
        decimal totalAmountExcludingTax
    }
    VENDOR_PAYMENTS {
        guid id PK
        string vendorNumber FK
        date postingDate
        decimal amount
    }
    VENDOR_LEDGER_ENTRIES {
        int entryNo PK
        string vendorNo FK
        string documentType
        string documentNo
        date postingDate
        date dueDate
        decimal remainingAmountLCY
        bool open
    }
    APPROVAL_ENTRIES {
        int entryNo PK
        string documentNo
        string approverId
        string status
    }

    VENDORS ||--o{ PURCHASE_ORDERS : "places"
    PURCHASE_ORDERS ||--|{ PURCHASE_ORDER_LINES : "lines"
    VENDORS ||--o{ PURCHASE_RECEIPTS : "delivers"
    VENDORS ||--o{ PURCHASE_INVOICES : "invoices"
    PURCHASE_INVOICES ||--|{ PURCHASE_INVOICE_LINES : "lines"
    VENDORS ||--o{ PURCHASE_CREDIT_MEMOS : "credits"
    VENDORS ||--o{ VENDOR_PAYMENTS : "paid by"
    VENDORS ||--o{ VENDOR_LEDGER_ENTRIES : "tracks balance"
    PURCHASE_INVOICES ||..o{ APPROVAL_ENTRIES : "Continia / ExFlow"
```

---

## 4. Sales / Accounts Receivable (AR)

*(Covers wholesale, franchisee royalties, B2B catering, property rent billing, and AR ageing.)*

```mermaid
erDiagram
    CUSTOMERS {
        guid id PK
        string number UK
        string displayName
        string paymentTermsId FK
        decimal creditLimit
    }
    SALES_QUOTES {
        guid id PK
        string number UK
        string customerNumber FK
    }
    SALES_ORDERS {
        guid id PK
        string number UK
        string customerNumber FK
        date orderDate
        string status
    }
    SALES_SHIPMENTS {
        guid id PK
        string number UK
        string customerNumber FK
        date postingDate
    }
    SALES_INVOICES {
        guid id PK
        string number UK
        string customerNumber FK
        date postingDate
        date dueDate
        decimal totalAmountExcludingTax
        decimal totalAmountIncludingTax
        datetime lastModifiedDateTime
    }
    SALES_INVOICE_LINES {
        guid id PK
        guid documentId FK
        string itemId FK
        string accountId FK
        decimal quantity
        decimal unitPrice
        decimal amountExcludingTax
    }
    SALES_CREDIT_MEMOS {
        guid id PK
        string number UK
        string customerNumber FK
        date postingDate
    }
    CUSTOMER_PAYMENTS {
        guid id PK
        string customerNumber FK
        date postingDate
        decimal amount
    }
    CUSTOMER_LEDGER_ENTRIES {
        int entryNo PK
        string customerNo FK
        string documentType
        string documentNo
        date postingDate
        date dueDate
        decimal remainingAmountLCY
        bool open
    }
    CUSTOMER_FINANCIAL_DETAILS {
        guid id PK
        string customerNumber FK
        decimal balance
        decimal overdueAmount
    }

    CUSTOMERS ||--o{ SALES_QUOTES : "receives"
    CUSTOMERS ||--o{ SALES_ORDERS : "orders"
    CUSTOMERS ||--o{ SALES_SHIPMENTS : "shipped to"
    CUSTOMERS ||--o{ SALES_INVOICES : "billed"
    SALES_INVOICES ||--|{ SALES_INVOICE_LINES : "lines"
    CUSTOMERS ||--o{ SALES_CREDIT_MEMOS : "credited"
    CUSTOMERS ||--o{ CUSTOMER_PAYMENTS : "pays"
    CUSTOMERS ||--o{ CUSTOMER_LEDGER_ENTRIES : "tracks balance"
    CUSTOMERS ||--|| CUSTOMER_FINANCIAL_DETAILS : "summary AR"
```

---

## 5. Inventory, Stocktake & Warehouse

*(Connects purchases/sales/transfers/adjustments to actual stock on hand and cost of goods.)*

```mermaid
erDiagram
    ITEMS {
        guid id PK
        string number UK "compare vs dim_ingredient.stock_code"
        string displayName
        string itemCategoryCode FK
        string baseUnitOfMeasureCode FK
        decimal unitCost
        decimal inventory
    }
    ITEM_CATEGORIES {
        guid id PK
        string code UK
        string displayName
    }
    UNITS_OF_MEASURE {
        guid id PK
        string code UK
        string displayName
    }
    LOCATIONS {
        guid id PK
        string code UK
        string displayName
    }
    ITEM_LEDGER_ENTRIES {
        int entryNo PK
        string itemNo FK
        string locationCode FK
        string entryType "Purchase/Sale/Adj/Transfer"
        date postingDate
        decimal quantity
    }
    VALUE_ENTRIES {
        int entryNo PK
        int itemLedgerEntryNo FK
        string itemNo FK
        decimal costAmountActual
        decimal salesAmountActual
        date postingDate
    }
    TRANSFER_ORDERS {
        string number PK
        string transferFromCode FK
        string transferToCode FK
    }
    PHYSICAL_INVENTORY_ORDERS {
        string number PK
        date postingDate
        string status
    }

    ITEM_CATEGORIES ||--o{ ITEMS : "classifies"
    UNITS_OF_MEASURE ||--o{ ITEMS : "measures"
    ITEMS ||--o{ ITEM_LEDGER_ENTRIES : "movements"
    LOCATIONS ||--o{ ITEM_LEDGER_ENTRIES : "locationCode"
    ITEM_LEDGER_ENTRIES ||--o{ VALUE_ENTRIES : "cost & revenue"
    LOCATIONS ||--o{ TRANSFER_ORDERS : "from / to"
    ITEMS ||--o{ PHYSICAL_INVENTORY_ORDERS : "counted in"
```

---

## 6. Banking, Fixed Assets, Projects & Reference Setup

```mermaid
erDiagram
    BANK_ACCOUNTS {
        guid id PK
        string number UK
        string displayName
        string currencyCode
    }
    BANK_ACCOUNT_LEDGER_ENTRIES {
        int entryNo PK
        string bankAccountNo FK
        date postingDate
        decimal amount
        bool open
    }
    FIXED_ASSETS {
        guid id PK
        string number UK
        string displayName
        string fixedAssetLocationCode FK
    }
    FA_LEDGER_ENTRIES {
        int entryNo PK
        string faNo FK
        date postingDate
        decimal amount
    }
    PROJECTS {
        guid id PK
        string number UK
        string displayName
    }
    JOB_TASKS {
        string jobNo FK
        string jobTaskNo PK
        string description
    }
    JOB_LEDGER_ENTRIES {
        int entryNo PK
        string jobNo FK
        string jobTaskNo FK
        date postingDate
        decimal totalCost
    }
    EMPLOYEES {
        guid id PK
        string number UK
        string displayName
    }
    EXPENSE_REPORTS {
        guid id PK
        string employeeNo FK
        date postingDate
        decimal amount
    }

    BANK_ACCOUNTS ||--o{ BANK_ACCOUNT_LEDGER_ENTRIES : "bank transactions"
    FIXED_ASSETS ||--o{ FA_LEDGER_ENTRIES : "depreciation & disposals"
    PROJECTS ||--o{ JOB_TASKS : "tasks"
    JOB_TASKS ||--o{ JOB_LEDGER_ENTRIES : "costs & revenue"
    EMPLOYEES ||--o{ EXPENSE_REPORTS : "Continia / MS expense"
```

---

## 7. Deduplication Guide — Which Publisher to Prefer

Because the same underlying BC table is exposed **3–5 times** across `API Overview`, pick **one canonical endpoint per table**:

| Logical Table | Prefer This Endpoint | Duplicate Copies to Skip |
|---|---|---|
| `generalLedgerEntries` | `v2.0/generalLedgerEntries` *(already live!)* | `v1.0`, `microsoft/analytics/v1.0`, `wiise/powerBI/v1.0`, `bssiMem`, `bssiICBridge`, `ODataV4/G_LEntries` |
| `accounts` | `v2.0/accounts` *(already live!)* | `v1.0`, `microsoft/analytics`, `bssiICBridge`, `continia/one` |
| `accountingPeriods` | `v2.0/accountingPeriods` *(already live!)* | `reportsFinance/beta` *(only add `bssiMEMAccountingPeriodByEntity` if per-entity period close matters)* |
| `dimensions` | `v2.0/dimensions` *(already live!)* | `v1.0`, `microsoft/analytics`, `wiiseAPI` |
| `dimensionValues` | `v2.0/dimensionValues` *(once `403` fixed)* | Test alternatives only if `v2.0` stays blocked: `bssiDimensionValues`, `powerBiDimensionValues`, `reportsFinance/dimensionValues`, `continia/dimensionValues` |
| `glBudgetEntries` | `microsoft/analytics/v1.0/generalLedgerBudgetEntries` or `wiise/powerBI/v1.0/glBudgetEntries` | `reportsFinance/beta`, `wiiseAPI`, `bssiICBridge`, `ODataV4/G_LBudgetEntries` |
| `vendors` / `customers` / `items` / `locations` | `v2.0/*` | `v1.0`, `microsoft/analytics`, `wiise/*`, `bssiICBridge`, `continia` |
| `purchaseInvoices` + Lines | `v2.0/purchaseInvoices` *(+ `$expand=purchaseInvoiceLines`)* | `v1.0`, `automate`, `wiiseAPI`, `continia`, `ODataV4` |
| `salesInvoices` + Lines | `v2.0/salesInvoices` *(+ `$expand=salesInvoiceLines`)* | `v1.0`, `automate`, `ODataV4` |
| `vendorLedgerEntries` / `customerLedgerEntries` / `bankAccountLedgerEntries` | `microsoft/analytics/v1.0/*` or `wiise/powerBI/v1.0/*` *(not in `v2.0`!)* | `bssiICBridge`, `reportsFinance/beta`, `ODataV4` |
| `itemLedgerEntries` / `valueEntries` | `v2.0/itemLedgerEntries` + `microsoft/analytics/v1.0/itemValueEntries` | `wiise/powerBI`, `ODataV4` |
| `bssiMEMEntitySetup` | `binarystream/bssiMem/v1.0/bssiMEMEntitySetup` | Unique to Binary Stream MEM — official 10-entity master! |
| `exPostedInvoices` *(AP workflow)* | `signupSoftwareAB/exPbi/v1.0/*` | Only needed if tracking ExFlow invoice approval cycle time |
