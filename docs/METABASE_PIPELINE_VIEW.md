# 📋 `METABASE_PIPELINE_VIEW.md`

**Reporting layer specification for `salesforce-pipeline-lead-routing`.** This document exports a `CSV` snapshot of the `Lead` object from the `Salesforce Developer Sandbox`, loads it into `Metabase Cloud`, and builds a seven-card pipeline dashboard from the exact field tokens defined in `DATA_GLOSSARY.md`. It closes gap `GT-10` from `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` and defines step `T9` of the `To-Be` process.

> 📋 **[EXECUTIVE MEMO]**: *`Metabase Cloud` is a web-only tool, so nothing is installed locally. It is **not free**, however. It is offered as a time-limited free trial, which changes the order in which this repository should be completed. Read the Trial Clock section before creating an account.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Gap Closed** | `GT-10` Pipeline visibility |
| **Process Step Defined** | `T9` Pipeline view |
| **Hosting Track** | `Metabase Cloud`, web browser only |
| **Local Software Installed** | None |
| **Data Source** | A `CSV` export of a `Salesforce Reports` tabular report on the `Lead` object |
| **Data Volume** | 4 synthetic leads, the final state defined in `docs/VALIDATION_TEST_MATRIX.md` |
| **Output Artifact** | `assets/metabase_pipeline_view.png` |
| **Authoritative Field Names** | `DATA_GLOSSARY.md` |
| **Companion Files** | `docs/SANDBOX_BUILD_RUNBOOK.md`, `docs/VALIDATION_TEST_MATRIX.md`, `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` |

---

## 🧾 Hosting Decision Record

| Item | Finding |
|:---|:---|
| **Selected Track** | `Metabase Cloud` in the web browser |
| **Is it free?** | **No.** `Metabase Cloud` offers a **14-day free trial** on its paid plans. After the trial it is a paid service. Published monthly prices differ between sources, at roughly 85 to 100 US dollars per month at the time of writing. Confirm the current figure on the `Metabase` pricing page. |
| **What is free** | `Metabase Open Source`, but it is **self-hosted**, which means installing and running it yourself. That conflicts with the no-local-software requirement for this build. |
| **Why a file upload is possible** | `Metabase` has no native `Salesforce` connector, and `CSV` data must live in a database that `Metabase` reads. `Metabase Cloud Storage` provides a built-in store for uploaded spreadsheets, so no separate database is needed. |
| **Unverified** | Whether the trial asks for payment details at signup, what happens automatically on day 15, the price of `Metabase Cloud Storage`, and whether `Storage` is included in the trial |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **"Free web-browser cloud workspace" is not an accurate description of `Metabase Cloud`.** A trial that converts to a paid subscription can generate a charge if it is not cancelled. Check at signup whether payment details are requested, note the trial end date the moment it is shown, and follow the Trial Exit steps below before that date.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The original career blueprint listed `Metabase` as the **Open Source** edition. `Metabase Cloud` is a different deployment of the same product. The repository text says only `Metabase`, so nothing in `README.md` is wrong, but do not describe the build as "open source `Metabase`" anywhere.

### Fallback Options if the Trial Cannot Be Used

| Option | Cost | Consequence |
|:---|:---|:---|
| Self-hosted `Metabase Open Source` | Free | Requires running software yourself. Conflicts with the no-local-software requirement. |
| A different free browser-based BI tool | Free | Breaks the required tool stack for this repository, which names `Metabase`. Needs an explicit decision and edits to `README.md`. |
| Skip the live dashboard and document the queries only | Free | The `T9` step is specified but not demonstrated, and the `assets/metabase_pipeline_view.png` image cannot be produced |

---

## ⏱️ Trial Clock and Order of Operations

The trial clock starts when the account is created. Everything that does not need `Metabase` must be finished first, so the 14 days are spent only on the dashboard.

