# 📋 `SALESFORCE_DASHBOARD_VIEW.md`

**Reporting layer specification and build record for `salesforce-pipeline-lead-routing`.** This document builds a six-row pipeline dashboard inside the `Salesforce Developer Edition` org itself, from saved `Salesforce Reports` on the `Lead` object and the exact field tokens defined in `DATA_GLOSSARY.md`. It closes gap `GT-10` from `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` and defines step `T9` of the `To-Be` process.

> 📋 **[EXECUTIVE MEMO]**: *The dashboard was built natively in `Salesforce`, with no second tool, no export and no payment details. It is live only while the org exists, and only for someone who is logged in to it. The two screenshots in `assets/` and the widget definitions in this document are the permanent record. Nothing in this repository claims that a reader can open the dashboard from a link.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Gap Closed** | `GT-10` Pipeline visibility |
| **Process Step Defined** | `T9` Pipeline view |
| **Hosting Track** | Native `Salesforce Reports` and `Salesforce Dashboards` in the same `Salesforce Developer Edition` org |
| **Local Software Installed** | None |
| **Data Source** | Six saved reports on the `Lead` object. No `CSV` export is involved. |
| **Data Volume** | 4 synthetic leads, the final state defined in `docs/VALIDATION_TEST_MATRIX.md` |
| **Output Artifacts** | `assets/salesforce_pipeline_dashboard.png` (full dashboard) and `assets/salesforce_pipeline_dashboard_overview.png` (header and four charts, for the `README.md`) |
| **Authoritative Field Names** | `DATA_GLOSSARY.md` |
| **Companion Files** | `docs/SANDBOX_BUILD_RUNBOOK.md`, `docs/VALIDATION_TEST_MATRIX.md`, `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` |
| **Capture Date** | 2026-12-10. The dashboard header reads `As of Dec 10, 2026, 12:04 PM`. |

> 📌 **[NAMING NOTE]**: This repository refers to the `Salesforce Developer Edition` org as the `Salesforce Developer Sandbox`, as explained in the terminology note in `README.md`. This document says `Developer Edition org` where the distinction matters, because the lifetime of the dashboard depends on it.

---

## 🧾 Hosting Decision Record

| Item | Finding |
|:---|:---|
| **Selected Track** | Native `Salesforce Dashboards` in the `Salesforce Developer Edition` org |
| **Cost** | No cost beyond the free `Developer Edition` org |
| **Why this track** | The data already lives in the org. Each widget reads a saved report, so there is no export, no second account and no copy of the data to keep in step. |
| **What was tried first** | `Metabase Cloud`. The signup flow rejected a personal, non-work email address, and the trial required a payment card, which was not available. **No account was created, no trial was started and nothing was charged.** |
| **Open-source alternative** | `Metabase Open Source` is free but must be self-hosted. That conflicts with the no-local-software rule for this build. |
| **Considered and held back** | `Looker Studio` (formerly `Data Studio`). It is free, but the data would first have to leave `Salesforce` through an export or a connector. Kept as a fallback only. It was not used. |
| **Consequence of the choice** | The dashboard exists only inside the org. See the Known Limits table for what that means for permanence. |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **Do not call this dashboard "live" without a qualifier.** It reads current report data only while the org exists, and only a logged-in user of that org can open it. The honest description is: *built as a native `Salesforce` dashboard on a `Developer Edition` org that may later be deleted. The screenshots are the permanent evidence.*

> 📌 **[CHANGE NOTE]**: Earlier drafts of this repository specified a `Metabase Cloud` dashboard fed by a `CSV` snapshot. That route was abandoned for the reasons above, and every reference to it has been replaced. The seven card specifications were carried over as seven widget specifications (`DB-01` to `DB-07`), and `DB-05` and `DB-07` changed shape because of platform limits, described under `DB-05` and `DB-07` in Phase 4.

---

## ✅ Preconditions

