# 📋 `SANDBOX_BUILD_RUNBOOK.md`

**Exact build procedure for `salesforce-pipeline-lead-routing` inside a free `Salesforce Developer Edition` org.** Every object, field, relationship, lookup filter, `Queue`, `Validation Rule`, and `Lead Assignment Rules` entry in `DATA_GLOSSARY.md` is created here, in dependency order, using the exact API names from that file.

> 📋 **[EXECUTIVE MEMO]**: *This runbook contains no scripts and requires no terminal. Every step is a click path in `Setup` or a pasted expression. Formula and validation expressions are declarative configuration, not programs. If any value in this runbook disagrees with `DATA_GLOSSARY.md`, the glossary wins.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Input** | `DATA_GLOSSARY.md` |
| **Output** | A configured `Salesforce Developer Edition` org plus three evidence screenshots stored in `assets/` |
| **Terminal Commands** | None |
| **Software Installed Locally** | None. All work happens in a web browser. |
| **Cost** | No licence cost. The `Salesforce Developer Edition` org is free. |
| **Downstream Consumers** | `docs/VALIDATION_TEST_MATRIX.md`, `docs/SEMANTIC_TRANSLATION_MAP.md`, `payloads/web_form_payload_sample.json` |

### Naming Used in Click Paths

| Notation | Meaning |
|:---|:---|
| `Setup` | The gear icon at the top right of any `Salesforce` page, then `Setup` |
| `Object Manager` | `Setup` > `Object Manager` tab at the top of the `Setup` page |
| `Quick Find` | The search box at the top left of the `Setup` page |
| `Fields & Relationships` | The left-hand menu item inside any object in `Object Manager` |

### Seed Constraint for Downstream Files

The `Territory_Routing_Rule__c` reference rows in Phase 6 cover exactly 12 countries: `US`, `CA`, `MX`, `BR`, `GB`, `DE`, `FR`, `AE`, `IN`, `SG`, `AU`, `JP`. `payloads/web_form_payload_sample.json` must use only these countries in its valid records. Negative test records may use any other country.

---

## 🧭 Build Order (Vertical Sequence)

Order matters. A later step cannot be completed until the earlier step it depends on exists.

```text
┌──────────────────────────────────────────────────────────────┐
│  PHASE 0 — ORG CREATION AND PRE-FLIGHT CHECK                 │
│  Sign up, log in, check the Country field type (CR-01)       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 1 — SHARED CURRENCY VOCABULARY                        │
│  One Global Value Set reused by two fields                   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 2 — PARENT OBJECT                                     │
│  Sales_Territory__c and its fields                           │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 3 — CHILD OBJECT                                      │
│  Territory_Routing_Rule__c, Master-Detail link, Roll-Up      │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 4 — LEAD FIELDS AND LOOKUP FILTER                     │
│  Ten custom fields, including the R1 lookup relationship     │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 5 — QUEUES                                            │
│  Five regional and catch-all Lead Queues                     │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 6 — REFERENCE DATA                                    │
│  4 territory records, 12 routing rule rows                   │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 7 — VALIDATION RULES                                  │
│  VR01 to VR09 on the Lead object                             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 8 — LEAD ASSIGNMENT RULES                             │
│  Five ordered entries routing to the Queues                  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 9 — SMOKE TEST                                        │
│  One valid lead, one deliberate failure                      │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  PHASE 10 — EVIDENCE CAPTURE                                 │
│  Schema Builder screenshot, final verification checklist     │
└──────────────────────────────────────────────────────────────┘
```

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Validation rules are built in Phase 7, after reference data exists and before any test lead is created. If the rules existed earlier, they would block you from saving the seed records you need to build the system, and if they came later, the smoke test would prove nothing.

---

## 🛠️ Generic Field Creation Procedure

Phases 2, 3, and 4 all create fields. The procedure is the same each time, and each phase then supplies the specification table. Follow this procedure for every field unless the table says otherwise.

1. Open `Setup` > `Object Manager` and click the object named in the phase.
2. Click `Fields & Relationships`, then `New`.
3. Select the **Data Type** named in the table, then click `Next`.
4. Enter the **Field Label**, **Length** (where applicable), and **Field Name** from the table exactly. `Salesforce` appends `__c` to the **Field Name** for you, so do not type it.
5. Tick or leave unticked the attributes listed in the **Attributes** column. Where the column says "none", leave every checkbox at its default.
6. Paste the **Description** text from the table into the `Description` box.
7. Click `Next`. On the field-level security page, leave the defaults and click `Next`.
8. On the page layout page, leave the defaults and click `Save`, or `Save & New` to continue to the next field.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: A field's API name cannot be changed after the field is created and referenced. Copy the **Field Name** from the table. Do not accept the auto-suggested value without comparing it to the table.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: For every `Picklist` field in this runbook, leave `Use first value as default value` **unticked** and never mark the field as required. Rules `VR03` and `VR04` depend on the field being blank until a value is deliberately chosen.

---

## Phase 0 — Org Creation and Pre-Flight Check

*Plain-language purpose: create the free practice environment and confirm one setting that decides whether the raw country test can work.*

### 0.1 Create the Org

1. In a web browser, open `developer.salesforce.com/signup`.
2. Complete the form with your first name, last name, job title, an email address you can open, a company name of your choice, and your country and state.
3. If the form asks for a **Username**, it must be formatted like an email address and be unique across all of `Salesforce`. It does not need to be a real inbox.
4. Accept the agreements and submit.
5. Open the verification email, click the link, and set a password.
6. If prompted to register a multi-factor authentication method, register one. `Salesforce` requires this for logins.

### 0.2 Confirm Lightning Experience

