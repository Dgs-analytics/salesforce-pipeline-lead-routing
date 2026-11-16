# 📋 `DATA_GLOSSARY.md`

**Operational data dictionary for `salesforce-pipeline-lead-routing`.** Every object, field, relationship, controlled-vocabulary token, and validation rule in the build is defined here once, and every other file in the repository refers back to this one.

> 📋 **[EXECUTIVE MEMO]**: *This glossary is the single source of truth for the schema. If a field name, length, token, or rule identifier in any other file disagrees with this file, this file wins and the other file is wrong.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Build Environment** | Free `Salesforce Developer Edition` org, referred to in this repository as the `Salesforce Developer Sandbox` |
| **Object Count** | 3 (`Lead`, `Sales_Territory__c`, `Territory_Routing_Rule__c`) |
| **Custom Field Count on `Lead`** | 10 |
| **Validation Rule Count** | 9 (`VR01` to `VR09`) |
| **Data Used** | Synthetic records only |
| **Companion Files** | `docs/SEMANTIC_TRANSLATION_MAP.md`, `docs/SANDBOX_BUILD_RUNBOOK.md`, `docs/VALIDATION_TEST_MATRIX.md`, `payloads/web_form_payload_sample.json` |

### Naming Conventions

| Convention | Meaning | Example |
|:---|:---|:---|
| `__c` suffix | API name of a custom object or custom field | `Account_Size_Tier__c` |
| `__r` suffix | Relationship name used to traverse a lookup to its parent | `Sales_Territory__r` |
| No suffix | Standard `Salesforce` object or field | `Lead`, `NumberOfEmployees` |
| `VRnn_` prefix | `Validation Rules` identifier, `nn` is a two-digit sequence | `VR08_Territory_Code_Matches_Parent` |

### Derivation Type Legend

| Derivation Type | Definition |
|:---|:---|
| `Intake-Translated` | Value is produced by translating a raw payload value into a rigid token, following `docs/SEMANTIC_TRANSLATION_MAP.md`, before or during load |
| `Raw-Preserved` | Value is stored exactly as the payload delivered it, kept as an audit trail and never used for routing |
| `Formula-Derived` | Value is computed by the platform from other fields and cannot be edited or imported |
| `Relational` | Value is a link to a record in another object |
| `System` | Value is set by the platform or by `Lead Assignment Rules` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: This build separates a **raw** value from its **translated** value on purpose. The raw field keeps what the web form actually sent, and the translated field carries the rigid token that routing depends on. If both were collapsed into one field, the translation step would destroy its own audit trail.

---

## 🧱 Entity Registry

| # | Entity | API Name | Type | Position in Hierarchy | Record Name Pattern |
|:--|:---|:---|:---|:---|:---|
| 1 | Lead | `Lead` | Standard Object | Child of `Sales_Territory__c` | Standard (`FirstName` + `LastName`) |
| 2 | Sales Territory | `Sales_Territory__c` | Custom Object | Parent | `Text(80)` territory name |
| 3 | Territory Routing Rule | `Territory_Routing_Rule__c` | Custom Object | Child of `Sales_Territory__c` | `Auto Number` in the format `TRR-{0000}` |

## 🔗 Relationship Registry

| # | Child | Parent | Relationship Type | Field on Child | Relationship Name | Delete Behavior |
|:--|:---|:---|:---|:---|:---|:---|
| R1 | `Lead` | `Sales_Territory__c` | `Lookup Relationship` | `Sales_Territory__c` | `Sales_Territory__r` | Deleting a territory that has linked leads is blocked |
| R2 | `Territory_Routing_Rule__c` | `Sales_Territory__c` | `Master-Detail Relationship` | `Sales_Territory__c` | `Sales_Territory__r` | Deleting a territory deletes its routing rule rows |