| # | Check | Required State |
|:--|:---|:---|
| P1 | Leads in the org | Exactly 4: `PL-000001`, `PL-000002`, `PL-000005`, `PL-000013`. All test leads with a payload ID beginning `PL-9` deleted and emptied from the `Recycle Bin`. |
| P2 | Territory records | 4, all `Is_Active__c` checked |
| P3 | Routing outcome known | `TS-14` has been run. The recorded branch is A: ownership was assigned at load. Widget `DB-05` displays whatever ownership actually exists. |
| P4 | Account Size Tier | The four leads show `T3_MID_MARKET`, `T3_MID_MARKET`, `T2_SMB`, and `T3_MID_MARKET` |

> 📌 **[DESIGN OBJECTIVE]**: The dashboard has **four** records because that is all the valid synthetic batch produces. It demonstrates the reporting layer and the field tokens. It is not an analysis of a pipeline, and a note on the dashboard itself says so.

---

## 🗂️ Phase 1 — Build the Base Report

*Plain-language purpose: create one saved report that lists the four leads with every column the dashboard needs. Three of the eight widgets, the routing check table and the two audit tables, read it directly.*

1. Click the `App Launcher`, search for `Reports`, and open it.
2. Click `New Report`.
3. Select the report type `Leads`, then click `Start Report`.
4. Set the report format to `Tabular`.
5. Add the 13 columns below, in this order, using the `Outline` panel.

| # | Column Label in the Report | Source Field |
|:---|:---|:---|
| 1 | `Intake Source Payload ID` | `Intake_Source_Payload_ID__c` |
| 2 | `Lead Owner` | `OwnerId` |
| 3 | `Country` | `Country` |
| 4 | `No. of Employees` | `NumberOfEmployees` |
| 5 | `Account Size Tier` | `Account_Size_Tier__c` |
| 6 | `Country ISO Code` | `Country_ISO_Code__c` |
| 7 | `Billing Currency Code` | `Billing_Currency_Code__c` |
| 8 | `Geographic Territory Code` | `Geographic_Territory_Code__c` |
| 9 | `Sales Territory` | `Sales_Territory__c` |
| 10 | `Intake Region Raw` | `Intake_Region_Raw__c` |
| 11 | `Intake Company Size Raw` | `Intake_Company_Size_Raw__c` |
| 12 | `Intake Currency Raw` | `Intake_Currency_Raw__c` |
| 13 | `Intake Country Raw` | `Intake_Country_Raw__c` |

6. In `Filters`, set `Show Me` to `All leads` and the date range to `All Time`.
7. Click `Save`, and enter the values below.

| Setting | Entry |
|:---|:---|
| **Report Name** | `Lead Pipeline Snapshot` |
| **Report Unique Name** | `Lead_Pipeline_Snapshot` |
| **Folder** | `Private Reports` |

