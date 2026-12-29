# Business Central (Wiise) — Step-by-Step Exploration Guide for Product Owner

**Purpose:** You have access to Banjo's / Saxby Group **Business Central (Wiise)** account. The data engineering team does not have direct UI access. This guide gives you **exact, click-by-click instructions in plain English** to collect everything we need for the next phase of the D365 → Snowflake pipeline.

> [!NOTE]
> **Total time needed:** ~20–30 minutes for Tasks 1, 2, 3, and 5 (and a quick export for Task 4).  
> **Safety note:** Every step in this guide is **read-only** except Task 3 (which tells you what permission to grant or ask your BC admin to grant). Do **not** delete, post, or modify any accounting records.

---

## Quick Map of the 5 Tasks

| # | Task | Where You Look in Business Central | What to Send Back to Data Team |
|---|---|---|---|
| **1** | Get the complete list of endpoints | **Web Services** page + API URL (`api/v2.0` & custom APIs) | Excel/CSV export of **Web Services** + any screenshots/JSON lists |
| **2** | Find where **Budget** data lives | Search **G/L Budgets** + **Web Services** page (filter `Budget`) | Screenshot of **G/L Budgets** + any Web Service/API URL containing `Budget` |
| **3** | Check/fix access to **`dimensionValues`** (`403` error) | **Microsoft Entra Applications** card (our API app) + **Permission Sets** | Screenshot of the app's permission sets + confirmation once updated |
| **4** | Check the ~70 useful endpoints | Same URL / Postman / Excel check sheet (template below) | Filled checklist (or exported list) showing `200` / `403` / `404` & row counts |
| **5** | Find custom endpoints built by **KPMG** | **Extension Management** page + **Web Services** page | Screenshot/export of **Extension Management** (especially KPMG / custom apps) |

---

## Before You Start — Know Your 3 Key Details

Keep these three values handy (from your Business Central URL / admin):
- **Tenant ID** (long GUID like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)
- **Environment name** (for example: `Production`)
- **Company ID / Name** (`Saxby Group`)

In Business Central, there is a **magnifying glass (Search / "Tell me")** icon at the top-right corner (shortcut: **`Alt + Q`**). Every step below uses that search bar.

Also note the **3 types of API URLs** in Business Central:
1. **Standard API `v2.0`:**
   ```text
   https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/api/v2.0/
   ```
2. **Custom API (built by Microsoft partner / KPMG / Wiise):**
   ```text
   https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/api/<publisher>/<group>/<version>/
   ```
3. **OData Web Services (published Pages & Queries):**
   ```text
   https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/ODataV4/
   ```

---

## Task 1 — Get the Complete List of Endpoints

There are **3 places** endpoints can live in Business Central. Please collect **all 3** so we don't miss anything.

### Part 1A — Export the Published Web Services List (Easiest & Most Important)
1. Click the **magnifying glass** (`Alt + Q`) in Business Central.
2. Type **`Web Services`** and click the **Web Services** page.
3. Click the **Export / Share icon** at the top of the table → choose **Open in Excel** (or copy all rows into a spreadsheet).
4. Make sure these columns are included:
   - `Object Type` (`Page`, `Query`, or `Codeunit`)
   - `Object ID`
   - `Service Name`
   - `Published` (`True` / `False`)
   - `OData V4 URL` (this is the exact endpoint URL!)
5. Save the file (e.g. `bc_web_services_list.xlsx`) and share it with the data team.

### Part 1B — Get the List of Standard API `v2.0` Endpoints (Automatic)
- If you can open API URLs in **Postman / Insomnia / PowerShell / curl** using the app credentials (`tenant_id`, `client_id`, `client_secret`), call:
  ```text
  GET https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/api/v2.0/
  ```
- Save the JSON response — it lists every single standard `v2.0` entity set available in this tenant (usually ~150 items).
- *(Optional bonus: also save `GET .../api/v2.0/$metadata` as an XML file — that shows every table and every column name & data type.)*

### Part 1C — Check if Any Custom APIs Exist
- Follow **Task 5** below (Extension Management). Any custom API page published by KPMG or Wiise will have its own `<publisher>/<group>/<version>` URL.

### What to Send Back for Task 1
- `bc_web_services_list.xlsx` (from Part 1A)
- JSON list of standard `v2.0` endpoints (from Part 1B, if you ran it)
- Any custom `<publisher>/<group>/<version>` URLs discovered in Task 5

---

## Task 2 — Find Which Endpoint Has **Budget** Data

**Background:** Standard Business Central API `v2.0` does **not** include a `budgets` endpoint out of the box. We need to check whether Budget data exists in BC today and whether it is already published as a Web Service or custom API.

### Step-by-Step
1. **Confirm Budget data actually exists in Business Central:**
   - Click the **magnifying glass** (`Alt + Q`).
   - Type **`G/L Budgets`** and open the page.
   - Check if there are rows (for example: FY2026 / FY2027 budgets, broken down by G/L Account, Period, Entity, Department, etc.).
   - **Take a screenshot** of the **G/L Budgets** list (names of budgets only is fine) and note whether budgets are broken down by `ENTITY` and `DEPARTMENT`.