1. After logging in, confirm that a grid icon (`App Launcher`) appears at the top left.
2. If you see a different interface, click your profile picture and switch to `Lightning Experience`.

### 0.3 Check the Country Field Setting

This check decides whether the standard `Country` field accepts free text or only a fixed list of countries.

1. Click the `App Launcher`, search for `Sales`, and open it.
2. Click `Leads`, then `New`.
3. In the address area of the form, look at the `Country` field.

| What You See | Meaning | Action |
|:---|:---|:---|
| A plain text box where you can type any characters | `State and Country/Territory Picklists` is disabled, which is the expected state | Click `Cancel` and continue to Phase 1 |
| A dropdown or searchable list of countries | `State and Country/Territory Picklists` is enabled | Click `Cancel`, then read **Change Request CR-01** below. **Status in this build: this is what was observed, so CR-01 is applied.** |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Some new orgs have `State and Country/Territory Picklists` enabled by default. `Salesforce` metadata documentation states that once the setting is enabled, it cannot be reversed. Do not enable the setting yourself. If your org already has it on, you cannot turn it off.

### Change Request CR-01 — Country Picklist Already Enabled

Apply this only if the check above showed a dropdown.

> 📌 **[CHANGE STATUS]**: **`CR-01` is APPLIED.** The builder reported a dropdown in check 0.3 on 2026-11-16, so every document in this repository was amended in one pass: `DATA_GLOSSARY.md`, this runbook, `docs/SEMANTIC_TRANSLATION_MAP.md`, `docs/VALIDATION_TEST_MATRIX.md`, `docs/AS_IS_TO_BE_GAP_ANALYSIS.md`, `docs/SALESFORCE_DASHBOARD_VIEW.md`, `docs/LOCAL_ASSEMBLY_GUIDE.md`, and `payloads/lead_import_batch_01.csv`. A reader whose org shows a plain text box does not need this change, but building the tenth field anyway is harmless.

| Item | Detail |
|:---|:---|
| **Problem** | `Country` rejects free-typed aliases such as `USA`. Standard `Country` values use full ISO names, so `United States` is accepted and `USA` is not. The glossary designates `Country` as `Raw-Preserved` text, which is now impossible. |
| **Required Change** | Add a tenth `Lead` custom field, `Intake_Country_Raw__c`, `Text(255)`, `Raw-Preserved`, source payload key `country`. Set the standard `Country` value to the full country name during intake. |
| **Documents to Update** | `DATA_GLOSSARY.md` (Group B table, custom field count 9 to 10), this runbook (Phase 4), `docs/SEMANTIC_TRANSLATION_MAP.md` |
| **Authority** | The change was not applied silently. The check result was reported first and the amendment was approved before any document changed. |

---

## Phase 1 — Shared Currency Vocabulary

*Plain-language purpose: define the list of allowed currency codes once, so the two fields that use it can never disagree.*

1. Open `Setup`, type `Picklist Value Sets` in `Quick Find`, and select it.
2. Click `New` next to `Global Value Sets`.
3. Enter the values below exactly.

| Setting | Entry |
|:---|:---|
| **Label** | `Billing Currency Tokens` |
| **API Name** | `Billing_Currency_Tokens` |
| **Description** | `Controlled currency vocabulary shared by Lead and Sales Territory. Defined in DATA_GLOSSARY.md.` |
| **Values** | One per line, in this order: `USD`, `EUR`, `GBP`, `INR`, `AUD`, `CAD`, `SGD` |
| **Sort values alphabetically** | Leave unticked |

4. Click `Save`.

---

## Phase 2 — Parent Object: `Sales_Territory__c`

*Plain-language purpose: build the master list of sales territories that every lead will point to.*

### 2.1 Create the Object

1. Open `Setup` > `Object Manager`, click `Create`, then `Custom Object`.
2. Enter the values below.

| Setting | Entry |
|:---|:---|
| **Label** | `Sales Territory` |
| **Plural Label** | `Sales Territories` |
| **Object Name** | `Sales_Territory` |
| **Description** | `Controlled master list of sales territories. Parent of Lead and Territory_Routing_Rule__c.` |
| **Record Name Label** | `Territory Name` |
| **Data Type** | `Text` |
| **Allow Reports** | Ticked |
| **Allow Activities** | Unticked |
| **Track Field History** | Unticked |
| **Deployment Status** | `Deployed` |
| **Launch New Custom Tab Wizard after saving this custom object** | Ticked |

3. Click `Save`.
4. In the tab wizard, choose any tab style, accept the defaults, and click `Next` through every page, then `Save`.

### 2.2 Create the Fields

Use the **Generic Field Creation Procedure** for each row. The standard `Name` field was created with the object and needs no action.

| # | Data Type | Field Label | Field Name (Enter This) | Length | Attributes | Description to Paste |
|:--|:---|:---|:---|:---|:---|:---|
| S1 | `Text` | `Geographic Territory Code` | `Geographic_Territory_Code` | 10 | Tick `Required`. Tick `Unique` and select `Treat "ABC" and "abc" as duplicate values (case insensitive)`. Tick `External ID`. | `Authoritative territory token. Matched by VR08.` |
| S2 | `Text` | `Included Country Codes` | `Included_Country_Codes` | 255 | Tick `Required`. | `Pipe-delimited list of ISO country codes. Read by VR09.` |
| S3 | `Picklist` | `Default Billing Currency Code` | `Default_Billing_Currency_Code` | n/a | Select `Use global picklist value set`, then choose `Billing Currency Tokens`. If a `Restrict picklist to the values defined in the value set` checkbox is shown, tick it. | `Informational. The territory's usual billing currency.` |
| S4 | `Text` | `Territory Queue API Name` | `Territory_Queue_API_Name` | 80 | None | `Informational. API name of the Queue that receives this territory's leads.` |
| S5 | `Checkbox` | `Is Active` | `Is_Active` | n/a | Set `Default Value` to `Checked`. | `Read by the lookup filter on Lead.Sales_Territory__c.` |

