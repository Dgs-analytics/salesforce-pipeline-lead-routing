# 📋 `VALIDATION_TEST_MATRIX.md`

**Test procedure and expected results for `salesforce-pipeline-lead-routing`.** This document loads the synthetic batch with the `Data Import Wizard`, then proves each of the nine `Validation Rules` (`VR01` to `VR09`) with its own test scenario, and tests the platform mechanisms that sit beside them: restricted picklists, the `Unique` payload ID, the lookup filter, the computed size tier, `Lead Assignment Rules` routing, and zero-truncation storage.

> 📋 **[EXECUTIVE MEMO]**: *A rule that has never been seen to fire is an assumption, not a control. Every scenario below names the exact field values to enter, the exact message to expect, and the exact location where it appears. Scenarios marked as discovery tests resolve platform assumptions that the runbook could not verify in advance, so their expected result is stated as a decision between named outcomes.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Rules Under Test** | `VR01_Require_Country_ISO` to `VR09_Country_Belongs_To_Territory` |
| **Additional Mechanisms Under Test** | Restricted picklists, `Unique` and `External ID` on `Intake_Source_Payload_ID__c`, the `Sales_Territory__c` lookup filter, `Account_Size_Tier__c` formula, `Lead Assignment Rules` |
| **Scenario Count** | 16 scenarios, `TS-00` to `TS-15` |
| **Case Count** | 47 cases |
| **Test Data Source** | `payloads/lead_import_batch_01.csv`, `payloads/web_form_payload_sample.json`, plus four small inline files defined in this document |
| **Tools** | `Salesforce Developer Sandbox`, `Data Import Wizard`, `VS Code` (for editing `CSV` text only) |
| **Terminal Commands** | None |
| **Authoritative References** | `DATA_GLOSSARY.md`, `docs/SANDBOX_BUILD_RUNBOOK.md`, `docs/SEMANTIC_TRANSLATION_MAP.md` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Edit every `CSV` file in `VS Code` only. Do not open any `CSV` file in a spreadsheet application. Spreadsheets convert values such as `11-50` into dates and may re-save the file in a different encoding. A spreadsheet will also treat any cell that begins with `=`, `+`, `-`, or `@` as a formula. None of the values in these files begin with those characters, and that must stay true if the files are edited.

---

## 🧭 Execution Order (Vertical Sequence)

```text
┌──────────────────────────────────────────────────────────────┐
│  STAGE 1 — PRE-FLIGHT CHECKS                                 │
│  Section: Preconditions                                      │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 2 — LOAD THE BATCH                                    │
│  Section: Loading the Batch With the Data Import Wizard      │
│  Pilot one record, then load the remaining three             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 3 — VERIFY THE LOAD AND CREATE THE BASELINE LEAD      │
│  TS-00                                                       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 4 — ONE SCENARIO PER VALIDATION RULE                  │
│  TS-01 to TS-09                                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 5 — PLATFORM MECHANISM TESTS                          │
│  TS-10 to TS-12                                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 6 — CLASSIFICATION, ROUTING, STORAGE                  │
│  TS-13 to TS-15                                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 7 — CLEAN-UP AND FINAL STATE                          │
│  Section: Clean-Up                                           │
└──────────────────────────────────────────────────────────────┘
```

---

## ✅ Preconditions

Complete every check before loading anything. A failed precondition invalidates the scenarios that depend on it.

| # | Check | How to Confirm | Required State |
|:--|:---|:---|:---|
| P1 | `Country` field type | Open `Leads`, click `New`, and look at `Country` | A dropdown of countries, which is the state observed in this build, so `Change Request CR-01` from `docs/SANDBOX_BUILD_RUNBOOK.md` is applied: `Country` takes standard names and `Intake_Country_Raw__c` takes the raw alias. A plain text box would also work, because the tenth field is built either way. |
| P2 | Validation rules active | `Setup` > `Object Manager` > `Lead` > `Validation Rules` | All nine rules shown as active, matching section 7.5 of the runbook |
| P3 | Territory records | `Sales Territories` tab | 4 records, all `Is_Active__c` checked |
| P4 | Routing rule rows | Sum of `Routing_Rule_Count__c` | 12 |
| P5 | Assignment rule | `Setup` > `Lead Assignment Rules` | `Territory Routing` active, 5 entries, the only active rule |
| P6 | No leftover test leads | `Leads` list view, all leads | No lead with a `PL-` payload ID. Delete any smoke-test lead and empty it from the `Recycle Bin`. |
| P7 | Picklists start blank | Open a new lead form | `Billing_Currency_Code__c` and `Geographic_Territory_Code__c` show `--None--` |

---

## 📥 Loading the Batch With the Data Import Wizard

*Plain-language purpose: put the four translated records into the org without any script, one record first as a safety test.*

### Load Design

| Item | Value |
|:---|:---|
| **Source File** | `payloads/lead_import_batch_01.csv`, 4 data rows |
| **Pilot Rows** | Row 1 only (`PL-000001`) |
| **Remaining Rows** | Rows 2 to 4 (`PL-000002`, `PL-000005`, `PL-000013`) |
| **Why a Pilot** | The runbook could not confirm that the wizard maps the `Sales_Territory__c` lookup. `VR04` blocks any lead without it, so a failed mapping would reject every row. One record reveals the problem at the lowest cost. |