| Relationship | Cardinality | Lookup Filter | Why This Type |
|:---|:---|:---|:---|
| R1 | Many `Lead` records to one `Sales_Territory__c` | Parent `Is_Active__c` must be checked | `Lead` is a standard object and cannot be the detail side of a `Master-Detail Relationship`, so a `Lookup Relationship` is the only option |
| R2 | Many `Territory_Routing_Rule__c` rows to one `Sales_Territory__c` | None | A rule row has no meaning without its territory, so the stricter relationship is correct, and it also enables the `Roll-Up Summary` field `Routing_Rule_Count__c` |

---

## 🗂️ Entity 1: `Lead`

### Group A — Standard Fields Used by This Build

| Field Label | API Name | Data Type | Length / Precision | Enforcement | Derivation Type | Source Payload Key |
|:---|:---|:---|:---|:---|:---|:---|
| First Name | `FirstName` | `Text` | 40 | None | `Intake-Translated` | `first_name` |
| Last Name | `LastName` | `Text` | 80 | Platform-required | `Intake-Translated` | `last_name` |
| Email | `Email` | `Email` | 80 | None | `Intake-Translated` | `email` |
| Company | `Company` | `Text` | 255 | Platform-required | `Intake-Translated` | `company_name` |
| Country | `Country` | `Picklist` (standard, org setting enabled) | Standard country list | Platform-enforced list | `Intake-Translated` | `country` |
| Employees | `NumberOfEmployees` | `Number` | 8,0 | `VR02`, `VR05` | `Intake-Translated` | `company_size` |
| Lead Source | `LeadSource` | `Picklist` | Standard value set | None | `Intake-Translated` | `lead_source` |
| Owner | `OwnerId` | `Lookup` to `User` or `Queue` | n/a | None | `System` | None |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The data type of the standard `Country` field depends on an org setting called `State and Country/Territory Picklists` in `Setup`. In this build's org the setting is **enabled** (confirmed by the dropdown on the `Lead` form, recorded as `Change Request CR-01` in `docs/SANDBOX_BUILD_RUNBOOK.md`), and it cannot be switched off once enabled. `Country` therefore accepts only full standard names such as `United States`, `United Kingdom`, `Canada`, and `Japan`, and rejects aliases such as `USA`, `U.K.`, and `CA`. For that reason the alias exactly as the payload delivered it is kept in `Intake_Country_Raw__c` (Group B), and `Country` holds the translated standard name.

### Group B — Raw Capture and Trace Fields

| Field Label | API Name | Data Type | Length | Enforcement | Derivation Type | Source Payload Key |
|:---|:---|:---|:---|:---|:---|:---|
| Intake Source Payload ID | `Intake_Source_Payload_ID__c` | `Text`, `External ID`, `Unique` | 40 | `VR07` | `Raw-Preserved` | `payload_id` |
| Intake Country Raw | `Intake_Country_Raw__c` | `Text` | 255 | None | `Raw-Preserved` | `country` |
| Intake Region Raw | `Intake_Region_Raw__c` | `Text` | 255 | None | `Raw-Preserved` | `region` |
| Intake Company Size Raw | `Intake_Company_Size_Raw__c` | `Text` | 255 | None | `Raw-Preserved` | `company_size` |
| Intake Currency Raw | `Intake_Currency_Raw__c` | `Text` | 255 | None | `Raw-Preserved` | `currency` |

> 📌 **[DESIGN OBJECTIVE]**: The four `Intake_*_Raw__c` fields are sized at 255 characters, which is the maximum for a `Text` field. This is how the repository meets its zero-truncation objective for raw values. `Company` is also 255 characters. `Country` is a platform picklist with no length setting, so it cannot hold a raw alias, which is why `Intake_Country_Raw__c` exists.

### Group C — Classification Fields

| Field Label | API Name | Data Type | Length | Enforcement | Derivation Type | Source |
|:---|:---|:---|:---|:---|:---|:---|
| Country ISO Code | `Country_ISO_Code__c` | `Text` | 2 | `VR01`, `VR06`, `VR09` | `Intake-Translated` | `country` |
| Billing Currency Code | `Billing_Currency_Code__c` | `Picklist`, restricted | Value set defined in the Token Registry | `VR03` | `Intake-Translated` | `currency` |
| Geographic Territory Code | `Geographic_Territory_Code__c` | `Picklist`, restricted | Value set defined in the Token Registry | `VR04`, `VR08`, `VR09` | `Intake-Translated` | `region` and `country` |
| Account Size Tier | `Account_Size_Tier__c` | `Formula (Text)` | Output of 14 characters or fewer | Inherits `VR02`, `VR05` | `Formula-Derived` | `NumberOfEmployees` |