### 2.3 Create the Roll-Up Summary Later

`Routing_Rule_Count__c` cannot be created until Phase 3 exists. It is created in step 3.4.

---

## Phase 3 — Child Object: `Territory_Routing_Rule__c`

*Plain-language purpose: build the reference table that records which country belongs to which territory and which queue receives it.*

### 3.1 Create the Object

1. Open `Setup` > `Object Manager`, click `Create`, then `Custom Object`.
2. Enter the values below.

| Setting | Entry |
|:---|:---|
| **Label** | `Territory Routing Rule` |
| **Plural Label** | `Territory Routing Rules` |
| **Object Name** | `Territory_Routing_Rule` |
| **Description** | `Reference mirror of routing logic. Child of Sales_Territory__c. Does not execute routing.` |
| **Record Name Label** | `Routing Rule ID` |
| **Data Type** | `Auto Number` |
| **Display Format** | `TRR-{0000}` |
| **Starting Number** | `1` |
| **Allow Reports** | Ticked |
| **Deployment Status** | `Deployed` |
| **Launch New Custom Tab Wizard after saving this custom object** | Unticked |

3. Click `Save`.

### 3.2 Create the Master-Detail Relationship First

Create this field **before any record exists** on this object. A `Master-Detail Relationship` cannot be added to an object that already holds records without a conversion workaround.

| # | Data Type | Related To | Field Label | Field Name (Enter This) | Attributes | Description to Paste |
|:--|:---|:---|:---|:---|:---|:---|
| C1 | `Master-Detail Relationship` | `Sales Territory` | `Sales Territory` | `Sales_Territory` | Leave `Child Relationship Name` and `Related List Label` at their defaults. Leave every sharing and reparenting option at its default. | `Relationship R2. Parent link to the territory this routing row resolves to.` |

Follow steps 3 to 8 of the **Generic Field Creation Procedure**, adjusting for the `Related To` selection screen that follows the data type.

### 3.3 Create the Remaining Fields

| # | Data Type | Field Label | Field Name (Enter This) | Length / Precision | Attributes | Description to Paste |
|:--|:---|:---|:---|:---|:---|:---|
| C2 | `Text` | `Country ISO Code` | `Country_ISO_Code` | 2 | Tick `Required`. | `Country resolved by this row. Two uppercase letters.` |
| C3 | `Text` | `Target Queue API Name` | `Target_Queue_API_Name` | 80 | Tick `Required`. | `API name of the Queue that receives leads from this country.` |
| C4 | `Number` | `Rule Priority` | `Rule_Priority` | Length 3, Decimal Places 0 | None | `Evaluation order for documentation purposes only.` |

### 3.4 Create the Roll-Up Summary on the Parent

1. Open `Setup` > `Object Manager` > `Sales Territory` > `Fields & Relationships` > `New`.
2. Select `Roll-Up Summary`, then click `Next`.
3. Enter the values below.

| Setting | Entry |
|:---|:---|
| **Field Label** | `Routing Rule Count` |
| **Field Name** | `Routing_Rule_Count` |
| **Description** | `COUNT of child Territory_Routing_Rule__c rows.` |
| **Summarized Object** | `Territory Routing Rules` |
| **Roll-Up Type** | `COUNT` |

4. Click `Next`, accept the field-level security and page layout defaults, and click `Save`.

---

## Phase 4 — `Lead` Fields and Lookup Filter

*Plain-language purpose: add the ten custom fields that capture raw values, hold rigid tokens, link each lead to its territory, and compute the size tier.*

Create the ten fields in the order below using the **Generic Field Creation Procedure** from `Setup` > `Object Manager` > `Lead`. Fields L1 to L7 and L10 are straightforward. The numbering skips from L7 to L10 on purpose: `L10` was added by `Change Request CR-01` after L8 and L9 were already named, and renumbering would break references elsewhere in this repository. L8 includes the lookup filter. L9 must come last because its formula reads `NumberOfEmployees`.

### 4.1 Fields L1 to L7 and L10

| # | Data Type | Field Label | Field Name (Enter This) | Length | Attributes | Description to Paste |
|:--|:---|:---|:---|:---|:---|:---|
| L1 | `Text` | `Intake Source Payload ID` | `Intake_Source_Payload_ID` | 40 | Tick `Unique` and select `Treat "ABC" and "abc" as duplicate values (case insensitive)`. Tick `External ID`. Do **not** tick `Required`. | `Raw-Preserved. Payload key payload_id. Format PL- plus six digits. Enforced by VR07.` |
| L2 | `Text` | `Intake Region Raw` | `Intake_Region_Raw` | 255 | None | `Raw-Preserved. Payload key region. Audit trail only, never used for routing.` |
| L3 | `Text` | `Intake Company Size Raw` | `Intake_Company_Size_Raw` | 255 | None | `Raw-Preserved. Payload key company_size. Audit trail only.` |
| L4 | `Text` | `Intake Currency Raw` | `Intake_Currency_Raw` | 255 | None | `Raw-Preserved. Payload key currency. Audit trail only.` |
| L5 | `Text` | `Country ISO Code` | `Country_ISO_Code` | 2 | None | `Intake-Translated. Payload key country. Two uppercase letters. Enforced by VR01, VR06, VR09.` |
| L6 | `Picklist` | `Billing Currency Code` | `Billing_Currency_Code` | n/a | Select `Use global picklist value set`, then choose `Billing Currency Tokens`. If a `Restrict picklist to the values defined in the value set` checkbox is shown, tick it. | `Intake-Translated. Payload key currency. Enforced by VR03.` |
| L7 | `Picklist` | `Geographic Territory Code` | `Geographic_Territory_Code` | n/a | Select `Enter values, with each value separated by a new line`, then enter `NAM`, `LATAM`, `EMEA`, `APAC`, one per line. Tick `Restrict picklist to the values defined in the value set`. | `Intake-Translated. Payload keys region and country. Routing key. Enforced by VR04, VR08, VR09.` |
| L10 | `Text` | `Intake Country Raw` | `Intake_Country_Raw` | 255 | None | `Raw-Preserved. Payload key country. Added by CR-01. Audit trail only, never used for routing.` |