### Preparing the Two Files in `VS Code`

1. Open `payloads/lead_import_batch_01.csv` in `VS Code`.
2. Use `File` > `Save As` to save a copy named `lead_import_pilot.csv` in the same folder.
3. In the copy, delete lines 3, 4, and 5, so only the header line and the `PL-000001` line remain. Save.
4. Reopen `payloads/lead_import_batch_01.csv`. Use `File` > `Save As` to save a copy named `lead_import_remaining.csv`.
5. In that copy, delete line 2 (the `PL-000001` line), so the header line and three data lines remain. Save.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Do **not** commit `lead_import_pilot.csv` or `lead_import_remaining.csv` to the repository. They are working copies. Keep them outside the repository folder or delete them after the load, so the directory map in `README.md` stays accurate.

### Wizard Procedure

Repeat the procedure twice: first with `lead_import_pilot.csv`, then with `lead_import_remaining.csv`.

1. Open `Setup`, type `Data Import Wizard` in `Quick Find`, and select it.
2. Click `Launch Wizard`.
3. Select `Standard Objects`, then `Leads`.
4. Select `Add new records`.
5. Leave `Assign New Leads to this Source` blank, because the file carries its own `Lead Source` column.
6. If the wizard shows a checkbox or option to use the active lead assignment rule, tick it. Record whether the option exists in the Execution Log.
7. Leave `Trigger Workflow Rules and Processes` unticked.
8. Under `Where is your data located?`, choose the `CSV` file.
9. Set `Character Encoding` to `UTF-8`. This is required for the `£` character in `PL-000002`.
10. Click `Next`.
11. On the `Edit Mapping` page, confirm every column maps as shown in the Mapping Contract below. For any column that did not map automatically, click `Map` in the `Edit` column and select the field.
12. Click `Next`, review, and click `Start Import`.
13. Open `Setup` > `Bulk Data Load Jobs` and read the result of the job.

### Mapping Contract

| CSV Header | Must Map To | API Name |
|:---|:---|:---|
| `First Name` | First Name | `FirstName` |
| `Last Name` | Last Name | `LastName` |
| `Email` | Email | `Email` |
| `Company` | Company | `Company` |
| `Country` | Country | `Country` |
| `Intake Country Raw` | Intake Country Raw | `Intake_Country_Raw__c` |
| `Employees` | Employees | `NumberOfEmployees` |
| `Lead Source` | Lead Source | `LeadSource` |
| `Intake Source Payload ID` | Intake Source Payload ID | `Intake_Source_Payload_ID__c` |
| `Intake Region Raw` | Intake Region Raw | `Intake_Region_Raw__c` |
| `Intake Company Size Raw` | Intake Company Size Raw | `Intake_Company_Size_Raw__c` |
| `Intake Currency Raw` | Intake Currency Raw | `Intake_Currency_Raw__c` |
| `Country ISO Code` | Country ISO Code | `Country_ISO_Code__c` |
| `Billing Currency Code` | Billing Currency Code | `Billing_Currency_Code__c` |
| `Geographic Territory Code` | Geographic Territory Code | `Geographic_Territory_Code__c` |
| `Sales Territory` | Sales Territory (lookup) | `Sales_Territory__c` |

`Account_Size_Tier__c` has no column, because it is a `Formula (Text)` field and cannot be imported.

### Pilot Decision Table

| Observed Result of the Pilot | Meaning | Action |
|:---|:---|:---|
| `PL-000001` is created, and `Sales Territory` shows `North America` | The wizard maps the lookup by name | Continue with `lead_import_remaining.csv` |
| The wizard has no `Sales Territory` field in the mapping list | The wizard cannot map this lookup | Use the manual fallback below |
| The record fails with a `VR04` or lookup error | The lookup value was not matched | Use the manual fallback below |
| The record fails for any other reason | A different defect | Read the error, fix the cause, and rerun the pilot. Do not continue. |

### Manual Fallback

If the wizard cannot load the lookup, create the four leads by hand with `Leads` > `New`, using the Expected Post-Load State table in `TS-00` as the values to enter. `Country` takes the standard name exactly as shown, and the raw country, raw region, raw size, and raw currency values must be typed exactly as shown. If the wizard's assignment-rule option was unavailable, tick `Assign using active assignment rule` on the lead form where it is offered.

---

## 🧪 Test Conventions

### Mechanism Labels

| Label | Meaning |
|:---|:---|
| `Validation Rule` | Blocks the save with a message defined in the runbook |
| `Restricted Picklist` | The platform rejects a value outside the value set |
| `Unique Constraint` | The platform rejects a repeated `Intake_Source_Payload_ID__c` |
| `Field Length` | The platform rejects a value longer than the field's length |
| `Lookup Filter` | The `Required` filter on `Sales_Territory__c` |
| `Formula` | `Account_Size_Tier__c` output |
| `Assignment Rule` | `Lead Assignment Rules` placing a lead in a `Queue` |

### Isolation Classes