```text
┌──────────────────────────────────────────────────────────────┐
│  STEP 1 — FINISH THE SALESFORCE BUILD                        │
│  Runbook Phases 0 to 10 complete                             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 2 — FINISH THE TEST MATRIX                             │
│  All 47 cases run, clean-up done                             │
│  Final state: exactly 4 leads                                │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 3 — BUILD THE REPORT AND PREPARE THE CSV               │
│  Phases 1 and 2 of this document                             │
│  No Metabase account exists yet                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 4 — START THE TRIAL AND BUILD IN ONE SITTING           │
│  Phases 3 to 7                                               │
│  Capture the screenshot before the session ends              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 5 — EXIT THE TRIAL                                     │
│  Phase 8: cancel or confirm lapse before the end date        │
└──────────────────────────────────────────────────────────────┘
```

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Starting the trial early wastes it. If the `Salesforce` build is still changing, the exported data will change too, and the dashboard would have to be rebuilt after the instance may have expired.

---

## ✅ Preconditions

| # | Check | Required State |
|:--|:---|:---|
| P1 | Leads in the org | Exactly 4: `PL-000001`, `PL-000002`, `PL-000005`, `PL-000013`. All test leads with a payload ID beginning `PL-9` deleted and emptied from the `Recycle Bin`. |
| P2 | Territory records | 4, all `Is_Active__c` checked |
| P3 | Routing outcome known | `TS-14` has been run, and the branch (A, B, or C) is recorded in the Execution Log. The dashboard card `MB-05` displays whatever ownership actually exists. |
| P4 | Account Size Tier | The four leads show `T3_MID_MARKET`, `T3_MID_MARKET`, `T2_SMB`, and `T3_MID_MARKET` |

> 📌 **[DESIGN OBJECTIVE]**: The dashboard has **four** records because that is all the valid synthetic batch produces. It is a demonstration of the reporting layer and of the field tokens, not an analysis of a pipeline, and the dashboard says so in a text card.

---

## 📤 Phase 1 — Build the `Salesforce` Report and Export the `CSV`

*Plain-language purpose: create a saved report that lists the four leads with exactly the columns the dashboard needs, then download it as a file.*

### 1.1 Create the Report

1. Click the `App Launcher`, search for `Reports`, and open it.
2. Click `New Report`.
3. Select the report type `Leads`, then click `Start Report`.
4. Set the report format to `Tabular` if it is not already.
5. Add the 13 columns below, in this order, using the `Outline` panel.

| # | Column Label in the Report | Source Field |
|:---|:---|:---|
| 1 | `Intake Source Payload ID` | `Intake_Source_Payload_ID__c` |
| 2 | `Lead Owner` | `OwnerId` |
| 3 | `Country` | `Country` |
| 4 | `Employees` | `NumberOfEmployees` |
| 5 | `Account Size Tier` | `Account_Size_Tier__c` |
| 6 | `Country ISO Code` | `Country_ISO_Code__c` |
| 7 | `Billing Currency Code` | `Billing_Currency_Code__c` |
| 8 | `Geographic Territory Code` | `Geographic_Territory_Code__c` |
| 9 | `Sales Territory` | `Sales_Territory__c` |
| 10 | `Intake Region Raw` | `Intake_Region_Raw__c` |
| 11 | `Intake Company Size Raw` | `Intake_Company_Size_Raw__c` |
| 12 | `Intake Currency Raw` | `Intake_Currency_Raw__c` |
| 13 | `Intake Country Raw` | `Intake_Country_Raw__c` |

6. In `Filters`, set `Show Me` to `All leads` and set the date range to `All Time`.
7. Click `Save`, and enter the values below.

| Setting | Entry |
|:---|:---|
| **Report Name** | `Lead Pipeline Snapshot` |
| **Report Unique Name** | `Lead_Pipeline_Snapshot` |
| **Folder** | A private folder |

8. Click `Run`. Confirm the report shows exactly 4 rows.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Do **not** add `Created Date` to the report. Its exported text format depends on the user's locale, and `Metabase` may import it as plain text. No dashboard card in this document uses it.

### 1.2 Export the `CSV`

1. On the report page, open the dropdown beside `Edit` and select `Export`.
2. Select `Details Only`.
3. Set the encoding to `Unicode (UTF-8)` if an encoding option is offered.
4. Set the format to `.csv`.
5. Click `Export`, and save the file as `lead_pipeline_snapshot.csv` outside the repository folder.

---

## 🧹 Phase 2 — Prepare the `CSV` in `VS Code`