### 4.2 Field L8 — The Lookup Relationship (R1) With Its Filter

1. Open `Setup` > `Object Manager` > `Lead` > `Fields & Relationships` > `New`.
2. Select `Lookup Relationship`, then click `Next`.
3. In `Related To`, select `Sales Territory`, then click `Next`.
4. Enter the values below.

| Setting | Entry |
|:---|:---|
| **Field Label** | `Sales Territory` |
| **Field Name** | `Sales_Territory` |
| **Description** | `Relationship R1. Intake-Translated link to the parent territory. Enforced by VR04, VR08, VR09 and the lookup filter.` |
| **Always require a value in this field in order to save a record** | Leave **unticked**. Rule `VR04` is the intended enforcement mechanism. |
| **Child Relationship Name** | Leave at the default, `Leads` |
| **Related List Label** | Leave at the default, `Leads` |
| **If the lookup record is deleted** | Select `Don't allow deletion of the lookup record that's part of a lookup relationship` |

5. In the `Lookup Filter` section on the same page, create the filter below.

| Lookup Filter Setting | Entry |
|:---|:---|
| **Filter Criteria, Field** | `Sales Territory: Is Active` |
| **Filter Criteria, Operator** | `equals` |
| **Filter Criteria, Value Type** | `Value` |
| **Filter Criteria, Value** | `True` |
| **Filter Type** | `Required` |
| **Error Message** | `Select an active Sales Territory.` |
| **Info Message** | `Only active territories can be linked to a Lead.` |
| **Enable this filter** | Ticked |

6. Click `Next`, accept the field-level security and page layout defaults, and click `Save`.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: A lookup filter governs what a user can pick. It is not guaranteed to be the only barrier for data loaded from a file. `VR08` and `VR09` back the filter up from the data side, and the smoke test and `docs/VALIDATION_TEST_MATRIX.md` confirm which mechanism actually fires.

### 4.3 Field L9 — The Computed Size Tier

1. Open `Setup` > `Object Manager` > `Lead` > `Fields & Relationships` > `New`.
2. Select `Formula`, then click `Next`.
3. Enter the values below.

| Setting | Entry |
|:---|:---|
| **Field Label** | `Account Size Tier` |
| **Field Name** | `Account_Size_Tier` |
| **Formula Return Type** | `Text` |

4. Click `Next`. Select the `Advanced Formula` tab and paste the formula below.

```text
IF(OR(ISBLANK(NumberOfEmployees), NumberOfEmployees < 1), "UNCLASSIFIED",
IF(NumberOfEmployees <= 10, "T1_MICRO",
IF(NumberOfEmployees <= 50, "T2_SMB",
IF(NumberOfEmployees <= 200, "T3_MID_MARKET", "T4_ENTERPRISE"))))
```

5. Under `Blank Field Handling`, select `Treat blank fields as blanks`.
6. Paste this into `Description`: `Formula-Derived. Computed from NumberOfEmployees. Cannot be edited or imported.`
7. Click `Check Syntax`. Confirm the message reads that no syntax errors were found.
8. Click `Next`, accept the field-level security and page layout defaults, and click `Save`.

---

## Phase 5 — Queues

*Plain-language purpose: create the five shared inboxes that leads will be routed into.*

Repeat the procedure below five times, using one row of the table each time.

1. Open `Setup`, type `Queues` in `Quick Find`, and select `Queues`.
2. Click `New`.
3. Enter the **Label** and **Queue Name** from the table. The **Queue Name** is the API name and must be typed exactly.
4. In `Supported Objects`, move `Lead` from `Available Objects` to `Selected Objects`.
5. In `Queue Members`, set the `Search` dropdown to `Users`, find your own user, and move it into `Selected Members`.
6. Leave `Queue Email` blank and click `Save`.

| # | Label | Queue Name (Enter This) |
|:--|:---|:---|
| Q1 | `Lead Queue NAM` | `Lead_Queue_NAM` |
| Q2 | `Lead Queue LATAM` | `Lead_Queue_LATAM` |
| Q3 | `Lead Queue EMEA` | `Lead_Queue_EMEA` |
| Q4 | `Lead Queue APAC` | `Lead_Queue_APAC` |
| Q5 | `Lead Queue Unrouted` | `Lead_Queue_Unrouted` |

---

## Phase 6 — Reference Data

*Plain-language purpose: enter the four territories and twelve country rows that the rest of the build depends on.*

### 6.1 Create the Four Territory Records

1. Click the `App Launcher`, then `All Items`, and search for `Sales Territories`.
2. Click `New` and enter one row of the table below per record.
3. Tick `Is Active` on every record.