All nine validation rules evaluate at once, and a save shows every rule that fails. A scenario is only clean evidence for one rule if the others stay quiet.

| Class | Definition |
|:---|:---|
| `Class I` | **Isolated.** Only the target rule fires. |
| `Class C` | **Co-firing.** The target rule fires together with the named rule or rules. Evidence is the presence of the target rule's message. |

### Baseline Record `G0`

Every negative case edits the **baseline lead** `PL-900100` and changes only the fields listed in its **Deviation** column. Every field not listed keeps its `G0` value.

| Field | API Name | `G0` Value |
|:---|:---|:---|
| First Name | `FirstName` | `Test` |
| Last Name | `LastName` | `Golden` |
| Email | `Email` | `golden.record@example.com` |
| Company | `Company` | `Golden Record Co` |
| Country | `Country` | `United States` |
| Employees | `NumberOfEmployees` | `120` |
| Lead Source | `LeadSource` | `Web` |
| Intake Source Payload ID | `Intake_Source_Payload_ID__c` | `PL-900100` |
| Intake Country Raw | `Intake_Country_Raw__c` | `United States` |
| Intake Region Raw | `Intake_Region_Raw__c` | `North America` |
| Intake Company Size Raw | `Intake_Company_Size_Raw__c` | `51-200` |
| Intake Currency Raw | `Intake_Currency_Raw__c` | `USD` |
| Country ISO Code | `Country_ISO_Code__c` | `US` |
| Billing Currency Code | `Billing_Currency_Code__c` | `USD` |
| Geographic Territory Code | `Geographic_Territory_Code__c` | `NAM` |
| Sales Territory | `Sales_Territory__c` | `North America` |
| **Computed** Account Size Tier | `Account_Size_Tier__c` | `T3_MID_MARKET` |

### Procedure for a Negative Case

1. Open the baseline lead `PL-900100` and click `Edit`.
2. Apply the **Deviation** exactly as written.
3. Click `Save`.
4. Compare what appears against **Expected Result**, **Expected Message**, and **Error Location**.
5. Click `Cancel`. The baseline lead must return to its `G0` values before the next case.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: A blocked save writes nothing, so a negative case cannot damage the baseline lead. A case that **succeeds** when it should have failed **does** change the lead. If a negative case saves, record it as a failure, then restore the `G0` value before continuing.

---

## 🗂️ Scenario `TS-00` — Load Verification and Baseline

*Layer: data load. Objective: prove the batch landed with the right values, then create the baseline lead.*

### `TS-00a` Expected Post-Load State

After the load, open each lead and compare every field.

| Field | `PL-000001` | `PL-000002` | `PL-000005` | `PL-000013` |
|:---|:---|:---|:---|:---|
| `FirstName` | `Ava` | `Ben` | `Emma` | `Noor` |
| `LastName` | `Morgan` | `Okafor` | `Tremblay` | `Okonkwo-Vanderbilt-Featherstonehaugh-Montgomery-Ravenscroft-Abernathy-Whitington` |
| `Company` | `Northwind Analytics` | `Harbour Freight Systems` | `Maple Ridge Software` | `Boundary Test Industries` |
| `Country` | `United States` | `United Kingdom` | `Canada` | `Japan` |
| `NumberOfEmployees` | 51 | 120 | 11 | 51 |
| `LeadSource` | `Web` | `Web` | `Web` | `Web` |
| `Intake_Country_Raw__c` | `United States` | `U.K.` | `CA` | `Japan` |
| `Intake_Region_Raw__c` | `North America` | `Europe` | `North America` | `Asia` |
| `Intake_Company_Size_Raw__c` | `51-200` | `~120 employees` | `11-50` | `51-200` |
| `Intake_Currency_Raw__c` | `USD` | `£` | `C$` | `USD` |
| `Country_ISO_Code__c` | `US` | `GB` | `CA` | `JP` |
| `Billing_Currency_Code__c` | `USD` | `GBP` | `CAD` | `USD` |
| `Geographic_Territory_Code__c` | `NAM` | `EMEA` | `NAM` | `APAC` |
| `Sales_Territory__c` | `North America` | `Europe, Middle East and Africa` | `North America` | `Asia-Pacific` |
| `Account_Size_Tier__c` (computed) | `T3_MID_MARKET` | `T3_MID_MARKET` | `T2_SMB` | `T3_MID_MARKET` |
| `OwnerId` (if routing ran) | `Lead_Queue_NAM` | `Lead_Queue_EMEA` | `Lead_Queue_NAM` | `Lead_Queue_APAC` |

### `TS-00b` Create the Baseline Lead

1. Click `Leads` > `New`.
2. Enter every `G0` value from the Baseline Record table. Do not enter `Account_Size_Tier__c`, which is computed.
3. Click `Save`.

| Case | Expected Result |
|:---|:---|
| `TS-00a` | All four leads match the table above. Ownership may still show your own user if routing did not run. That is evaluated in `TS-14`. |
| `TS-00b` | The baseline lead saves with no error, and `Account_Size_Tier__c` shows `T3_MID_MARKET` |

---

## 🛡️ Scenarios `TS-01` to `TS-09` — One Scenario per Validation Rule

### `TS-01` — `VR01_Require_Country_ISO`