### Group D — Relational Field

| Field Label | API Name | Data Type | Target Object | Enforcement | Derivation Type | Source |
|:---|:---|:---|:---|:---|:---|:---|
| Sales Territory | `Sales_Territory__c` | `Lookup` | `Sales_Territory__c` | `VR04`, `VR08`, `VR09`, lookup filter | `Relational` | `region` and `country` |

---

## 🗂️ Entity 2: `Sales_Territory__c`

| Field Label | API Name | Data Type | Length | Attributes | Purpose |
|:---|:---|:---|:---|:---|:---|
| Territory Name | `Name` | `Text` | 80 | Platform-required | Human-readable territory label |
| Geographic Territory Code | `Geographic_Territory_Code__c` | `Text` | 10 | Required, `Unique`, `External ID` | Authoritative token for the territory, matched by `VR08` |
| Included Country Codes | `Included_Country_Codes__c` | `Text` | 255 | Required | Pipe-delimited list of ISO country codes, read by `VR09` |
| Default Billing Currency Code | `Default_Billing_Currency_Code__c` | `Picklist`, restricted | n/a | Informational | Records the territory's usual currency and enforces nothing |
| Territory Queue API Name | `Territory_Queue_API_Name__c` | `Text` | 80 | Informational | Records the `Queue` that receives this territory's leads |
| Is Active | `Is_Active__c` | `Checkbox` | n/a | Default checked | Read by the lookup filter on R1 |
| Routing Rule Count | `Routing_Rule_Count__c` | `Roll-Up Summary` | `COUNT` | Calculated | Counts child `Territory_Routing_Rule__c` rows |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Included_Country_Codes__c` is a `Text` field and not a `Long Text Area`, because `Validation Rules` cannot reference `Long Text Area` fields in a formula. The 255-character limit comfortably holds the seed lists below, which are the longest at 79 characters.

## 🗂️ Entity 3: `Territory_Routing_Rule__c`

| Field Label | API Name | Data Type | Length | Attributes | Purpose |
|:---|:---|:---|:---|:---|:---|
| Routing Rule ID | `Name` | `Auto Number` | `TRR-{0000}` | Platform-generated | Row identifier |
| Sales Territory | `Sales_Territory__c` | `Master-Detail Relationship` | n/a | Required by definition | Parent link, relationship R2 |
| Country ISO Code | `Country_ISO_Code__c` | `Text` | 2 | Required | Country that this row resolves |
| Target Queue API Name | `Target_Queue_API_Name__c` | `Text` | 80 | Required | `Queue` that receives leads from this country |
| Rule Priority | `Rule_Priority__c` | `Number` | 3,0 | Optional | Evaluation order for documentation purposes |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Territory_Routing_Rule__c` is a **reference mirror** of the routing logic. The logic that actually moves a lead into a `Queue` lives in `Lead Assignment Rules` in `Setup`. Editing a rule row does **not** change routing, and editing an assignment rule does **not** update the rows. Country-to-territory membership is also stored in `Included_Country_Codes__c`, which is the copy that `VR09` actually enforces. Three places hold related facts, so treat any disagreement between them as a defect.

---

## 🔑 Token Registry

Tokens are the rigid vocabulary values that replace free-typed text. Every token in this registry is case-sensitive.

### Territory Tokens (`Geographic_Territory_Code__c`)