| `Name` | `Geographic_Territory_Code__c` | `Included_Country_Codes__c` | `Default_Billing_Currency_Code__c` | `Territory_Queue_API_Name__c` |
|:---|:---|:---|:---|:---|
| `North America` | `NAM` | `\|US\|CA\|` | `USD` | `Lead_Queue_NAM` |
| `Latin America` | `LATAM` | `\|MX\|BR\|AR\|CL\|CO\|PE\|UY\|CR\|PA\|EC\|` | `USD` | `Lead_Queue_LATAM` |
| `Europe, Middle East and Africa` | `EMEA` | `\|GB\|IE\|DE\|FR\|NL\|BE\|LU\|CH\|AT\|ES\|PT\|IT\|SE\|NO\|DK\|FI\|PL\|CZ\|AE\|SA\|IL\|TR\|ZA\|NG\|KE\|EG\|` | `EUR` | `Lead_Queue_EMEA` |
| `Asia-Pacific` | `APAC` | `\|IN\|SG\|JP\|KR\|CN\|HK\|TW\|ID\|MY\|TH\|VN\|PH\|AU\|NZ\|` | `USD` | `Lead_Queue_APAC` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: In the `Included_Country_Codes__c` column, the backslashes shown in this table exist only so the table renders correctly in `Markdown`. In `Salesforce`, type the value with plain pipe characters and no backslashes, for example `|US|CA|`. Each value must begin and end with a pipe, because rule `VR09` searches for the pattern pipe, code, pipe.

### 6.2 Create the Twelve Routing Rule Rows

1. Open the `North America` territory record. In the `Related` tab, find the `Territory Routing Rules` related list and click `New`.
2. Enter the row values from the table below. The parent is pre-filled because you are creating the row from the parent record.
3. Repeat for every row, opening each row's parent territory first.

| Parent Territory | `Country_ISO_Code__c` | `Target_Queue_API_Name__c` | `Rule_Priority__c` |
|:---|:---|:---|:---|
| `North America` | `US` | `Lead_Queue_NAM` | 1 |
| `North America` | `CA` | `Lead_Queue_NAM` | 2 |
| `Latin America` | `MX` | `Lead_Queue_LATAM` | 1 |
| `Latin America` | `BR` | `Lead_Queue_LATAM` | 2 |
| `Europe, Middle East and Africa` | `GB` | `Lead_Queue_EMEA` | 1 |
| `Europe, Middle East and Africa` | `DE` | `Lead_Queue_EMEA` | 2 |
| `Europe, Middle East and Africa` | `FR` | `Lead_Queue_EMEA` | 3 |
| `Europe, Middle East and Africa` | `AE` | `Lead_Queue_EMEA` | 4 |
| `Asia-Pacific` | `IN` | `Lead_Queue_APAC` | 1 |
| `Asia-Pacific` | `SG` | `Lead_Queue_APAC` | 2 |
| `Asia-Pacific` | `AU` | `Lead_Queue_APAC` | 3 |
| `Asia-Pacific` | `JP` | `Lead_Queue_APAC` | 4 |

4. Open each territory record and confirm `Routing_Rule_Count__c` shows the expected count.

| Territory | Expected `Routing_Rule_Count__c` |
|:---|:---|
| `North America` | 2 |
| `Latin America` | 2 |
| `Europe, Middle East and Africa` | 4 |
| `Asia-Pacific` | 4 |

---

## Phase 7 — Validation Rules

*Plain-language purpose: install the nine gatekeepers that refuse any lead record that is incomplete, malformed, or self-contradictory.*

### 7.1 Procedure Applied to Every Rule

1. Open `Setup` > `Object Manager` > `Lead` > `Validation Rules`, then click `New`.
2. Enter the **Rule Name** exactly as shown in the rule's specification.
3. Tick `Active`.
4. Paste the **Description**.
5. Paste the **Error Condition Formula** into the formula box.
6. Click `Check Syntax` and confirm there are no errors.
7. Paste the **Error Message**.
8. Set **Error Location** as specified. For `Field`, select the named field from the dropdown.
9. Click `Save`.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: A `Validation Rule` formula describes the **bad** state. The rule blocks the save when the formula evaluates to `TRUE`. A formula that describes the good state will block every valid record and allow every invalid one.

### 7.2 Completeness Rules

#### `VR01_Require_Country_ISO`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks a save when the translated country code is blank.` |
| **Error Message** | `Country ISO Code is required. Translate the raw country value to a two-letter ISO code before saving.` |
| **Error Location** | `Field`: `Country ISO Code` |

```text
ISBLANK(Country_ISO_Code__c)
```

#### `VR02_Require_Employee_Count`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks a save when the employee count is blank.` |
| **Error Message** | `Employees is required. Convert the declared company-size band to a number before saving.` |
| **Error Location** | `Field`: `No. of Employees` |

```text
ISBLANK(NumberOfEmployees)
```

#### `VR03_Require_Billing_Currency`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks a save when no currency token is selected.` |
| **Error Message** | `Billing Currency Code is required. Select a currency token.` |
| **Error Location** | `Field`: `Billing Currency Code` |

```text
ISPICKVAL(Billing_Currency_Code__c, "")
```

#### `VR04_Require_Territory_Classification`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks a save when either the territory token or the territory lookup is blank.` |
| **Error Message** | `Both Geographic Territory Code and Sales Territory are required.` |
| **Error Location** | `Top of Page` |

```text
OR(
  ISPICKVAL(Geographic_Territory_Code__c, ""),
  ISBLANK(Sales_Territory__c)
)
```

### 7.3 Domain and Format Rules

#### `VR05_Employee_Count_Plausible_Range`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks an employee count below 1 or above 999,999.` |
| **Error Message** | `Employees must be between 1 and 999,999.` |
| **Error Location** | `Field`: `No. of Employees` |