1. Open `lead_pipeline_snapshot.csv` in `VS Code`. **Do not open it in a spreadsheet application.**
2. Check the first line. It must be the header line beginning `Intake Source Payload ID`.
3. Check the end of the file. If any lines **after** the fourth data row contain text such as a generated-by notice or a copyright notice, delete those lines. `Metabase` would otherwise read them as data rows.
4. Confirm that exactly 4 data rows remain, beginning `PL-000001`, `PL-000002`, `PL-000005`, and `PL-000013`.
5. Confirm that the `£` character in the `PL-000002` row displays correctly. If it appears garbled, the export encoding was wrong. Re-export with `Unicode (UTF-8)`.
6. Save the file.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The footer behavior of a `Salesforce` report export was not verified while this document was written. Step 3 costs nothing, and skipping it can add junk rows to every chart.

---

## ☁️ Phase 3 — Start the `Metabase Cloud` Trial

1. In a web browser, open the `Metabase` pricing page at `metabase.com/pricing`.
2. Choose the cloud trial that includes `Storage`. The pricing page labels this as using `Metabase` without a database, with a free trial.
3. Create the account with an email address you can open.
4. Read every screen that mentions payment, billing, or the end of the trial. Note whether payment details are requested.
5. When the instance is ready, open the `Metabase` store account and write down the **trial end date**.
6. Log in to the new instance and complete the first-run setup, choosing the option to add data later if you are asked to connect a database.

| Record at Signup | Value Observed |
|:---|:---|
| Were payment details requested? | |
| Trial end date | |
| Was `Storage` included in the trial? | |
| Plan name shown | |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: If the signup flow does not include `Storage`, `CSV` upload may not be available. The `Metabase` documentation describes uploads as requiring either `Storage` or a connected database that supports uploads. Stop and report the situation rather than connecting an external database.

---

## 📥 Phase 4 — Upload the Snapshot

1. In the left navigation of `Metabase`, click `Add data`.
2. Select `Upload a spreadsheet`.
3. Choose `lead_pipeline_snapshot.csv`.
4. Wait for the upload to finish. `Metabase` creates a table and a model from the file.
5. Open the new table and compare it to the Expected Table below.

### Expected Table

| `Metabase` Display Name | Source Field | Expected Type |
|:---|:---|:---|
| `Intake Source Payload ID` | `Intake_Source_Payload_ID__c` | Text |
| `Lead Owner` | `OwnerId` | Text |
| `Country` | `Country` | Text |
| `Employees` | `NumberOfEmployees` | Number |
| `Account Size Tier` | `Account_Size_Tier__c` | Text |
| `Country ISO Code` | `Country_ISO_Code__c` | Text |
| `Billing Currency Code` | `Billing_Currency_Code__c` | Text |
| `Geographic Territory Code` | `Geographic_Territory_Code__c` | Text |
| `Sales Territory` | `Sales_Territory__c` | Text |
| `Intake Region Raw` | `Intake_Region_Raw__c` | Text |
| `Intake Company Size Raw` | `Intake_Company_Size_Raw__c` | Text |
| `Intake Currency Raw` | `Intake_Currency_Raw__c` | Text |
| `Intake Country Raw` | `Intake_Country_Raw__c` | Text |