| Token | Territory Name | Default Currency | Queue API Name | Included Country Codes (`Included_Country_Codes__c`) |
|:---|:---|:---|:---|:---|
| `NAM` | North America | `USD` | `Lead_Queue_NAM` | `\|US\|CA\|` |
| `LATAM` | Latin America | `USD` | `Lead_Queue_LATAM` | `\|MX\|BR\|AR\|CL\|CO\|PE\|UY\|CR\|PA\|EC\|` |
| `EMEA` | Europe, Middle East and Africa | `EUR` | `Lead_Queue_EMEA` | `\|GB\|IE\|DE\|FR\|NL\|BE\|LU\|CH\|AT\|ES\|PT\|IT\|SE\|NO\|DK\|FI\|PL\|CZ\|AE\|SA\|IL\|TR\|ZA\|NG\|KE\|EG\|` |
| `APAC` | Asia-Pacific | `USD` | `Lead_Queue_APAC` | `\|IN\|SG\|JP\|KR\|CN\|HK\|TW\|ID\|MY\|TH\|VN\|PH\|AU\|NZ\|` |

| Additional Queue | API Name | Purpose |
|:---|:---|:---|
| Catch-all | `Lead_Queue_Unrouted` | Final entry in `Lead Assignment Rules`, receives any lead that matches no territory |

> 📌 **[DESIGN ASSUMPTION]**: The country lists are illustrative, not exhaustive. A country absent from every list fails `VR09` by design. Default currencies are illustrative business assumptions for the scenario and are not derived from the career blueprint.

### Currency Tokens (`Billing_Currency_Code__c`)

| Token | Currency |
|:---|:---|
| `USD` | United States Dollar |
| `EUR` | Euro |
| `GBP` | British Pound Sterling |
| `INR` | Indian Rupee |
| `AUD` | Australian Dollar |
| `CAD` | Canadian Dollar |
| `SGD` | Singapore Dollar |

### Size Tier Tokens (`Account_Size_Tier__c`)