```text
AND(
  NOT(ISBLANK(NumberOfEmployees)),
  OR(NumberOfEmployees < 1, NumberOfEmployees > 999999)
)
```

#### `VR06_Country_ISO_Format`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks any country code that is not exactly two uppercase letters.` |
| **Error Message** | `Country ISO Code must be exactly two uppercase letters, for example US.` |
| **Error Location** | `Field`: `Country ISO Code` |

```text
AND(
  NOT(ISBLANK(Country_ISO_Code__c)),
  NOT(REGEX(Country_ISO_Code__c, "[A-Z]{2}"))
)
```

#### `VR07_Payload_ID_Format`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks a blank payload ID and any ID that does not match PL- followed by six digits.` |
| **Error Message** | `Intake Source Payload ID must use the format PL- followed by six digits, for example PL-000001.` |
| **Error Location** | `Field`: `Intake Source Payload ID` |

```text
OR(
  ISBLANK(Intake_Source_Payload_ID__c),
  NOT(REGEX(Intake_Source_Payload_ID__c, "PL-[0-9]{6}"))
)
```

> 📌 **[DESIGN DECISION]**: `VR07` blocks a **blank** payload ID as well as a malformed one, because every lead in this scenario must be traceable to a payload record. A lead created by hand without a payload ID is therefore rejected. This follows the glossary's wording, which blocks anything that does not match the format.

### 7.4 Cross-Field Consistency Rules

#### `VR08_Territory_Code_Matches_Parent`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks a save when the lead's territory token differs from the token on its parent Sales Territory record.` |
| **Error Message** | `Geographic Territory Code must match the code on the selected Sales Territory.` |
| **Error Location** | `Field`: `Geographic Territory Code` |

```text
AND(
  NOT(ISBLANK(Sales_Territory__c)),
  NOT(ISPICKVAL(Geographic_Territory_Code__c, "")),
  TEXT(Geographic_Territory_Code__c) <> Sales_Territory__r.Geographic_Territory_Code__c
)
```

#### `VR09_Country_Belongs_To_Territory`

| Setting | Entry |
|:---|:---|
| **Description** | `Blocks a save when the country code is not inside the parent territory's Included_Country_Codes__c list.` |
| **Error Message** | `Country ISO Code does not belong to the selected Sales Territory.` |
| **Error Location** | `Field`: `Country ISO Code` |

```text
AND(
  NOT(ISBLANK(Sales_Territory__c)),
  NOT(ISBLANK(Country_ISO_Code__c)),
  NOT(CONTAINS(Sales_Territory__r.Included_Country_Codes__c, "|" & Country_ISO_Code__c & "|"))
)
```

### 7.5 Rule Verification Table

After saving all nine rules, open `Setup` > `Object Manager` > `Lead` > `Validation Rules` and confirm the list matches this table.

| Rule Name | Active | Error Location |
|:---|:---|:---|
| `VR01_Require_Country_ISO` | Yes | Field |
| `VR02_Require_Employee_Count` | Yes | Field |
| `VR03_Require_Billing_Currency` | Yes | Field |
| `VR04_Require_Territory_Classification` | Yes | Top of Page |
| `VR05_Employee_Count_Plausible_Range` | Yes | Field |
| `VR06_Country_ISO_Format` | Yes | Field |
| `VR07_Payload_ID_Format` | Yes | Field |
| `VR08_Territory_Code_Matches_Parent` | Yes | Field |
| `VR09_Country_Belongs_To_Territory` | Yes | Field |

---

## Phase 8 — Lead Assignment Rules

*Plain-language purpose: tell `Salesforce` which inbox a lead should land in, based on its territory token.*

### 8.1 Create the Rule

1. Open `Setup`, type `Lead Assignment Rules` in `Quick Find`, and select it.
2. Click `New`.
3. Enter **Rule Name** `Territory Routing`, tick `Active`, and click `Save`.
4. Open the saved rule and find the `Rule Entries` related list.

### 8.2 Create the Five Rule Entries

Click `New` in `Rule Entries` and create the entries in the order below. The **Sort Order** matters: `Salesforce` evaluates entries from lowest to highest and stops at the first match.

| Sort Order | Rule Criteria | Assign To | Queue |
|:---|:---|:---|:---|
| 1 | `Run this rule if the criteria are met`: `Lead: Geographic Territory Code` `equals` `NAM` | `Queue` | `Lead Queue NAM` |
| 2 | `Run this rule if the criteria are met`: `Lead: Geographic Territory Code` `equals` `LATAM` | `Queue` | `Lead Queue LATAM` |
| 3 | `Run this rule if the criteria are met`: `Lead: Geographic Territory Code` `equals` `EMEA` | `Queue` | `Lead Queue EMEA` |
| 4 | `Run this rule if the criteria are met`: `Lead: Geographic Territory Code` `equals` `APAC` | `Queue` | `Lead Queue APAC` |
| 5 | `Run this rule if the formula evaluates to true`: `TRUE` | `Queue` | `Lead Queue Unrouted` |

For every entry, leave `Do Not Reassign Owner` unticked and leave the email template blank.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Entry 5 is the catch-all. It must carry the highest sort order, because any entry placed after it would never be evaluated.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Only one `Lead Assignment Rules` rule can be active at a time. The org may already contain an active default rule. Confirm that `Territory Routing` is the only rule showing as active, and deactivate any other.

---

## Phase 9 — Smoke Test

*Plain-language purpose: prove the whole chain works with one good record and one deliberately bad one, before writing the full test matrix.*

### 9.1 Valid Record

1. Click the `App Launcher`, open `Sales`, click `Leads`, then `New`.
2. Enter the values below. Fields not listed stay blank.