8. Click `Run`. Confirm 4 rows and a total of 233 for `No. of Employees` (51 + 120 + 11 + 51).

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The employee column label in the report is **`No. of Employees`**, not `Employees`. Earlier drafts of this repository used the shorter label. Use the label that appears on screen.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Show Me` must be `All leads`. With the default `My leads`, leads owned by a queue do not appear, and the routing widgets show nothing.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Build the other reports as copies of this one, and **never edit this report after copying**. `DB-05` and the two `DB-07` audit tables read it unchanged. In the recorded run it was re-checked after the other reports were built: 13 columns, 4 rows, total 233.

---

## 📊 Phase 2 — Build the Chart Reports

*Plain-language purpose: a chart widget cannot read a plain list. It needs a report that counts leads under a heading. Build four small counting reports.*

For each report: click `New Report`, select `Leads`, click `Start Report`, set `Show Me` to `All leads`, add the grouping in the table below, then `Save` with the name shown, in `Private Reports`.

| Report Name | Format | Grouping | Used By |
|:---|:---|:---|:---|
| `Leads by Territory` | `Summary` | Rows grouped by `Geographic Territory Code` | `DB-01` |
| `Leads by Size Tier` | `Summary` | Rows grouped by `Account Size Tier` | `DB-02` |
| `Leads by Billing Currency` | `Summary` | Rows grouped by `Billing Currency Code` | `DB-03` |
| `Size Tier by Territory` | `Matrix` | Rows: `Geographic Territory Code`. Columns: `Account Size Tier`. | `DB-04` |

**Expected preview of `Size Tier by Territory`:**

| `Geographic Territory Code` | `T2_SMB` | `T3_MID_MARKET` | Total |
|:---|:---|:---|:---|
| `NAM` | 1 | 1 | 2 |
| `EMEA` | 0 | 1 | 1 |
| `APAC` | 0 | 1 | 1 |
| **Total** | 1 | 3 | 4 |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: A `Tabular` report cannot feed a chart or number widget. The chart icons stay greyed out until the report has at least one grouping. Adding a grouping turns the report into a `Summary` report.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Stacked chart types are available only when the report has **two** groupings, which is why `DB-04` uses a `Matrix` report.

> 📌 **[UNVERIFIED]**: The unique name typed for the matrix report was meant to be `Size_Tier_by_Territory`. It was not re-read from the screen after saving. Unique names must be retyped when a report is saved with `Save As`, so confirm it if the report is ever reused.

---

## 🧮 Phase 3 — Build the Routing Exceptions Report

*Plain-language purpose: for each lead, compare the owner the routing design expects with the owner the lead actually has, and count the leads where they differ. A correct build shows 0.*

### 3.1 Copy the Base Report

1. Open `Lead Pipeline Snapshot`.
2. Click the arrow beside `Save`, and choose `Save As`.
3. Name the copy `Routing Exceptions`, retype the unique name as `Routing_Exceptions`, and keep the folder `Private Reports`.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: After editing a `Save As` copy, the `Close` button returns you to the **original** report. The original is not changed. Reopen `Routing Exceptions` from the `Reports` list to continue.

### 3.2 Add the Row-Level Formula

1. In the report builder, open the `Columns` heading and click the circled down-arrow.
2. Choose `Add Row-Level Formula`.
3. Set the column name to `Routing Exception`, the output type to `Number`, and the decimal places to 0.
4. Enter this formula exactly.

```text
IF(OWNER = CASE(Lead.Geographic_Territory_Code__c, "NAM", "Lead Queue NAM", "LATAM", "Lead Queue LATAM", "EMEA", "Lead Queue EMEA", "APAC", "Lead Queue APAC", "NO MATCH"), 0, 1)
```

5. Click `Validate`, then `Apply`, then `Save`.

| Part of the formula | Meaning |
|:---|:---|
| `OWNER` | The lead's current owner label, such as `Lead Queue NAM` |
| `CASE(Lead.Geographic_Territory_Code__c, ...)` | The queue label the routing design expects for the lead's territory token |
| `"NO MATCH"` | The result for any token that is not one of the four regional tokens, so an unexpected token counts as an exception |
| `0, 1` | `0` when owner and expected queue agree, `1` when they differ |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Geographic_Territory_Code__c` is a **picklist**. Picklist fields are accepted only inside `ISPICKVAL`, `CASE` and `TEXT`. The first attempt, `OWNER = "Lead Queue " & Lead.Geographic_Territory_Code__c`, was rejected for that reason. The `CASE` version above validated and is the one in use.

> 📌 **[DESIGN FINDING]**: The formula compares the queue **label** (`Lead Queue NAM`), which is what a report shows, and not the API name (`Lead_Queue_NAM`).

### 3.3 Turn It into a Summary Report

1. Add a `Group Rows` grouping on `Geographic Territory Code`.
2. Confirm the report is now `Summary` format.
3. Run it. Expected result:

| `Geographic Territory Code` | Records | `Routing Exception` |
|:---|:---|:---|
| `NAM` | 2 | 0 |
| `EMEA` | 1 | 0 |
| `APAC` | 1 | 0 |
| **Total** | 4 | **0** |

4. Click `Save`.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Without the grouping the report stays `Tabular`, and the `Number` widget type is greyed out in the dashboard builder.