| Token | Condition on `NumberOfEmployees` | Intended Handling Band |
|:---|:---|:---|
| `T1_MICRO` | 1 to 10 | Micro account |
| `T2_SMB` | 11 to 50 | Small business |
| `T3_MID_MARKET` | 51 to 200 | Mid-market |
| `T4_ENTERPRISE` | 201 or more | Enterprise |
| `UNCLASSIFIED` | Blank, zero, or negative | Defensive value only, unreachable while `VR02` and `VR05` are active |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Account_Size_Tier__c` is a `Formula (Text)` field. It cannot be edited by a user, set by an import, or mapped from a payload. Any attempt to load a tier directly is the wrong design, and the correct move is to translate the payload's company size into `NumberOfEmployees` and let the formula do the rest. The band boundaries are design assumptions chosen to match common web-form size bands, and they are not blueprint data points.

### Payload Identifier Token (`Intake_Source_Payload_ID__c`)

| Attribute | Value |
|:---|:---|
| Format | The literal prefix `PL-` followed by exactly six digits |
| Example | `PL-000001` |
| Role | `External ID` that ties each `Lead` to exactly one record in `payloads/web_form_payload_sample.json`, and blocks duplicate loads through the `Unique` attribute |
| Enforcement | `VR07` |

---

## 🧭 Field Lineage (Vertical Sequence)

The block below traces one synthetic value from raw payload to routed record. The values are illustrative.

```text
┌──────────────────────────────────────────────────────────────┐
│  RAW PAYLOAD KEY            country = "USA"                  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  RAW-PRESERVED FIELD        Intake_Country_Raw__c = "USA"    │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  TRANSLATED FIELD           Country = "United States"        │
│  Standard country name from the Alias-Resolve step           │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  TRANSLATED FIELD           Country_ISO_Code__c = "US"       │
│  Gate: VR01 (present), VR06 (two uppercase letters)          │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  CLASSIFICATION FIELD       Geographic_Territory_Code__c     │
│                             = "NAM"                          │
│  Gate: VR04 (present), VR09 ("US" is inside NAM's list)      │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  RELATIONAL FIELD           Sales_Territory__c → the NAM     │
│                             parent record                    │
│  Gate: VR08 (child code equals parent code)                  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  SYSTEM FIELD               OwnerId = Lead_Queue_NAM         │
│  Set by Lead Assignment Rules                                │
└──────────────────────────────────────────────────────────────┘
```

---

## 🛡️ Validation Rule Cross-Reference

Plain-language behavior is defined here. The exact formula text and error messages are specified in `docs/SANDBOX_BUILD_RUNBOOK.md`.

| Rule ID | API Name | Family | Fields Protected | Behavior |
|:---|:---|:---|:---|:---|
| `VR01` | `VR01_Require_Country_ISO` | Completeness | `Country_ISO_Code__c` | Blocks a save when the translated country code is blank |
| `VR02` | `VR02_Require_Employee_Count` | Completeness | `NumberOfEmployees` | Blocks a save when the employee count is blank |
| `VR03` | `VR03_Require_Billing_Currency` | Completeness | `Billing_Currency_Code__c` | Blocks a save when no currency token is selected |
| `VR04` | `VR04_Require_Territory_Classification` | Completeness | `Geographic_Territory_Code__c`, `Sales_Territory__c` | Blocks a save when either the territory token or the territory lookup is blank |
| `VR05` | `VR05_Employee_Count_Plausible_Range` | Domain Integrity | `NumberOfEmployees` | Blocks a value below 1 or above 999,999 |
| `VR06` | `VR06_Country_ISO_Format` | Format Integrity | `Country_ISO_Code__c` | Blocks anything other than exactly two uppercase letters |
| `VR07` | `VR07_Payload_ID_Format` | Format Integrity | `Intake_Source_Payload_ID__c` | Blocks anything that does not match the `PL-` plus six digits format |
| `VR08` | `VR08_Territory_Code_Matches_Parent` | Cross-Field Consistency | `Geographic_Territory_Code__c`, `Sales_Territory__c` | Blocks a save when the lead's territory token differs from the token on its parent territory record |
| `VR09` | `VR09_Country_Belongs_To_Territory` | Cross-Field Consistency | `Country_ISO_Code__c`, `Sales_Territory__c` | Blocks a save when the country code is not inside the parent territory's `Included_Country_Codes__c` list |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: `Restricted Picklist` settings and `Validation Rules` fail differently. A restricted picklist rejects an out-of-vocabulary value at the data layer, before any rule runs, so a bad `Billing_Currency_Code__c` token never reaches `VR03`. Test cases in `docs/VALIDATION_TEST_MATRIX.md` therefore label which mechanism is expected to fire.

---

## 🔍 Governance Notes

| # | Observation | Consequence |
|:--|:---|:---|
| 1 | The territory token exists on `Lead` as a picklist, on `Sales_Territory__c` as a text field, and inside `Included_Country_Codes__c` as membership | Deliberate denormalization so `Lead Assignment Rules` can route on a stored picklist value. `VR08` and `VR09` exist to detect drift between the copies |
| 2 | `Account_Size_Tier__c` is computed while `Geographic_Territory_Code__c` is translated at intake | Tier cannot drift, but territory classification depends on the intake translation being correct. Computing territory automatically would require `Flow`, which is outside this repository's zero-script boundary |
| 3 | Field API names cannot be changed after creation without breaking references | Create every field with the exact API name in this glossary on the first attempt |
| 4 | `Intake_Source_Payload_ID__c` is both `Unique` and an `External ID` | A second load of the same payload is rejected, which makes test runs repeatable only after deleting the earlier record |

---

## 🔁 Hand-Off

| Next File | Dependency on This Glossary |
|:---|:---|
| `docs/SANDBOX_BUILD_RUNBOOK.md` | Creates every object, field, relationship, token set, and rule defined above, using these exact API names |
| `docs/SEMANTIC_TRANSLATION_MAP.md` | Defines how each raw payload value becomes the tokens in the Token Registry, including the rule for converting a declared company-size band into `NumberOfEmployees` |
| `payloads/web_form_payload_sample.json` | Must use the payload keys listed in the `Source Payload Key` columns: `payload_id`, `first_name`, `last_name`, `email`, `company_name`, `country`, `region`, `company_size`, `currency`, `lead_source` |
| `docs/VALIDATION_TEST_MATRIX.md` | Contains one test per rule in the cross-reference table above |
