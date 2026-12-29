# Business Central (Wiise) — Discovery Findings from Lead Exports

Complete analysis of the **4 exports + 2 screenshots** received from the Lead on **2026-12-29**:
- `API Overview` (**652** endpoints across standard, Microsoft, Wiise, Binary Stream MEM, Continia, ExFlow)
- `Web Services` (**172** published `ODataV4` / `SOAP` objects)
- `Installed Extensions` (**99** extensions)
- `Budget Matrix` (**358** G/L account rows × Jan–Dec 2026)
- Screenshots: `G/L Budgets` (`DEFAULT`) and `Extension Settings` (`Banjo's` by `KPMG Australia`)

---

## Key Tenant Details (Confirmed)

| Field | Value |
|---|---|
| **Tenant ID** | `0d24da6b-5305-4b1c-a216-388a2b4537b9` |
| **Environment** | `Production` |
| **Company Name** | `Saxby Group` |
| **Company ID** | `93fbd6c7-d362-f011-8eed-6045bde66221` |

---

## 1. Big Discoveries

### A. Why `ENTITY` Holds 10 Legal Entities (Mystery Solved!)
`Installed Extensions` shows **`Multi-Entity Management (AU/NZ)`** by **`Binary Stream Software Inc.`** (`v1.1.170.0`) + **`Wiise MEM Helper AU`**.
- That is **why** all 10 legal entities (`BAPL`, `CORP`, `BRIV`, `MSFT`, `BBSC`, `BFIT`, `BAYF`, `SFPL`, `BFIN`, `BHUT`) live inside a **single** Business Central company (`Saxby Group`) separated by the `ENTITY` dimension!
- Binary Stream also exposes **`binarystream/bssiMem/v1.0/bssiMEMEntitySetup`** and **`bssiMEMAccountingPeriodByEntity`** — useful to pull the official entity master table cleanly!

### B. KPMG Extension (`Banjo's` PTE) Has **ZERO** Exposed APIs
- Row 8 of `Installed Extensions`: **`Banjo's`** | Publisher: **`KPMG Australia`** | Version: **`26.5.0.3`** | `Is Installed = 1` | `Source = Yes` | **`Published As = PTE`**.
- Extension Settings screenshot confirms `Allow Debugging = Off`, `Allow Download Source = Off`, `Source In Symbols Download = Off`.
- In `API Overview` (652 rows): **0 endpoints** from `KPMG` or `Banjo's`.
- In `Web Services` (172 rows): **0 custom `50000–99999` objects**.
- **Conclusion:** KPMG's PTE contains no published API/OData pages today (still worth a 1-line check with KPMG just to confirm).

### C. Budget Data: **7+ Endpoints Exist, BUT `Budget Matrix` Is All `0.00`!**
- `G/L Budgets` screenshot shows **only 1 budget**: **`DEFAULT` ("Default Budget")**, with:
  - `Global Dimension 1 Code = ENTITY`
  - `Global Dimension 2 Code = DEPARTMENT`
  - `Budget Dimension 1–4 = blank`
- `Budget Matrix` export (**358 rows, Jan–Dec 2026**) has **`0.00` on EVERY single row and month!**
- **What this means:** We do **not** have a technical API blocker for budgets anymore — **there are 8 ready-made budget endpoints below** — the blocker is **data**: Finance has not loaded budget numbers into BC's `DEFAULT` budget (or keeps them in Excel).

**All Budget endpoints already exposed in this tenant:**
| Source / API Path | Entity / Service Name | Type / ID |
|---|---|---|
| `microsoft/analytics/v1.0` | `generalLedgerBudgetEntries` / `generalLedgerBudgets` | Query `36960` / `36961` |
| `microsoft/reportsFinance/beta` | `generalLedgerBudgetEntries` / `generalLedgerBudgets` | Query `30305` / Page `30305` |
| `wiise/powerBI/v1.0` | `glBudgetEntries` | Query `16034415` |
| `wiise/wiiseAPI/v1.1` | `powerBiBudgetEntries` | Page `16034758` |
| `binarystream/bssiICBridge/v1.0` | `BssiGetGLBudgetEntries` | Query `70210876` |
| `ODataV4` Web Service | `G_LBudgetEntries` / `Power_BI_GL_BudgetedAmount` | Query `270` / `58` |

### D. Bonus Goldmine: `Budget Matrix` Reveals the P&L Account Structure!
The 358 rows in `Budget Matrix` map out Banjo's exact 5-digit P&L hierarchy:
- **`40000`–`49999` — Revenue:**
  - `40010`–`40015`: Retail Sales, GST Free, Web Orders, Sales over/under, ViP Discount, Uber Eats / DoorDash Service Fees
  - `41100`–`41205`: Franchise royalties & fees
  - `41301`–`41350`: Interest income *(exclude from `% of Sales`)*
  - `41700`–`41804`: BTill POS, Screen/Menu/Online Ordering fees, Marketing Income
  - `42000`–`42999`: Property Revenue (rent income)
  - `49000`–`49199`: Other Income *(exclude from `% of Sales`)*