### 3.4 Negative Test: Prove the Formula Can Fail

A counter that always shows `0` proves nothing. This test confirms that it shows `1` when routing is wrong.

| Step | Action | Observed |
|:---|:---|:---|
| 1 | Open `Routing Exceptions` in the editor | 4 rows, total 0 |
| 2 | In the formula only, break the `EMEA` mapping by changing both the `"EMEA"` match value and the `"Lead Queue EMEA"` result to `EMEAX` | Formula validates |
| 3 | Preview the report without saving | `PL-000002` = 1, other three leads = 0, total = 1 |
| 4 | Discard the change. Do **not** save. | Editor closed |
| 5 | Reopen the saved report | All four rows 0, total 0 |

> 📌 **[DESIGN FINDING]**: The test changed the match value and the queue name together, not the queue name alone. It still proves the point that matters: a lead that no longer matches its expected owner scores 1 and moves the total. It does not test every possible failure, such as a lead owned by a person.

---

## 🖼️ Phase 4 — Build the Dashboard

### 4.1 Create It

1. Open `Dashboards` from the `App Launcher`, then `New Dashboard`.
2. Name it `Lead Pipeline View: Synthetic Batch 01`.
3. Set the description to `Synthetic data, 4 records. Not a real pipeline.`
4. Set the folder to `Private Dashboards`, then `Create`.

### 4.2 Set the Properties

Click the gear icon (`Properties`).

| Property | Entry |
|:---|:---|
| **View Dashboard As** | Me (the running user) |
| **Grid Size** | 12 columns |
| **Dashboard Theme** | Dark |
| **Dashboard Palette** | Pond |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The dashboard theme and palette change only the widgets. The page background stays light grey. Every widget also has its own `Widget Theme` setting, and all of them were set to `Dark`.

### 4.3 Add the Widgets

Click `Add Widget`, then `Chart or Table`. Select the report, set `Display As`, and fill in the title. The seven specifications below produce eight widgets, because `DB-07` is two tables. Each new widget lands at the bottom of the page and must be dragged into place by its title bar. Resize with the square handles on the middle of an edge.

#### `DB-01` — Leads by Territory

| Setting | Entry |
|:---|:---|
| **Report** | `Leads by Territory` |
| **Display As** | Vertical bar |
| **Title** | `Leads by Territory` |
| **Show Values** | On |

| Expected Result | Count |
|:---|:---|
| `NAM` | 2 |
| `EMEA` | 1 |
| `APAC` | 1 |

`LATAM` does not appear, because no loaded lead belongs to it.

#### `DB-02` — Leads by Size Tier

| Setting | Entry |
|:---|:---|
| **Report** | `Leads by Size Tier` |
| **Display As** | Donut |
| **Title** | `Leads by Size Tier` |
| **Show Percentages** | On |

| Expected Result | Count | Share |
|:---|:---|:---|
| `T3_MID_MARKET` | 3 | 75% |
| `T2_SMB` | 1 | 25% |

The centre of the donut shows the total, 4.

#### `DB-03` — Leads by Billing Currency

| Setting | Entry |
|:---|:---|
| **Report** | `Leads by Billing Currency` |
| **Display As** | Horizontal bar |
| **Title** | `Leads by Billing Currency` |
| **Show Values** | On |

| Expected Result | Count |
|:---|:---|
| `USD` | 2 |
| `GBP` | 1 |
| `CAD` | 1 |

#### `DB-04` — Size Tier by Territory

| Setting | Entry |
|:---|:---|
| **Report** | `Size Tier by Territory` |
| **Display As** | Stacked vertical bar |
| **Title** | `Size Tier by Territory` |

| Expected Result | `T3_MID_MARKET` | `T2_SMB` |
|:---|:---|:---|
| `NAM` | 1 | 1 |
| `EMEA` | 1 | 0 |
| `APAC` | 1 | 0 |

#### `DB-05` — Routing Check: Territory vs Owner