2. **Check if a Budget endpoint is already published:**
   - Go back to the **Web Services** page (`Alt + Q` → `Web Services`).
   - Click the **filter / search box** and type **`Budget`**.
   - Check every matching row:
     - Look at `Published` (`True` or `False`).
     - Look at `Service Name` and `OData V4 URL`.
   - **Take a screenshot** of the filtered results (even if it says "0 rows / empty" — that is super useful to know!).
3. **Also check inside the Web Services list for `G/L Budget Entries`:**
   - Clear the filter and search **`Budget`** and **`120`** / **`113`** / **`95`** (if Object ID is visible) or scan for **`G/L Budget Entries`**.
   - If you **do** see a published `OData V4 URL` for Budget → copy that exact URL and send it to us!
   - If you **do NOT** see one → ask your BC Admin / KPMG:
     > *"Can we publish **G/L Budget Entries** (read-only) as an OData V4 Web Service or a custom API page so our data pipeline can pull MTD/YTD budgets?"*
4. **Also check:** Is Banjo's Finance actually maintaining the budget inside BC (`G/L Budgets`), or are they keeping it in **Excel / Power BI / another tool**? *(One quick message to Finance answers this for sure.)*

### What to Send Back for Task 2
- Screenshot of **G/L Budgets** page (does data exist? what names/years?)
- Screenshot of **Web Services** filtered by `Budget` (published URL if any)
- Confirmation from Finance: is BC `G/L Budgets` the official budget, or is Excel the official budget?

---

## Task 3 — How to Get Access for the **`dimensionValues`** Table (`403` Error)

**Background:** Right now our API integration gets **`403 Forbidden`** when calling `companies(<id>)/dimensionValues`. We already work around this for GL entries using `valueDisplayName` inside `DIMENSIONSETLINES`, so **P&L and Balance Sheet are not blocked**, **but** having `dimensionValues` gives us the full master list (including unused/new codes before any GL entry is posted).

### Step-by-Step (For You or Your BC Admin)
1. Click the **magnifying glass** (`Alt + Q`).
2. Type **`Microsoft Entra Applications`** (in older BC versions it may be called **`Azure Active Directory Applications`**).
3. Find the row that matches our data pipeline's **Client ID** (ask the data team if you aren't sure which row is ours — it's the app used by Airbyte / D365 ingestion).
4. Open that application card and look at the **`User Permission Sets`** section (bottom of the page).
5. **Take a screenshot** of all permission sets currently assigned to that app.
6. Notice what permission set is currently assigned (for example: `D365 READ`, `D365 BASIC`, or a custom read-only set).
   - If it is a **custom read-only permission set**, ask your BC Admin to add **Read** permission (`Read Permission = Yes`) on:
     - **Table Data `349` — `Dimension Value`** (and Table Data `348` — `Dimension`, if not already granted)
   - *Important:* Leave **Insert / Modify / Delete = Blank/No** — our pipeline only ever needs **Read-only** access!
7. Click **Save / OK**, wait ~1–2 minutes, and test this URL again:
   ```text
   GET https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/api/v2.0/companies(<company_id>)/dimensionValues
   ```
   - **`200 OK`** = Fixed!
   - **`403 Forbidden`** = Still missing permission on Table Data `349` (`Dimension Value`).

### What to Send Back for Task 3
- Screenshot of the **Microsoft Entra Application** card's `User Permission Sets`
- Confirmation once **Read** permission on Table Data `349` (`Dimension Value`) is added (or if the BC admin says to skip it)

---

## Task 4 — Check the ~70 Potentially Useful Endpoints

Instead of clicking around randomly, use this exact checklist for every endpoint on the lead's list of ~70.

### Step-by-Step
1. **Start with the list of ~70 endpoint names** from the data lead (put them in column A of an Excel / Google Sheet).
2. **For each endpoint**, run a quick read-only `GET` request (just the first 1 row using `?$top=1` so it finishes in <1 second and never overloads Business Central):
   ```text
   GET https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/api/v2.0/companies(<company_id>)/<endpoint_name>?$top=1
   ```
   *(If you want the total row count too, add `&$count=true` — for very large tables like ledger entries, skip `$count=true` if it feels slow.)*
3. **Record these 6 simple columns in your sheet for each endpoint:**