| Field | Value |
|:---|:---|
| `FirstName` | `Smoke` |
| `LastName` | `Test` |
| `Email` | `smoke.test@example.com` |
| `Company` | `Smoke Test Co` |
| `Country` | `United States` |
| `NumberOfEmployees` | `120` |
| `LeadSource` | `Web` |
| `Intake_Source_Payload_ID__c` | `PL-900001` |
| `Intake_Country_Raw__c` | `USA` |
| `Intake_Region_Raw__c` | `United States of America` |
| `Intake_Company_Size_Raw__c` | `51-200` |
| `Intake_Currency_Raw__c` | `US Dollars` |
| `Country_ISO_Code__c` | `US` |
| `Billing_Currency_Code__c` | `USD` |
| `Geographic_Territory_Code__c` | `NAM` |
| `Sales_Territory__c` | `North America` |

3. Scroll to the bottom of the form and tick the checkbox `Assign using active assignment rule`. It is on the form by default and is **unticked** until you tick it.
4. Click `Save`.

| Expected Result | How to Check |
|:---|:---|
| The record saves with no error | A confirmation toast appears |
| `Account_Size_Tier__c` shows `T3_MID_MARKET` | Open the saved record and read the field |
| `OwnerId` shows `Lead Queue NAM` | Read the `Lead Owner` field on the saved record |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The rule does **not** run on its own when a lead is created on the `New` form. In the recorded build, a lead saved with the checkbox unticked stayed with its creator (`Lead Owner` showed the creator's name), and a lead saved with the checkbox ticked went to `Lead Queue NAM`. The checkbox is not remembered between saves. A lead whose `Lead Owner` still shows your own name saved correctly, but the assignment rule did not run. Use the table below.

| Fallback Order | Action |
|:---|:---|
| 0 | Tick `Assign using active assignment rule` on the form and save. If the lead is already saved, edit it, tick the box, and save again. This worked in the recorded build. |
| 1 | Load the lead through the `Data Import Wizard` and choose the `Territory Routing` rule in the assignment-rule dropdown on its first screen. `docs/VALIDATION_TEST_MATRIX.md` documents this as routing branch A, and it routed every loaded lead correctly. |
| 2 | If the checkbox is not on the form, open `Setup` > `Object Manager` > `Lead` > `Page Layouts` > `Lead Layout`, look for a field named `Assign using active assignment rule` in the fields palette, and drag it onto the layout. If it is not in the palette either, note that fact and use route 1. Do not invent a workaround. |

### 9.2 Deliberate Failure

1. Edit the smoke-test lead.
2. Change `Country_ISO_Code__c` from `US` to `DE`.
3. Click `Save`.

| Expected Result | Mechanism |
|:---|:---|
| The save is blocked with the message `Country ISO Code does not belong to the selected Sales Territory.` | `VR09_Country_Belongs_To_Territory` |

4. Click `Cancel`.

### 9.3 Clean Up

1. Delete the smoke-test lead, so that `PL-900001` is free again.
2. Open the `Recycle Bin` and permanently delete the record if `Unique` checks still reject `PL-900001` on re-entry.

---

## 📊 Phase 10 — Evidence Capture and Final Verification

### 10.1 Schema Builder Screenshot

1. Open `Setup`, type `Schema Builder` in `Quick Find`, and select it.
2. In the left panel, under `Objects`, tick only `Lead`, `Sales Territory`, and `Territory Routing Rule`.
3. Click `Auto-Layout` if the boxes overlap.
4. Tick `Show Element Names` if the option is available, so API names are visible.
5. Capture a screenshot showing the three objects and the two relationship lines.
6. Save it as `schema_builder_relationships.png` inside the `assets/` folder of the repository.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Schema Builder` has no field filter in the recorded org, so the `Lead` box lists every standard and custom field. Do not try to hide fields. Capture the whole canvas, then crop the image so the three objects and the two relationship lines stay legible, and keep the custom fields in view.

### 10.2 Final Verification Checklist

| # | Check | Where to Look | Expected |
|:--|:---|:---|:---|
| 1 | Custom objects | `Setup` > `Object Manager`, filter by custom | `Sales_Territory__c` and `Territory_Routing_Rule__c` |
| 2 | Custom fields on `Lead` | `Lead` > `Fields & Relationships`, filter by custom | 15 custom fields: the 10 built here, with API names matching `DATA_GLOSSARY.md`, plus 5 that ship with the org (`Product Interest`, `Current Generator(s)`, `SIC Code`, `Primary` and `Number of Locations`). Leave the 5 alone. |
| 3 | Custom fields on `Sales_Territory__c` | `Sales Territory` > `Fields & Relationships` | `Geographic_Territory_Code__c`, `Included_Country_Codes__c`, `Default_Billing_Currency_Code__c`, `Territory_Queue_API_Name__c`, `Is_Active__c`, `Routing_Rule_Count__c`, plus `Name` |
| 4 | Fields on `Territory_Routing_Rule__c` | `Territory Routing Rule` > `Fields & Relationships` | `Sales_Territory__c`, `Country_ISO_Code__c`, `Target_Queue_API_Name__c`, `Rule_Priority__c`, plus `Name` |
| 5 | Lookup filter | `Lead` > `Sales Territory` field > `Edit` | Filter active, type `Required` |
| 6 | Queues | `Setup` > `Queues` | 5 queues, each supporting `Lead` |
| 7 | Territory records | `Sales Territories` tab | 4 records, all `Is_Active__c` checked |
| 8 | Routing rule rows | Sum of `Routing_Rule_Count__c` | 12 |
| 9 | Validation rules | `Lead` > `Validation Rules` | 9 active rules matching section 7.5 |
| 10 | Assignment rule | `Setup` > `Lead Assignment Rules` | `Territory Routing` active, 5 entries. An inactive `Standard` rule that ships with the org is also listed. Leave it alone. |
| 11 | Picklists have no default | `Billing_Currency_Code__c` and `Geographic_Territory_Code__c` on a new lead form | Both start blank |
| 12 | Evidence | `assets/` folder | `schema_builder_relationships.png` present |

---

## 🔧 Troubleshooting

| Symptom | Likely Cause | Fix |
|:---|:---|:---|
| `Master-Detail Relationship` option is missing when adding the relationship | The object already contains records | Delete all records on `Territory_Routing_Rule__c`, then add the field |
| `Roll-Up Summary` option is missing on `Sales_Territory__c` | The `Master-Detail Relationship` from Phase 3 does not exist yet | Complete step 3.2 first |
| A formula or validation rule reports "Field Sales_Territory__r.Geographic_Territory_Code__c does not exist" | The `Lead` lookup field has a different API name, or `Sales_Territory__c` field S1 was named differently | Compare the API names to `DATA_GLOSSARY.md` and correct the field name |
| `VR09` blocks every lead, including valid ones | `Included_Country_Codes__c` was entered without the leading and trailing pipe, or with backslashes | Re-enter the value as `\|US\|CA\|`, but type plain pipe characters and no backslashes in `Salesforce`. The backslashes appear here only so the table renders. |
| `VR01` to `VR04` never fire on a blank picklist | `Use first value as default value` was ticked, or the field was marked required | Edit the field, untick the default option, and clear the required setting |
| Saving a lead gives "duplicate value" on `Intake_Source_Payload_ID__c` | An earlier record or a Recycle Bin record already holds that payload ID | Delete the earlier record and empty it from the `Recycle Bin` |
| `Country` rejects a value on save | `State and Country/Territory Picklists` is enabled and the value is not an exact standard country name, for example `USA` instead of `United States` | Enter the full standard name in `Country` and put the alias in `Intake_Country_Raw__c`, as set out in **Change Request CR-01** |
| Lead stays with your own user after save | The assignment rule did not run, because the `Assign using active assignment rule` checkbox was unticked | Tick the checkbox and save again, load through the `Data Import Wizard` with the rule chosen in its dropdown, or use the fallback table in section 9.1 |
| `Employees` shows `Unmapped` in the `Data Import Wizard` | The field's label is `No. of Employees` | Map the header to `No. of Employees` by hand on every run |
| `£` shows as `Â£` after a load | `Character Code` was not `Unicode (UTF-8)`, or the file was saved from a spreadsheet | Set `Character Code` on every run, and edit `CSV` files in `VS Code` only |
| Lookup shows no territories | No territory record has `Is_Active__c` checked, or the territory records do not exist | Complete Phase 6.1 and tick `Is Active` |

---

## 🔍 Platform Assumptions to Confirm on Screen

The following behaviors were described from general platform knowledge and were **not** verified against a live org when this runbook was first written. Each was then checked on screen during the build and the test run. The last column records what the recorded build showed.

| # | Assumption | Where It Is Confirmed | Outcome in the Recorded Build |
|:--|:---|:---|:---|
| 1 | A picklist built on a global value set can be restricted | Phases 2.2 and 4.1, fields S3 and L6 | **Confirmed.** Out-of-vocabulary rows were rejected on load (`TS-10a`, `TS-10b`). |
| 2 | A `Required` lookup filter is enforced on every save path, including data loaded from a file | Smoke test and test matrix | **Confirmed.** Enforced on the edit form (`TS-12a`) and on a file load (`TS-12b`). |
| 3 | `Lead Assignment Rules` can reference a custom picklist field in entry criteria | Phase 8.2 | **Confirmed.** Leads routed to the right queue by `Geographic_Territory_Code__c` (`TS-14`). |
| 4 | `TRUE` is accepted as a formula in a catch-all rule entry | Phase 8.2, entry 5 | **Confirmed as accepted.** No valid lead can reach the catch-all, so it cannot be demonstrated. |
| 5 | `Lead Assignment Rules` fire for a lead created in `Lightning Experience` | Phase 9.1, unresolved until tested | **Partly false, now resolved.** The rule does not run by default on the `New` form: with `Assign using active assignment rule` unticked the lead stayed with its creator. Ticked, the lead went to `Lead Queue NAM`. File loads route when the rule is chosen in the `Data Import Wizard` dropdown (`TS-14`, branch A). |
| 6 | A custom `Text` field can be the target of the `External ID` and `Unique` attributes together | Fields S1 and L1 | **Confirmed.** `Unique` enforced on the form and on file loads (`TS-11a`, `TS-11b`). |
| 7 | The `Schema Builder` screen is available in the org's `Setup` menu | Phase 10.1 | **Confirmed.** Screenshot captured. |

> ⚠️ **[ENVIRONMENT RISK]**: The `Salesforce Developer Edition` signup agreement states that Salesforce may terminate an org that has been inactive for 45 days. Log in regularly and capture every screenshot as soon as the corresponding phase is complete.

---

## 🔁 Hand-Off

| Next File | What It Consumes From This Runbook |
|:---|:---|
| `docs/SEMANTIC_TRANSLATION_MAP.md` | The token vocabularies and the 12-country seed set |
| `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` | The `To-Be` sequence: translation, validation gate, classification, routing |
| `payloads/web_form_payload_sample.json` | The seed-country constraint and the payload ID format |
| `docs/VALIDATION_TEST_MATRIX.md` | Rule formulas, expected error messages, and the outcome of Phase 9 |