| Check | Pass Condition |
|:---|:---|
| Row count | 4 |
| `Employees` type | Number, so averages and sums work |
| `Intake Company Size Raw` for `PL-000001` | `51-200` exactly, **not** a date |
| `Intake Currency Raw` for `PL-000002` | `£` |
| `Intake Country Raw` for `PL-000002` | `U.K.`, while `Country` for the same row shows `United Kingdom` |
| `Sales Territory` for `PL-000002` | `Europe, Middle East and Africa`, in a single cell |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Metabase` guesses column types and may rename columns slightly. The display names above are what the upload is expected to show. If a name differs, use the name that appears on screen in every card below, and note the difference in the Known Limits table of your own run.

---

## 📊 Phase 5 — Build the Seven Questions

*Plain-language purpose: each question is one chart or table. Build all seven, save each into a collection named `Lead Pipeline View`, and use the exact titles below.*

### 5.0 Create the Collection

1. Click `New` > `Collection`.
2. Name it `Lead Pipeline View` and save.

### 5.1 Question Specifications

Every question starts from `New` > `Question`, then selecting the uploaded table. The steps use the query builder, so no query language is needed.

#### `MB-01` — Leads by Territory

| Setting | Entry |
|:---|:---|
| **Title** | `Leads by Territory` |
| **Summarize** | `Count of rows` |
| **Group by** | `Geographic Territory Code` |
| **Visualization** | `Bar` |
| **Sort** | Descending by count |

| Expected Result | Count |
|:---|:---|
| `NAM` | 2 |
| `EMEA` | 1 |
| `APAC` | 1 |

`LATAM` does not appear, because no loaded lead belongs to it.

#### `MB-02` — Leads by Size Tier

| Setting | Entry |
|:---|:---|
| **Title** | `Leads by Size Tier` |
| **Summarize** | `Count of rows` |
| **Group by** | `Account Size Tier` |
| **Visualization** | `Bar` |

| Expected Result | Count |
|:---|:---|
| `T3_MID_MARKET` | 3 |
| `T2_SMB` | 1 |

#### `MB-03` — Leads by Billing Currency

| Setting | Entry |
|:---|:---|
| **Title** | `Leads by Billing Currency` |
| **Summarize** | `Count of rows` |
| **Group by** | `Billing Currency Code` |
| **Visualization** | `Bar` |

| Expected Result | Count |
|:---|:---|
| `USD` | 2 |
| `GBP` | 1 |
| `CAD` | 1 |

#### `MB-04` — Size Tier by Territory

| Setting | Entry |
|:---|:---|
| **Title** | `Size Tier by Territory` |
| **Summarize** | `Count of rows` |
| **Group by** | First `Geographic Territory Code`, then `Account Size Tier` |
| **Visualization** | `Bar`, with the stacked option turned on |

| Expected Result | `T3_MID_MARKET` | `T2_SMB` |
|:---|:---|:---|
| `NAM` | 1 | 1 |
| `EMEA` | 1 | 0 |
| `APAC` | 1 | 0 |

#### `MB-05` — Routing Check

*Compares each lead's actual owner to the owner the routing design expects.*

| Setting | Entry |
|:---|:---|
| **Title** | `Routing Check` |
| **Columns to keep** | `Intake Source Payload ID`, `Geographic Territory Code`, `Lead Owner` |
| **Custom Column 1, name** | `Expected Owner` |
| **Custom Column 1, expression** | `concat("Lead Queue ", [Geographic Territory Code])` |
| **Custom Column 2, name** | `Routing Check` |
| **Custom Column 2, expression** | `case([Lead Owner] = concat("Lead Queue ", [Geographic Territory Code]), "Match", "Mismatch")` |
| **Sort** | Ascending by `Intake Source Payload ID` |
| **Visualization** | `Table` |

| `Intake Source Payload ID` | `Geographic Territory Code` | `Expected Owner` | `Routing Check` if routing worked |
|:---|:---|:---|:---|
| `PL-000001` | `NAM` | `Lead Queue NAM` | `Match` |
| `PL-000002` | `EMEA` | `Lead Queue EMEA` | `Match` |
| `PL-000005` | `NAM` | `Lead Queue NAM` | `Match` |
| `PL-000013` | `APAC` | `Lead Queue APAC` | `Match` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **This card reports the truth, not the design.** If `TS-14` ended in branch C, meaning routing did not run, every row will show `Mismatch`, and `Lead Owner` will show a person instead of a queue. That is a correct and valuable result. Do not edit data or the expression to make the card show `Match`. The expected owner text is the queue **label** (`Lead Queue NAM`), which is what the report exports, and not the API name (`Lead_Queue_NAM`).

#### `MB-06` — Routing Exceptions

| Setting | Entry |
|:---|:---|
| **Title** | `Routing Exceptions` |
| **Filter** | Custom expression: `[Lead Owner] != concat("Lead Queue ", [Geographic Territory Code])` |
| **Summarize** | `Count of rows` |
| **Visualization** | `Number` |

| Routing Outcome | Expected Value |
|:---|:---|
| Routing worked on all four leads | 0 |
| Routing did not run | 4 |

#### `MB-07` — Raw Value to Translated Token Audit

*Shows, for each lead, what the form sent and what the system now holds. This is the visible evidence for Skill 1.*

| Setting | Entry |
|:---|:---|
| **Title** | `Raw Value to Translated Token Audit` |
| **Columns to keep** | `Intake Source Payload ID`, `Intake Country Raw`, `Country`, `Country ISO Code`, `Intake Region Raw`, `Geographic Territory Code`, `Intake Company Size Raw`, `Employees`, `Account Size Tier`, `Intake Currency Raw`, `Billing Currency Code` |
| **Sort** | Ascending by `Intake Source Payload ID` |
| **Visualization** | `Table` |

| `Intake Source Payload ID` | `Intake Country Raw` | `Country` | `Country ISO Code` | `Intake Region Raw` | `Geographic Territory Code` | `Intake Company Size Raw` | `Employees` | `Account Size Tier` | `Intake Currency Raw` | `Billing Currency Code` |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| `PL-000001` | `United States` | `United States` | `US` | `North America` | `NAM` | `51-200` | 51 | `T3_MID_MARKET` | `USD` | `USD` |
| `PL-000002` | `U.K.` | `United Kingdom` | `GB` | `Europe` | `EMEA` | `~120 employees` | 120 | `T3_MID_MARKET` | `£` | `GBP` |
| `PL-000005` | `CA` | `Canada` | `CA` | `North America` | `NAM` | `11-50` | 11 | `T2_SMB` | `C$` | `CAD` |
| `PL-000013` | `Japan` | `Japan` | `JP` | `Asia` | `APAC` | `51-200` | 51 | `T3_MID_MARKET` | `USD` | `USD` |

---

## 🖼️ Phase 6 — Build the Dashboard

1. Click `New` > `Dashboard`.
2. Name it `Lead Pipeline View: Synthetic Batch 01` and save it in the `Lead Pipeline View` collection.
3. Click `Edit`, then add a **text card** at the top and enter the three lines below exactly.

```text
Synthetic data. 4 records. Not a real pipeline.
Snapshot from a Salesforce report export. Not a live feed.
Fields and tokens are defined in DATA_GLOSSARY.md.
```

4. Add the seven questions and arrange them as shown.

| Dashboard Row | Left Position | Right Position |
|:---|:---|:---|
| 1 | Text card, full width | none |
| 2 | `MB-01` Leads by Territory | `MB-02` Leads by Size Tier |
| 3 | `MB-03` Leads by Billing Currency | `MB-04` Size Tier by Territory |
| 4 | `MB-06` Routing Exceptions | `MB-05` Routing Check |
| 5 | `MB-07` Raw Value to Translated Token Audit, full width | none |

5. Click `Save`.

---

## 🧾 Phase 7 — Verify and Capture the Evidence

### 7.1 Verification Checklist

| # | Check | Pass Condition |
|:--|:---|:---|
| 1 | Counts in `MB-01` | `NAM` 2, `EMEA` 1, `APAC` 1 |
| 2 | Counts in `MB-02` | `T3_MID_MARKET` 3, `T2_SMB` 1 |
| 3 | Counts in `MB-03` | `USD` 2, `GBP` 1, `CAD` 1 |
| 4 | Stacked chart in `MB-04` | Matches the table in `MB-04` |
| 5 | `MB-05` rows | 4 rows, matching the `Expected Owner` column. `Routing Check` matches the real routing outcome. |
| 6 | `MB-06` value | 0 if routing worked, 4 if it did not |
| 7 | `MB-07` rows | Match the table in `MB-07` character for character, including `£` and `~120 employees` |
| 8 | Disclaimer | The three-line text card is present |
| 9 | Totals agree | The counts in `MB-01`, `MB-02`, and `MB-03` each sum to 4 |

### 7.2 Capture the Screenshot

1. Open the saved dashboard in view mode.
2. Capture one screenshot showing the whole dashboard, including the disclaimer text card. If it does not fit in one screen, zoom the browser out until it does.
3. Save it as `metabase_pipeline_view.png` inside the `assets/` folder of the repository.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Capture the screenshot **during the same session** in which the dashboard is built, and well before the trial end date. After the trial ends, the instance and the dashboard may no longer be accessible, and this image becomes the only evidence that the reporting layer was built.

### 7.3 Preserve the Logic

The question definitions in Phase 5 are the reproducible record. Keep them in this document. They are the part of the work that survives the instance.

---

## 🚪 Phase 8 — Trial Exit

1. Open the `Metabase` store account.
2. Find the instance and the plan or trial status.
3. Cancel the trial or subscription using the cancel option in the store account, so no charge can occur. The `Metabase` documentation describes cancelling a plan or trial from the store account.
4. Confirm that the status changes to cancelled, or that an email confirms it.
5. Record the date of cancellation.

| Record at Exit | Value Observed |
|:---|:---|
| Cancellation date | |
| Confirmation received | |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Do not rely on the trial "expiring by itself". Whether it does is unverified. Cancel explicitly, and confirm.

---

## 🧮 Optional SQL Equivalents

The questions above need no query language. If the native query editor is preferred, `Metabase Cloud Storage` stores uploaded data in `ClickHouse`, so queries must use `ClickHouse` syntax. The table name is created by `Metabase` from the uploaded file and was not verified. Read the real name from the data reference panel in the query editor and use it in place of `lead_pipeline_snapshot` in the examples below.

```sql
SELECT "Geographic Territory Code", count(*) AS leads
FROM lead_pipeline_snapshot
GROUP BY "Geographic Territory Code"
ORDER BY leads DESC;
```

```sql
SELECT count(*) AS routing_exceptions
FROM lead_pipeline_snapshot
WHERE "Lead Owner" != concat('Lead Queue ', "Geographic Territory Code");
```

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Metabase` may store column names in a different form from the display names, such as lowercase with underscores. If a query fails with an unknown column, check the real column names in the data reference panel.