*Shows each lead's territory token beside its actual owner, so a reader can see that every lead sits in the queue its token names.*

| Setting | Entry |
|:---|:---|
| **Report** | `Lead Pipeline Snapshot` |
| **Display As** | Table |
| **Title** | `Routing Check: Territory vs Owner` |
| **Columns** | `Intake Source Payload ID`, `Geographic Territory Code`, `Lead Owner` |
| **Sort** | Ascending by `Intake Source Payload ID` |

| `Intake Source Payload ID` | `Geographic Territory Code` | `Lead Owner` |
|:---|:---|:---|
| `PL-000001` | `NAM` | `Lead Queue NAM` |
| `PL-000002` | `EMEA` | `Lead Queue EMEA` |
| `PL-000005` | `NAM` | `Lead Queue NAM` |
| `PL-000013` | `APAC` | `Lead Queue APAC` |

> 📌 **[DESIGN FINDING]**: `DB-05` is a **visual comparison**. It does not compute an expected owner, and it does not show `Match` or `Mismatch`. The computed check is `DB-06`. This differs from the original specification, which added two calculated columns to a table.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **This widget reports the truth, not the design.** If routing had not run, `Lead Owner` would show a person instead of a queue. Do not edit data to make the table look right.

#### `DB-06` — Routing Exceptions (expected: 0)

| Setting | Entry |
|:---|:---|
| **Report** | `Routing Exceptions` |
| **Display As** | Number (`123`) |
| **Title** | `Routing Exceptions (expected: 0)` |
| **Measure** | Sum of `Routing Exception` |
| **Ranges** | Boundaries `1` and `2`. Lowest band teal, middle band amber, highest band red. |

| Routing Outcome | Tile Value | Colour |
|:---|:---|:---|
| Routing worked on all four leads | 0 | Teal |
| One lead off its expected queue | 1 | Amber |
| Two or more leads off | 2 or more | Red |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The `Measure` defaults to the first numeric column, here `Sum of No. of Employees` (233). Change it to `Sum of Routing Exception`. The default colour bands also paint `0` red, so set the boundaries by hand to `1` and `2` and recolour the bands by clicking each colour swatch.

#### `DB-07` — Raw Value to Translated Token Audit

*Shows, for each lead, what the form sent and what the system now holds. This is the visible evidence for Skill 1.*

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **A table widget allows at most 10 columns.** The original specification needed 11. A 6-column table at half width also cut text off (`United St`). The audit is therefore **two full-width tables**, both reading `Lead Pipeline Snapshot`, both sorted ascending by `Intake Source Payload ID`.

**Table 1 of 2**

| Setting | Entry |
|:---|:---|
| **Title** | `Raw to Translated Audit 1 of 2: Location` |
| **Columns** | `Intake Source Payload ID`, `Intake Country Raw`, `Country`, `Country ISO Code`, `Intake Region Raw`, `Geographic Territory Code` |

| `Intake Source Payload ID` | `Intake Country Raw` | `Country` | `Country ISO Code` | `Intake Region Raw` | `Geographic Territory Code` |
|:---|:---|:---|:---|:---|:---|
| `PL-000001` | `United States` | `United States` | `US` | `North America` | `NAM` |
| `PL-000002` | `U.K.` | `United Kingdom` | `GB` | `Europe` | `EMEA` |
| `PL-000005` | `CA` | `Canada` | `CA` | `North America` | `NAM` |
| `PL-000013` | `Japan` | `Japan` | `JP` | `Asia` | `APAC` |

**Table 2 of 2**

| Setting | Entry |
|:---|:---|
| **Title** | `Raw to Translated Audit 2 of 2: Size and Currency` |
| **Columns** | `Intake Source Payload ID`, `Intake Company Size Raw`, `No. of Employees`, `Account Size Tier`, `Intake Currency Raw`, `Billing Currency Code` |