| Attribute | Value |
|:---|:---|
| **Family** | Completeness |
| **Mechanism** | `Validation Rule` |
| **Protects** | `Country_ISO_Code__c` |
| **Isolation Class** | `Class I`, because the format and membership rules ignore a blank code |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-01a` | `Country_ISO_Code__c` cleared to blank | Save blocked | `Country ISO Code is required. Translate the raw country value to a two-letter ISO code before saving.` | Field: `Country ISO Code` |

### `TS-02` — `VR02_Require_Employee_Count`

| Attribute | Value |
|:---|:---|
| **Family** | Completeness |
| **Mechanism** | `Validation Rule` |
| **Protects** | `NumberOfEmployees` |
| **Isolation Class** | `Class I`, because the range rule ignores a blank count |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-02a` | `NumberOfEmployees` cleared to blank | Save blocked | `Employees is required. Convert the declared company-size band to a number before saving.` | Field: `Employees` |

### `TS-03` — `VR03_Require_Billing_Currency`

| Attribute | Value |
|:---|:---|
| **Family** | Completeness |
| **Mechanism** | `Validation Rule` |
| **Protects** | `Billing_Currency_Code__c` |
| **Isolation Class** | `Class I` |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-03a` | `Billing_Currency_Code__c` set to `--None--` | Save blocked | `Billing Currency Code is required. Select a currency token.` | Field: `Billing Currency Code` |

### `TS-04` — `VR04_Require_Territory_Classification`

| Attribute | Value |
|:---|:---|
| **Family** | Completeness |
| **Mechanism** | `Validation Rule` |
| **Protects** | `Geographic_Territory_Code__c`, `Sales_Territory__c` |
| **Isolation Class** | `Class I` for all three cases, because `VR08` and `VR09` ignore a blank token or a blank lookup |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-04a` | `Geographic_Territory_Code__c` set to `--None--`, lookup unchanged | Save blocked | `Both Geographic Territory Code and Sales Territory are required.` | `Top of Page` |
| `TS-04b` | `Sales_Territory__c` cleared, token unchanged | Save blocked | `Both Geographic Territory Code and Sales Territory are required.` | `Top of Page` |
| `TS-04c` | Both cleared | Save blocked, the message appears once | `Both Geographic Territory Code and Sales Territory are required.` | `Top of Page` |

### `TS-05` — `VR05_Employee_Count_Plausible_Range`

| Attribute | Value |
|:---|:---|
| **Family** | Domain Integrity |
| **Mechanism** | `Validation Rule` |
| **Protects** | `NumberOfEmployees` |
| **Isolation Class** | `Class I`. Case `TS-05a` also proves that zero is **not** treated as blank by `VR02`. |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-05a` | `NumberOfEmployees` = `0` | Save blocked by `VR05` only. `VR02` must **not** appear. | `Employees must be between 1 and 999,999.` | Field: `Employees` |
| `TS-05b` | `NumberOfEmployees` = `1000000` | Save blocked | `Employees must be between 1 and 999,999.` | Field: `Employees` |
| `TS-05c` | `NumberOfEmployees` = `1` | Save succeeds. `Account_Size_Tier__c` = `T1_MICRO`. Restore to `120` afterwards. | None | None |
| `TS-05d` | `NumberOfEmployees` = `999999` | Save succeeds. `Account_Size_Tier__c` = `T4_ENTERPRISE`. Restore to `120` afterwards. | None | None |

### `TS-06` — `VR06_Country_ISO_Format`

| Attribute | Value |
|:---|:---|
| **Family** | Format Integrity |
| **Mechanism** | `Validation Rule`, and `Field Length` for case `TS-06d` |
| **Protects** | `Country_ISO_Code__c` |
| **Isolation Class** | `Class C`, co-fires with `VR09` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **`VR06` cannot be isolated while the territory lookup is populated.** Any code that fails the two-uppercase-letter format also fails to appear in a territory's country list, so `VR09` fires alongside it. Clearing the lookup to remove `VR09` would make `VR04` fire instead. The evidence for `VR06` is the presence of its own message. If the page shows only one message for the field, use the isolation fallback below.

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location | Co-Fires |
|:---|:---|:---|:---|:---|:---|
| `TS-06a` | `Country_ISO_Code__c` = `us` | Save blocked | `Country ISO Code must be exactly two uppercase letters, for example US.` | Field: `Country ISO Code` | `VR09` |
| `TS-06b` | `Country_ISO_Code__c` = `U1` | Save blocked | `Country ISO Code must be exactly two uppercase letters, for example US.` | Field: `Country ISO Code` | `VR09` |
| `TS-06c` | `Country_ISO_Code__c` = `U` | Save blocked | `Country ISO Code must be exactly two uppercase letters, for example US.` | Field: `Country ISO Code` | `VR09` |
| `TS-06d` | `Country_ISO_Code__c` = `USA` | Save blocked by the **platform field length**, not by `VR06`. The rule is never reached. | A data-value-too-large style message, wording set by the platform | The field | None |

**Isolation fallback for `TS-06a` to `TS-06c`:**

1. Open `Setup` > `Object Manager` > `Lead` > `Validation Rules` > `VR09_Country_Belongs_To_Territory` and untick `Active`.
2. Rerun the case. Only the `VR06` message should now appear.
3. **Immediately** reopen `VR09_Country_Belongs_To_Territory` and tick `Active` again.
4. Confirm in the rule list that all nine rules show as active before continuing.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Step 3 of the fallback is mandatory. A deactivated `VR09` silently invalidates every later scenario that depends on it, including `TS-09`.

### `TS-07` — `VR07_Payload_ID_Format`

| Attribute | Value |
|:---|:---|
| **Family** | Format Integrity |
| **Mechanism** | `Validation Rule` |
| **Protects** | `Intake_Source_Payload_ID__c` |
| **Isolation Class** | `Class I`, because no other rule reads the payload ID |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-07a` | `Intake_Source_Payload_ID__c` cleared to blank | Save blocked | `Intake Source Payload ID must use the format PL- followed by six digits, for example PL-000001.` | Field: `Intake Source Payload ID` |
| `TS-07b` | `Intake_Source_Payload_ID__c` = `PL-12345` (five digits) | Save blocked | Same message | Same field |
| `TS-07c` | `Intake_Source_Payload_ID__c` = `pl-000123` (lowercase prefix) | Save blocked | Same message | Same field |
| `TS-07d` | `Intake_Source_Payload_ID__c` = `PL-0001234` (seven digits) | Save blocked | Same message | Same field |