- **`50000`–`50999` — Cost of Sales:** Opening/Closing stock, Flour, Ingredients, Resale goods, Inventory Adjustment
- **`52000`–`52199` — Payroll Expenses:** Bakers, Sales staff, Store cleaning (base, overtime, penalty, leave, workers comp)
- **`53000`–`53999` — Other Direct Costs:** Electricity, Royalties, Freight, Packaging, Superannuation, R&M
- **`54000`–`54999` — Overheads:** Advertising, Insurance, Rent, IT, Admin wages, Travel, Subcontractors
- **`60000`–`64999` & `91000`–`91999` — Post EBITDA:** Interest, Depreciation, Tax, Distributions, Dividends, Store Disposals

### E. Alternative `dimensionValues` Endpoints Already Exposed
In addition to standard `v2.0/dimensionValues` (`403`), these **5** alternatives exist (may share Table Data `349` permissions — test with API credentials):
1. `binarystream/bssiMem/v1.0` → `bssiDimensionValues` (Page `70210888`)
2. `wiise/wiiseAPI/v1.1` → `powerBiDimensionValues` (Page `16034756`)
3. `microsoft/reportsFinance/beta` → `dimensionValues` (Page `30302`)
4. `continia/one/v1.0` → `dimensionValues` (Page `6251187`)
5. `ODataV4` Web Service → `CS_DimensionValues` (Page `6086014`)

---

## 2. Full API Inventory Summary (652 Endpoints)

| Publisher / Group | Count | Highlights |
|---|---:|---|
| Standard `v2.0` | **144** | Core ERP (`accounts`, `generalLedgerEntries`, `vendors`, `customers`, `items`, `purchaseInvoices`, `salesInvoices`, `itemLedgerEntries`, `bankAccounts`, `fixedAssets`, `locations`) |
| Standard `v1.0` / `beta` | **46** | Legacy duplicates of `v2.0` — prefer `v2.0` |
| `microsoft/analytics/v1.0` (PBI) | **105** | **Huge analytics set!** `generalLedgerBudgetEntries`, `dimensionSetEntries`, `dynamicDimensions`, `customerLedgerEntries`, `vendorLedgerEntries`, `itemLedgerEntries`, `purchaseInvoiceLines`, `salesInvoiceLines`, `valueEntries` |
| `continia/one/v1.0` | **55** | AP Document Capture & Expense Management (`postedPurchaseInvoices`, `expenses`, `approvalEntries`, `dimensionValues`) |
| `microsoft/expense/beta` | **54** | Expense reports & policies |
| `binarystream/bssiICBridge/v1.0` | **35** | Intercompany Bridge (`BssiGetGLBudgetEntries`, `BssiGetGLEntries`, `BssiGetVendors`, `BssiGetBankAccounts`) |
| `signupSoftwareAB/*` (ExFlow) | **32** | AP Automation (`exPostedInvoices`, `exImportedInvoicesWithLines`, `auditLog/changes`) |
| `wiise/powerBI/v1.0` | **29** | Wiise BI queries (`glBudgetEntries`, `bankAccountLedgerEntries`, `itemLedgerEntries`, `valueEntries`, `purchaseOrders`) |
| `microsoft/automation/*` | **26** | Users, permissions, extensions, config packages |
| `binarystream/bssiMem/v1.0` | **25** | **Multi-Entity Management (`bssiMEMEntitySetup`, `bssiMEMAccountingPeriodByEntity`, `bssiDimensionValues`, `bssiGeneralLedgerEntries`)** |
| `microsoft/intercompany/v1.0` | **18** | Standard intercompany setup & transactions |
| `wiise/wiiseAPI/v1.1` | **16** | `powerBiBudgetEntries`, `powerBiDimensionValues`, `wiisepurchaseinvoices` |
| `microsoft/subsBilling/v1.0` | **16** | Subscription billing contracts & deferrals |
| `microsoft/reportsFinance/beta` | **15** | Finance reporting (`dimensionValues`, `generalLedgerBudgetEntries`, `generalLedgerEntries`, `businessUnits`) |
| `microsoft/sustainability/v1.0` | **9** | ESG / Sustainability |
| `microsoft/cloudMigration/v1.0` | **6** | Migration metadata (not needed) |
| `microsoft/edocument/v1.0` | **5** | E-invoicing |
| `wiise/kbiz/v1.0` | **4** | Bank feed / Azure / Wiise panel setup |
| `microsoft/reportInbox/v1.0` | **4** | Report inbox files |
| `microsoft/runtime/beta` | **3** | `apiRoutes`, `webhookLogs`, `webhookSupportedResources` |
| `microsoft/automate/v1.0` | **2** | `postedPurchaseInvoices`, `postedSalesInvoices` |
| `microsoft/admin`, `dataverse`, `powerbi` | **3** | Misc metadata |

---

## 3. What Is **Still Missing** (Only 3 Small Items)

1. **Guide 3B — Permissions (`403` on `dimensionValues`):**
   - No screenshot of **`User Permission Sets`** on our **`Microsoft Entra Applications`** card yet.
   - No confirmation yet that **Read** permission on **Table Data `349` (`Dimension Value`)** was added.
2. **Budget data confirmation from Finance:**
   - `Budget Matrix` is **`0.00`** for every row in Jan–Dec 2026 under `DEFAULT`.
   - Ask Finance: *Are official budgets kept in Excel / another tool, not yet imported into BC, or under a different date range?*
3. **Optional 1-line check with KPMG:**
   - Confirm that the `Banjo's` PTE (`KPMG Australia`, `v26.5.0.3`) has no unpublished/hidden API endpoints (since 0 appear in `API Overview` and `Web Services`).