| `Intake Source Payload ID` | `Intake Company Size Raw` | `No. of Employees` | `Account Size Tier` | `Intake Currency Raw` | `Billing Currency Code` |
|:---|:---|:---|:---|:---|:---|
| `PL-000001` | `51-200` | 51 | `T3_MID_MARKET` | `USD` | `USD` |
| `PL-000002` | `~120 employees` | 120 | `T3_MID_MARKET` | `£` | `GBP` |
| `PL-000005` | `11-50` | 11 | `T2_SMB` | `C$` | `CAD` |
| `PL-000013` | `51-200` | 51 | `T3_MID_MARKET` | `USD` | `USD` |

### 4.4 Add the Footnote

Click `Add Widget`, then `Text`, and enter the three lines below exactly. Place the widget at full width at the bottom.

```text
Synthetic data. 4 records. Not a real pipeline.
Built natively in Salesforce on a Developer Edition org. Each widget reads a saved report and is current as of its last refresh.
Fields and tokens are defined in DATA_GLOSSARY.md.
```

### 4.5 Layout

| Row | Left | Right |
|:---|:---|:---|
| 1 | `DB-01` Leads by Territory | `DB-02` Leads by Size Tier |
| 2 | `DB-03` Leads by Billing Currency | `DB-04` Size Tier by Territory |
| 3 | `DB-05` Routing Check: Territory vs Owner | `DB-06` Routing Exceptions (expected: 0) |
| 4 | `DB-07` Audit 1 of 2: Location, full width | none |
| 5 | `DB-07` Audit 2 of 2: Size and Currency, full width | none |
| 6 | Footnote text widget, full width | none |

Click `Save`, and confirm the page returns to view mode.

---

## 🧾 Phase 5 — Verify and Capture the Evidence

### 5.1 Verification Checklist

| # | Check | Pass Condition | Recorded Result |
|:--|:---|:---|:---|
| 1 | `DB-01` counts | `NAM` 2, `EMEA` 1, `APAC` 1 | Pass |
| 2 | `DB-02` counts | `T3_MID_MARKET` 3 (75%), `T2_SMB` 1 (25%), centre 4 | Pass |
| 3 | `DB-03` counts | `USD` 2, `GBP` 1, `CAD` 1 | Pass |
| 4 | `DB-04` stacked chart | `NAM` 1 + 1, `EMEA` 1, `APAC` 1, and the matrix report preview agrees | Pass |
| 5 | `DB-05` rows | 4 rows, and each `Lead Owner` is the queue named by its token | Pass |
| 6 | `DB-06` value | 0, shown in teal | Pass |
| 7 | `DB-06` can fail | The negative test in section 3.4 produced 1 | Pass |
| 8 | `DB-07` table 1 | Matches the table in Phase 4 character for character | Pass |
| 9 | `DB-07` table 2 | Matches the table in Phase 4 character for character, including `£`, `C$` and `~120 employees` | Pass |
| 10 | Footnote | All three lines fully visible | Pass |
| 11 | Totals agree | `DB-01`, `DB-02` and `DB-03` each sum to 4 | Pass |
| 12 | Base report untouched | `Lead Pipeline Snapshot`: 13 columns, 4 rows, total 233 | Pass |

### 5.2 Capture the Screenshots

1. Open the saved dashboard in **view mode**.
2. Press `Ctrl` + `Shift` + `R` (hard reload), then click the dashboard `Refresh` button. This clears any stale `Last refreshed` warning.
3. Keep the browser zoom **identical** for every shot. Different zoom levels change text and box sizes, and the shots will not join.
4. Scroll in steps of about two-thirds of a screen, with the pointer away from the widgets so no tooltip appears, and capture each step.
5. Crop the browser tabs, address bar and `Salesforce` header from each shot, join the shots at their overlaps, and add a light grey border.
6. Save the full image as `assets/salesforce_pipeline_dashboard.png`. Save a crop of the header and the first two chart rows as `assets/salesforce_pipeline_dashboard_overview.png`.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: In the dashboard **editor**, the stacked chart text can look blurry. A hard reload (`Ctrl` + `Shift` + `R`) fixed it. Browser zoom did not. Take the final captures in view mode after the reload.