---

## 🧭 Traceability Matrix

| Card | Fields Used | Glossary Group | Purpose |
|:---|:---|:---|:---|
| `MB-01` | `Geographic_Territory_Code__c` | Group C | Distribution across the four territory tokens |
| `MB-02` | `Account_Size_Tier__c` | Group C, `Formula-Derived` | Distribution across the four size tiers |
| `MB-03` | `Billing_Currency_Code__c` | Group C | Distribution across the seven currency tokens |
| `MB-04` | `Geographic_Territory_Code__c`, `Account_Size_Tier__c` | Group C | Combined classification |
| `MB-05` | `OwnerId`, `Geographic_Territory_Code__c`, `Intake_Source_Payload_ID__c` | Groups A, B, C | Routing evidence per lead |
| `MB-06` | `OwnerId`, `Geographic_Territory_Code__c` | Groups A, C | Routing exception count |
| `MB-07` | Raw fields (Group B) and translated fields (Groups A and C) | Groups A, B, C | Visible raw-to-translated audit trail |

---

## 🚧 Known Limits

| # | Limit | Consequence |
|:--|:---|:---|
| 1 | The dashboard shows 4 records | Distributions are illustrative. No conclusion about a pipeline can be drawn from them. |
| 2 | The data is a snapshot | There is no live feed and no movement over time. `Lead Status` and `Created Date` are excluded, so nothing shows pipeline progression. |
| 3 | `Metabase Cloud` is a time-limited trial | The live dashboard will not persist. The screenshot and the question definitions are the durable record. |
| 4 | Trial terms are unverified | Payment details at signup, automatic conversion on expiry, and the price and inclusion of `Storage` were not confirmed |
| 5 | `Metabase` menu names were not verified against the current interface | Labels such as `Add data`, `Upload a spreadsheet`, and `New` > `Question` come from documentation and search results and may differ |
| 6 | The report export footer behavior is unverified | Phase 2, step 3 handles it |
| 7 | The ownership display in the exported report is unverified | If a queue-owned lead exports its owner differently from `Lead Queue NAM`, `MB-05` and `MB-06` will show false mismatches, and the expression must be adjusted to match the exported text |
| 8 | Uploaded column types are guessed by `Metabase` | Phase 4 checks them |
| 9 | Custom-expression syntax was not tested in the current `Metabase` release | If an expression is rejected, use the optional SQL equivalents |
| 10 | The pipeline view has no filter or date control | Not needed for 4 records |

---

## 🔁 Hand-Off

| Next Item | What It Consumes From This Document |
|:---|:---|
| `README.md` | The image `assets/metabase_pipeline_view.png` and the statement that the reporting layer is a snapshot view |
| Local assembly guide | The rule that working `CSV` files such as `lead_pipeline_snapshot.csv` stay outside the repository, and the final list of `assets/` images |