| Column | What to Write | Example |
|---|---|---|
| `Endpoint Name` | Exact name from the list | `purchaseInvoices` |
| `API Path` | `v2.0`, `ODataV4`, or `<publisher>/<group>/<version>` | `v2.0` |
| `Status Code` | `200` (works!), `403` (no permission), `404` (doesn't exist), or other | `200` |
| `Has Data?` | `Yes` (returns ≥1 row) or `No` (empty `value: []`) | `Yes` |
| `Has lastModifiedDateTime?` | `Yes` or `No` (tells us if we can load it incrementally!) | `Yes` |
| `Notes / Sample Fields` | Any useful field seen (e.g. `dimensionSetLines`, `vendorNumber`, `number`) | `Has vendorNumber, postingDate, totalAmountIncludingTax` |

4. **Shortcut (Saves Massive Time!):**
   - If you don't want to test 70 URLs one by one by hand, just send the data team:
     - the **list of ~70 endpoint names**, AND
     - the **`bc_web_services_list.xlsx`** + **`$metadata` XML** from Task 1.
   - We can check schema, existence, and `lastModifiedDateTime` automatically, leaving only actual row-count / `200` vs `403` confirmation!

### What to Send Back for Task 4
- The completed checklist spreadsheet (or `200`/`403`/`404` summary), prioritizing any endpoints returning **`200` + `Has Data = Yes`**.

---

## Task 5 — Where to Look for Custom Endpoints Built by **KPMG**

Partner firms like **KPMG** (and **Wiise**) often add custom Business Central extensions that contain **extra API pages** not found in standard `v2.0`. Those custom endpoints live at:
```text
https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/api/<publisher>/<group>/<version>/
```

Here are the **4 exact places** to check in Business Central:

### Place 1 — Extension Management (Most Important!)
1. Click the **magnifying glass** (`Alt + Q`).
2. Type **`Extension Management`** and open the page.
3. Look at the list of installed extensions — pay close attention to columns:
   - **`Name`**
   - **`Publisher`** (look for **`KPMG`**, **`Wiise`**, **`Banjo`**, **`Saxby`**, or any name that is **NOT** `Microsoft`)
   - **`Version`**
   - **`Published As`** (`PTE` = Per-Tenant Extension / custom code built specifically for Banjo's!)
4. **Take a screenshot or export the entire list to Excel** (`Extension Management` list).
   - *Tip:* Any row where **`Published As` = `PTE`** or **`Publisher` ≠ `Microsoft`** is a prime place KPMG may have added custom API endpoints (such as custom P&L, Budget, Store, or Dimension APIs).

### Place 2 — Web Services Page (Check Custom Published Pages)
1. Go to **Web Services** (`Alt + Q` → `Web Services`).
2. Look for rows with:
   - **`Object ID` in the `50000`–`99999` range** *(in Business Central, numbers `50000–99999` are ALWAYS custom partner-built objects — e.g. built by KPMG!)*
   - OR any `Service Name` starting with KPMG / Banjo / Saxby / Custom prefixes.
3. Every `Published = True` row there already shows its exact **`OData V4 URL`**.

### Place 3 — API Setup / Partner Documentation
1. Click the **magnifying glass** (`Alt + Q`) and search **`API`** — check if there is any custom setup page installed by KPMG or Wiise.
2. Check internal emails/handover docs from KPMG for the exact **`publisher`**, **`group`**, and **`version`** strings (for example: `kpmg/finance/v1.0` or `banjos/reporting/v1.0`).
   - Once we have those 3 words, we can immediately call:
     ```text
     GET https://api.businesscentral.dynamics.com/v2.0/<tenant_id>/<environment>/api/<publisher>/<group>/<version>/$metadata
     ```
     and our existing Airbyte connector will auto-discover every custom table and column automatically!

### Place 4 — Ask KPMG / BC Admin Directly (If Not Visible in UI)
If you see a KPMG extension (`Published As = PTE`) in Extension Management, send them this 2-line question:
> *"We see the `<Extension Name>` extension in Business Central Production. Does it expose any custom API pages (if so, please share the `APIPublisher`, `APIGroup`, `APIVersion`, and entity set names) or any published OData V4 Web Services — especially for **G/L Budgets**, **P&L / Balance Sheet**, or **Dimension Values**?"*

### What to Send Back for Task 5
- Screenshot/Excel export of **Extension Management** (all non-Microsoft / `PTE` rows)
- Any **`Object ID` `50000–99999`** rows found in **Web Services**
- Any `APIPublisher / APIGroup / APIVersion` strings from KPMG handover docs or KPMG support

---

## Simple Checklist Before Sending Results Back

- [ ] **Task 1:** Exported `bc_web_services_list.xlsx` (and optional `v2.0` JSON / `$metadata` XML)
- [ ] **Task 2:** Screenshot of **G/L Budgets** + **Web Services** filtered by `Budget` + confirmation if BC or Excel is the official budget
- [ ] **Task 3:** Screenshot of our app's `User Permission Sets` in **Microsoft Entra Applications** (+ Read access on Table Data `349` `Dimension Value` requested/granted)
- [ ] **Task 4:** Checked ~70 endpoints (or sent the list of 70 for automated verification)
- [ ] **Task 5:** Screenshot/export of **Extension Management** (highlighting non-Microsoft / `PTE` / KPMG extensions) + any `50000–99999` Web Services + any `publisher/group/version` strings