> 📌 **[DESIGN FINDING]**: The joined image is a composite of four screenshots, not one capture. The overlaps matched to a mean pixel difference below 0.3 on a 0 to 255 scale. Nothing was retouched beyond cropping, joining and the border. The header line `Viewing as Dgs Analytics` is the public project identity and stays in the image.

### 5.3 Preserve the Logic

The report, formula and widget definitions above are the reproducible record. They are the part of the work that survives the org.

---

## 🧭 Traceability Matrix

| Widget | Report Read | Fields Used | Glossary Group | Purpose |
|:---|:---|:---|:---|:---|
| `DB-01` | `Leads by Territory` | `Geographic_Territory_Code__c` | Group C | Distribution across the territory tokens |
| `DB-02` | `Leads by Size Tier` | `Account_Size_Tier__c` | Group C, `Formula-Derived` | Distribution across the size tiers |
| `DB-03` | `Leads by Billing Currency` | `Billing_Currency_Code__c` | Group C | Distribution across the currency tokens |
| `DB-04` | `Size Tier by Territory` | `Geographic_Territory_Code__c`, `Account_Size_Tier__c` | Group C | Combined classification |
| `DB-05` | `Lead Pipeline Snapshot` | `OwnerId`, `Geographic_Territory_Code__c`, `Intake_Source_Payload_ID__c` | Groups A, B, C | Routing evidence per lead |
| `DB-06` | `Routing Exceptions` | `OwnerId`, `Geographic_Territory_Code__c`, row-level formula `Routing Exception` | Groups A, C | Routing exception count |
| `DB-07` | `Lead Pipeline Snapshot` | Raw fields (Group B) and translated fields (Groups A and C) | Groups A, B, C | Visible raw-to-translated audit trail |

---

## 🚧 Known Limits

| # | Limit | Consequence |
|:--|:---|:---|
| 1 | The dashboard shows 4 records | Distributions are illustrative. No conclusion about a pipeline can be drawn from them. |
| 2 | The data is current only as of the last refresh | There is no movement over time. `Lead Status` and `Created Date` are not used, so nothing shows pipeline progression. |
| 3 | The dashboard exists only inside the org, and only a logged-in user can open it | A reader of this repository cannot open it. The screenshots and the definitions in this document are the permanent record. |
| 4 | A `Developer Edition` org may be deleted after a period of inactivity | The inactivity period was **not verified** against `Salesforce` documentation. Community sources suggest roughly 45 days. Log in periodically until the repository is final. |
| 5 | A table widget allows at most 10 columns | The audit is split into two full-width tables |
| 6 | `DB-05` is a visual comparison, not a computed check | The computed check is `DB-06` |
| 7 | `DB-06` was proven to fail in the report editor, not on the dashboard tile | The tile reads the saved report, which was re-checked at 0 after the test |
| 8 | Count charts show fractional axis ticks such as 0.5 and 1.5 | Cosmetic. The `Decimal Places` setting did not remove them. It is a limit of very small data. |
| 9 | Colour bands on `DB-06` are set by hand | A new copy of the dashboard must set them again |
| 10 | The dashboard page background stays light grey in `Dark` theme | A product behaviour. Only the widgets are dark. |
| 11 | Screens and menu labels were observed in the `Lightning` interface on 2026-12-10 | `Salesforce` changes its interface several times a year, so labels may differ later |
| 12 | The unique name of the `Size Tier by Territory` report was typed but not re-read | See the note in Phase 2 |
| 13 | The report and dashboard are private to the running user | Nothing was shared or published |

---

## 🔁 Hand-Off

| Next Item | What It Consumes From This Document |
|:---|:---|
| `README.md` | The two images `assets/salesforce_pipeline_dashboard_overview.png` and `assets/salesforce_pipeline_dashboard.png`, and the statement that the dashboard is a native `Salesforce` dashboard that may later disappear with the org |
| Local assembly guide | The final list of `assets/` images, and the rule that working files stay outside the repository |
