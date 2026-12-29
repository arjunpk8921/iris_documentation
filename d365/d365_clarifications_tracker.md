# D365 Business Central — Clarifications Tracker

Single tracker for open questions that need answers from the **Data Lead** (and escalate to **Banjo's Finance** if the Lead cannot confirm).

When an item is answered, move its row from **Pending** to **Resolved** with the decision, owner, and date.

---

## Pending

| ID | Topic | Question / Clarification Needed | Ask First | Escalate To | Needed For |
|---|---|---|---|---|---|
| `Q-01` | Account mapping (`report_row`) | Please share the mapping from 5-digit D365 account codes → executive P&L and Balance Sheet rows, and specify which income accounts count as **Sales** vs **Misc / Interest** (for `% of Sales`). | Lead | Finance | Phase 4 P&L & Balance Sheet |
| `Q-02` | Budget source | **Discovery (2026-12-29):** 8 budget endpoints are already exposed in BC (`microsoft/analytics/v1.0/generalLedgerBudgetEntries`, `wiise/powerBI/v1.0/glBudgetEntries`, `wiise/wiiseAPI/v1.1/powerBiBudgetEntries`, etc.), **BUT `G/L Budgets` (`DEFAULT`) is `0.00` across all 358 rows for Jan–Dec 2026.** Confirm: are official budgets kept in Excel/another tool, or pending import into BC? | Lead | Finance | Phase 4 P&L (`mtd_budget`, `ytd_budget`) |
| `Q-03` | FY2025 prior-year GL history | `MIN(POSTINGDATE)` in `GENERAL_LEDGER_ENTRIES` is `2025-07-01` (FY2026 only). Where do FY2025 prior-year comparison numbers live — an older system, pending migration to BC, or historical BTIL reports? | Lead | Finance | Phase 3 / 4 YoY & Prior Year columns |
| `Q-04` | Future-dated GL entries (`2027-05-01`) | GL contains entries dated after today up to `2027-05-01`. Are these scheduled prepayments/depreciation/recurring journals, and is `posting_date <= period_end_date` the exact cutoff rule for both P&L and Balance Sheet? | Lead | Finance | Phase 3 `fact_d365_pnl_month` & `fact_d365_balance_sheet_period` |
| `Q-05` | GL sign convention | Confirm expected display sign for `Income`, `Cost of Goods Sold`, `Expense`, `Assets`, `Liabilities`, and `Equity` (e.g., `debit - credit`, or multiply `Income` / `Liabilities` / `Equity` by `-1` so values display positive). | Lead | Finance | Phase 3 P&L & Balance Sheet |
| `Q-06` | Company / store scope | `COMPANIES` returns 1 row (`Saxby Group`). All 10 `ENTITY` values are corporate/trust/property entities (plus possibly `BRIV` / `BBSC`). Confirm whether D365 is corporate + company-owned entities only (not franchisees). | Lead | Finance | Cross-source totals & `dim_store` joins |
| `Q-07` | Store mapping (`ENTITY` vs `DEPARTMENT`) | **Verified in Snowflake:** `ENTITY` has 10 legal/trust/property entities (not stores, except possibly `BRIV` / `BBSC`). **`DEPARTMENT` is a mix:** actual retail store names (`CAMPBELL TOWN`, `SORELL`, `LAUNCESTON`, `HOBART`, `SALAMANCA`, etc. — 9k–27k GL rows each) **mixed with** corporate departments (`ADMINISTRATION`, `IT`, `MARKETING`, `PROCUREMENT`, `INCOME`, `DIRECTORS`, `OPERATIONS`) and properties (`GALLERIA` / Salamanca Hotel, etc.). Confirm: (a) full list of `DEPARTMENT` values that map to retail stores (`dim_store`), (b) whether `BRIV` (`Banjo's Riverside`) and `BBSC` (`Blackmans Bay Shopping Centre`) in `ENTITY` are also stores, and (c) how to treat `PROJECT` (53 total rows across `DEPARTMENT` + `PROJECT`). | Lead | Finance | `xref_store` `'D365'` integration |
| `Q-08` | `dimensionValues` (`403` permission) | Still pending from Guide 3B: need screenshot of `User Permission Sets` on our **`Microsoft Entra Applications`** card + confirmation once **Read** permission on Table Data `349` (`Dimension Value`) is granted. *(5 alternative `dimensionValues` endpoints also exist under `bssiMem`, `wiiseAPI`, `reportsFinance`, `continia`, `CS_DimensionValues` — test once ready.)* | Lead | BC Admin | Phase 4 / `d365.yml` cleanup |
| `Q-09` | Custom `Microsoft.NAV.*` enums | When a custom BC API introduces a new `<EnumType>`, should we keep adding `target_type: string` manually in `airbyte/d365_bc_dynamic_manifest.yaml`, or auto-map missing `<EnumType>` entries to `string` during `provision_connection`? *(Unknown `Edm.*` types still fail loudly.)* | Lead | — | Future custom BC APIs |
| `Q-10` | Next BC API `v2.0` endpoints | After Phase 3 GL marts, which domain group should we add next (`master`: `vendors`/`customers`/`items`/`bankAccounts`, `purchasing`: `purchaseInvoices`, `sales`: `salesInvoices`, `inventory`: `itemLedgerEntries`)? | Lead | Finance | Post-Phase 3 roadmap |
| `Q-11` | Relationship to BTIL Excel P&L/BS | Should `fact_d365_pnl_month` and `fact_d365_balance_sheet_period` sit alongside `fact_profit_and_losses` / `fact_balance_sheet`, or replace them for Saxby Group stores? | Lead | Finance | Marts & reporting layer |

---

## Resolved

| ID | Topic | Question | Solution / Decision | Answered By | Date |
|---|---|---|---|---|---|
| — | — | *(Move clarified items here from Pending.)* | — | — | — |