### `TS-08` — `VR08_Territory_Code_Matches_Parent`

| Attribute | Value |
|:---|:---|
| **Family** | Cross-Field Consistency |
| **Mechanism** | `Validation Rule` |
| **Protects** | `Geographic_Territory_Code__c`, `Sales_Territory__c` |
| **Isolation Class** | `Class I`. The lookup stays on `North America` and the country stays `US`, so `VR09` still passes. |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-08a` | `Geographic_Territory_Code__c` = `EMEA`, lookup stays `North America` | Save blocked | `Geographic Territory Code must match the code on the selected Sales Territory.` | Field: `Geographic Territory Code` |
| `TS-08b` | `Geographic_Territory_Code__c` = `LATAM`, lookup stays `North America` | Save blocked | Same message | Same field |

### `TS-09` — `VR09_Country_Belongs_To_Territory`

| Attribute | Value |
|:---|:---|
| **Family** | Cross-Field Consistency |
| **Mechanism** | `Validation Rule` |
| **Protects** | `Country_ISO_Code__c`, `Sales_Territory__c` |
| **Isolation Class** | `Class I`. The code is correctly formatted, and the token still matches the lookup, so `VR06` and `VR08` stay quiet. |

| Case | Deviation From `G0` | Expected Result | Expected Message | Error Location |
|:---|:---|:---|:---|:---|
| `TS-09a` | `Country_ISO_Code__c` = `DE`, token and lookup stay `NAM` and `North America` | Save blocked | `Country ISO Code does not belong to the selected Sales Territory.` | Field: `Country ISO Code` |
| `TS-09b` | `Country_ISO_Code__c` = `KZ` (in no territory list) | Save blocked | Same message | Same field |
| `TS-09c` | `Country_ISO_Code__c` = `CA` (in the `NAM` list) | Save **succeeds**. Restore to `US` afterwards. | None | None |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Case `TS-09c` saves even though the lead's `Country` and `Intake_Country_Raw__c` fields still say `United States`. **No rule compares the country text, raw or standard, to the translated code.** This is the "wrong but valid" class that `docs/SEMANTIC_TRANSLATION_MAP.md` lists as undetectable by the gate. The case is a deliberate demonstration of that limit, and a pass here means the limit exists exactly as documented.

---

## ⚙️ Scenarios `TS-10` to `TS-12` — Platform Mechanisms

### Inline Test Files

Create each file in `VS Code` by pasting the text exactly as shown, saving it with the stated name **outside** the repository folder, and using it only for the stated scenario.

**File `restricted_picklist_test.csv`**

```csv
First Name,Last Name,Email,Company,Country,Employees,Lead Source,Intake Source Payload ID,Intake Country Raw,Intake Region Raw,Intake Company Size Raw,Intake Currency Raw,Country ISO Code,Billing Currency Code,Geographic Territory Code,Sales Territory
Test,RestrictedCurrency,restricted.currency@example.com,Restricted Test Co,United States,120,Web,PL-900201,United States,North America,51-200,AED,US,AED,NAM,North America
Test,RestrictedTerritory,restricted.territory@example.com,Restricted Test Co,Australia,120,Web,PL-900202,Australia,Oceania,51-200,USD,AU,USD,ANZ,Asia-Pacific
```

**File `inactive_territory_test.csv`**

```csv
First Name,Last Name,Email,Company,Country,Employees,Lead Source,Intake Source Payload ID,Intake Country Raw,Intake Region Raw,Intake Company Size Raw,Intake Currency Raw,Country ISO Code,Billing Currency Code,Geographic Territory Code,Sales Territory
Test,InactiveTerritory,inactive.territory@example.com,Inactive Test Co,Mexico,11,Web,PL-900150,Mexico,Latin America,11-50,USD,MX,USD,LATAM,Latin America
```

**File `latam_probe.csv`**

```csv
First Name,Last Name,Email,Company,Country,Employees,Lead Source,Intake Source Payload ID,Intake Country Raw,Intake Region Raw,Intake Company Size Raw,Intake Currency Raw,Country ISO Code,Billing Currency Code,Geographic Territory Code,Sales Territory
Test,LatamProbe,latam.probe@example.com,Latam Probe Co,Mexico,11,Web,PL-900140,Mexico,Latin America,11-50,USD,MX,USD,LATAM,Latin America
```

### `TS-10` — Restricted Picklists (Discovery Test)

| Attribute | Value |
|:---|:---|
| **Mechanism** | `Restricted Picklist` |
| **Protects** | `Billing_Currency_Code__c`, `Geographic_Territory_Code__c` |
| **Resolves** | Runbook Platform Assumption 1: a picklist built on a global value set can be restricted |
| **Method** | Run `restricted_picklist_test.csv` through the `Data Import Wizard` using the procedure above |

| Case | Row | Value Outside the Vocabulary | Expected Result |
|:---|:---|:---|:---|
| `TS-10a` | `PL-900201` | `AED` in `Billing Currency Code` | Row rejected with a bad-value-for-restricted-picklist style message, wording set by the platform |
| `TS-10b` | `PL-900202` | `ANZ` in `Geographic Territory Code` | Row rejected with a bad-value-for-restricted-picklist style message |

> 📌 **[DISCOVERY OUTCOME]**: If `TS-10a` **loads** the row, the `Billing_Currency_Code__c` picklist is **not** restricted, and the global value set approach in Phase 1 of the runbook did not enforce the vocabulary. Record that as a defect, because no validation rule checks the currency token against the value set. If `TS-10b` loads the row, the territory picklist from runbook field `L7` is not restricted. Delete any loaded record afterwards.

### `TS-11` — `Unique` Payload ID

| Attribute | Value |
|:---|:---|
| **Mechanism** | `Unique Constraint` |
| **Protects** | `Intake_Source_Payload_ID__c` |
| **Isolation Class** | `Class I`, because `PL-000001` satisfies the `VR07` format |

| Case | Method | Expected Result |
|:---|:---|:---|
| `TS-11a` | Create a new lead with every `G0` value except `Intake_Source_Payload_ID__c` = `PL-000001` | Save blocked by a duplicate-value message naming `Intake Source Payload ID`, wording set by the platform. No validation rule message appears. |
| `TS-11b` | Run the **complete** `lead_import_batch_01.csv` through the wizard again, with every other setting unchanged | All four rows rejected as duplicates, and no new lead is created |

### `TS-12` — Lookup Filter (Discovery Test)

| Attribute | Value |
|:---|:---|
| **Mechanism** | `Lookup Filter` |
| **Protects** | `Sales_Territory__c` |
| **Resolves** | Runbook Platform Assumption 2: a `Required` lookup filter is enforced on every save path, including file loads |

**Setup:** open the `Latin America` territory record, untick `Is Active`, and save.

| Case | Method | Expected Result |
|:---|:---|:---|
| `TS-12a` | Edit the baseline lead. Set `Sales_Territory__c` to `Latin America`, `Geographic_Territory_Code__c` to `LATAM`, and `Country_ISO_Code__c` to `MX`. The three values stay mutually consistent, so `VR08` and `VR09` pass. | **Either** `Latin America` does not appear in the lookup search at all, **or** the save is blocked with `Select an active Sales Territory.` Both outcomes pass. A save that **succeeds** fails the test. |
| `TS-12b` | Run `inactive_territory_test.csv` through the wizard | **Decision.** If the row is rejected, the filter is enforced on file loads and `GT-04` holds. If the row loads, the filter is **not** enforced on file loads. Delete the `PL-900150` lead and record the gap, because no rule checks `Is_Active__c`. |

**Restore:** reopen `Latin America`, tick `Is Active`, save, and confirm all four territories show as active before continuing.

---

## 🧮 Scenarios `TS-13` to `TS-15` — Classification, Routing, Storage

### `TS-13` — `Account_Size_Tier__c` Boundaries

| Attribute | Value |
|:---|:---|
| **Mechanism** | `Formula` |
| **Method** | Edit the baseline lead, change `NumberOfEmployees` only, save, and read `Account_Size_Tier__c`. Restore to `120` at the end. |

| Case | `NumberOfEmployees` | Expected `Account_Size_Tier__c` |
|:---|:---|:---|
| `TS-13a` | 1 | `T1_MICRO` |
| `TS-13b` | 10 | `T1_MICRO` |
| `TS-13c` | 11 | `T2_SMB` |
| `TS-13d` | 50 | `T2_SMB` |
| `TS-13e` | 51 | `T3_MID_MARKET` |
| `TS-13f` | 200 | `T3_MID_MARKET` |
| `TS-13g` | 201 | `T4_ENTERPRISE` |
| `TS-13h` | 999999 | `T4_ENTERPRISE` |

Also confirm that `Account_Size_Tier__c` cannot be typed into on the edit form. It must display as read-only.

> 📌 **[DESIGN FINDING]**: The token `UNCLASSIFIED` is unreachable through any saved record, because `VR02` and `VR05` block every input that would produce it. It is a defensive value only, and no test can display it.

### `TS-14` — Routing by `Lead Assignment Rules` (Discovery Test)

| Attribute | Value |
|:---|:---|
| **Mechanism** | `Assignment Rule` |
| **Protects** | `OwnerId` |
| **Resolves** | Runbook Platform Assumption 5 and gap `GT-05` |

**Decision branch.** Use the first branch that works. Record which branch applied.

| Branch | Condition | Method |
|:---|:---|:---|
| A | The wizard offered an option to use the active lead assignment rule (procedure step 6) | The loaded leads should already show queue owners. Check them. |
| B | The wizard did not offer the option | Open each lead, click `Edit`, tick `Assign using active assignment rule` if it is available on the form, save, and read `Lead Owner` |
| C | Neither works | Record `GT-05` as **unresolved**. Routing cannot be evidenced by this repository without a different load path, and the Execution Log must say so. |

| Case | Lead | Expected `Lead Owner` |
|:---|:---|:---|
| `TS-14a` | `PL-000001` (token `NAM`) | `Lead Queue NAM` |
| `TS-14b` | `PL-000002` (token `EMEA`) | `Lead Queue EMEA` |
| `TS-14c` | `PL-000005` (token `NAM`) | `Lead Queue NAM` |
| `TS-14d` | `PL-000013` (token `APAC`) | `Lead Queue APAC` |
| `TS-14e` | Load `latam_probe.csv` (`PL-900140`, token `LATAM`) with the same wizard options that worked in `TS-14a` | `Lead Queue LATAM` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: No `LATAM` lead exists in the sample batch, because the only `LATAM` record in `payloads/web_form_payload_sample.json`, `PL-000011`, is held as `TR-OVERLENGTH`. Without `TS-14e`, one of the four regional queues would never be tested.

> 📌 **[DESIGN FINDING]**: **`Lead_Queue_Unrouted` cannot be reached by any valid lead.** Rule entry 5 catches leads whose territory token matches none of the four values, but `VR04` blocks every lead with a blank token and the restricted picklist blocks every other value. The catch-all is defensive only. It cannot be demonstrated without temporarily deactivating `VR04`, and this matrix deliberately does not do that.

### `TS-15` — Zero Truncation and Raw Preservation

| Attribute | Value |
|:---|:---|
| **Mechanism** | Platform storage |
| **Method** | Open the stated lead and read the stated field |

| Case | Lead and Field | Expected Result |
|:---|:---|:---|
| `TS-15a` | `PL-000013`, `LastName` | The full 80-character value is stored, ending in `Whitington`. To confirm the length with no script: copy the value into a new `VS Code` file, press `End`, and read the column number in the status bar. It must show `81`, meaning 80 characters. |
| `TS-15b` | `PL-000002`, `Intake_Currency_Raw__c`, `Intake_Country_Raw__c` and `Country` | The currency shows `£`, not a garbled character. `Intake_Country_Raw__c` shows `U.K.`, not `GB` and not `United Kingdom`. `Country` shows `United Kingdom`. |
| `TS-15c` | `PL-000002`, `Intake_Company_Size_Raw__c` and `NumberOfEmployees` | The raw field shows `~120 employees` and the translated field shows `120` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: If `TS-15b` shows a garbled character in place of `£`, the `Character Encoding` option was not set to `UTF-8`. Delete the affected lead, empty the `Recycle Bin`, and reload.

---

## 📊 Coverage Matrix

| Rule or Mechanism | Scenario | Cases | Isolation Class | Backstop Row in `docs/SEMANTIC_TRANSLATION_MAP.md` |
|:---|:---|:---|:---|:---|
| `VR01` | `TS-01` | 1 | `Class I` | Country code missing |
| `VR02` | `TS-02` | 1 | `Class I` | Employee count missing |
| `VR03` | `TS-03` | 1 | `Class I` | Currency missing |
| `VR04` | `TS-04` | 3 | `Class I` | Territory classification missing |
| `VR05` | `TS-05` | 4 | `Class I` | Employee count implausible |
| `VR06` | `TS-06` | 4 | `Class C` with `VR09` | Country not translated |
| `VR07` | `TS-07` | 4 | `Class I` | Payload ID missing or malformed |
| `VR08` | `TS-08` | 2 | `Class I` | Territory token disagrees with its linked territory |
| `VR09` | `TS-09` | 3 | `Class I` | Country does not belong to the linked territory |
| Restricted picklists | `TS-10` | 2 | Not applicable | Currency or territory outside the vocabulary |
| `Unique` payload ID | `TS-11` | 2 | `Class I` | Payload ID repeated |
| Lookup filter | `TS-12` | 2 | Not applicable | Not in the matrix. Added by this document. |
| Size tier formula | `TS-13` | 8 | Not applicable | Size tier wrong |
| Assignment rules | `TS-14` | 5 | Not applicable | Not in the matrix. Added by this document. |
| Truncation and raw storage | `TS-15` | 3 | Not applicable | Over-length name, email, or company |
| Load and baseline | `TS-00` | 2 | Not applicable | Not applicable |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The three undetectable classes in `docs/SEMANTIC_TRANSLATION_MAP.md` (a region that contradicts its country, a wrong-but-valid currency, and a malformed email) have **no failing test** here by design. Case `TS-09c` demonstrates one of the three. The other two are listed in the Known Limits section below so their absence is explicit.

---

## 🧹 Clean-Up

After the last scenario:

1. Delete the baseline lead `PL-900100`.
2. Delete any lead whose payload ID begins `PL-9`: `PL-900140`, `PL-900150`, and any other test lead.
3. Open the `Recycle Bin` and permanently delete those leads.
4. Delete the working copies and inline test files from the machine.
5. Confirm that all four territories show `Is_Active__c` checked and that all nine validation rules show as active.

### Final State

| Item | Expected Value |
|:---|:---|
| Leads in the org | 4: `PL-000001`, `PL-000002`, `PL-000005`, `PL-000013` |
| `Sales_Territory__c` records | 4, all active |
| `Territory_Routing_Rule__c` rows | 12 |
| Active validation rules | 9 |
| Active assignment rule | `Territory Routing` |

---

## 📋 Execution Log

Update the **Result** column to `Pass`, `Fail`, or `Not applicable`, and write what was actually observed in **Observed**. Every row begins as `Not run`.

| Case | Result | Observed |
|:---|:---|:---|
| `TS-00a` | Not run | |
| `TS-00b` | Not run | |
| `TS-01a` | Not run | |
| `TS-02a` | Not run | |
| `TS-03a` | Not run | |
| `TS-04a` | Not run | |
| `TS-04b` | Not run | |
| `TS-04c` | Not run | |
| `TS-05a` | Not run | |
| `TS-05b` | Not run | |
| `TS-05c` | Not run | |
| `TS-05d` | Not run | |
| `TS-06a` | Not run | |
| `TS-06b` | Not run | |
| `TS-06c` | Not run | |
| `TS-06d` | Not run | |
| `TS-07a` | Not run | |
| `TS-07b` | Not run | |
| `TS-07c` | Not run | |
| `TS-07d` | Not run | |
| `TS-08a` | Not run | |
| `TS-08b` | Not run | |
| `TS-09a` | Not run | |
| `TS-09b` | Not run | |
| `TS-09c` | Not run | |
| `TS-10a` | Not run | |
| `TS-10b` | Not run | |
| `TS-11a` | Not run | |
| `TS-11b` | Not run | |
| `TS-12a` | Not run | |
| `TS-12b` | Not run | |
| `TS-13a` | Not run | |
| `TS-13b` | Not run | |
| `TS-13c` | Not run | |
| `TS-13d` | Not run | |
| `TS-13e` | Not run | |
| `TS-13f` | Not run | |
| `TS-13g` | Not run | |
| `TS-13h` | Not run | |
| `TS-14a` | Not run | |
| `TS-14b` | Not run | |
| `TS-14c` | Not run | |
| `TS-14d` | Not run | |
| `TS-14e` | Not run | |
| `TS-15a` | Not run | |
| `TS-15b` | Not run | |
| `TS-15c` | Not run | |

### Wizard and Platform Observations

| # | Question | Answer Observed |
|:--|:---|:---|
| 1 | Did the wizard map the `Sales Territory` lookup by name? | |
| 2 | Did the wizard offer an assignment rule option, and what was it labelled? | |
| 3 | Which routing branch (A, B, or C) applied? | |
| 4 | Does the form show one message or several when two rules fire on the same field? | |
| 5 | Was the global-value-set picklist restricted (`TS-10a`)? | |
| 6 | Was the lookup filter enforced on file loads (`TS-12b`)? | |

---

## 🚧 Known Limits

| # | Limit | Consequence |
|:--|:---|:---|
| 1 | Expected platform messages for restricted picklists, duplicates, and field length are described by type, not quoted | The wording is set by the platform and was not verified. Pass or fail is judged by the **type** of rejection. |
| 2 | `VR06` cannot be isolated without the fallback | See `TS-06` |
| 3 | A region that contradicts its country has no gate rule | Covered only by the translation layer. No failing test exists in this matrix. |
| 4 | A wrong-but-valid currency has no gate rule | `TS-09c` shows the equivalent limit for country. No test exists for currency. |
| 5 | Email format has no gate rule | No test exists |
| 6 | `Lead_Queue_Unrouted` and the `UNCLASSIFIED` tier are unreachable | See `TS-13` and `TS-14` |
| 7 | Raw capture fields have no over-length handling in the translation map | A 256-character region would be rejected by the platform. No test exists. |
| 8 | Several expectations depend on unverified platform behavior | Each is a labelled discovery test (`TS-10`, `TS-12`, `TS-14`), so a surprise is recorded as a finding, not hidden |

---

## 🔁 Hand-Off

| Next File | What It Consumes From This Matrix |
|:---|:---|
| `docs/METABASE_PIPELINE_VIEW.md` | The four-lead final state and the `OwnerId` results from `TS-14`, which decide what the pipeline view can honestly show |
| Local assembly guide | The directory structure, and the rule that the working `CSV` copies stay out of the repository |
