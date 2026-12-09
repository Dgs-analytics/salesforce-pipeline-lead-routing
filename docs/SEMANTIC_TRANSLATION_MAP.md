# 📋 `SEMANTIC_TRANSLATION_MAP.md`

**Skill evidence file: Data Semantic & Translation Mapping.** This document defines how every raw value in a web-form `JSON` payload is translated into the rigid tokens defined in `DATA_GLOSSARY.md`, which values are held back because they cannot be translated safely, and which `Validation Rule` catches each failure if the translation step is skipped or done wrongly.

> 📋 **[EXECUTIVE MEMO]**: *Marketing, sales operations, and reporting each describe the same lead in different words. This map is the agreed translation between those vocabularies. It contains no code. Every rule is a lookup table, a precedence order, or a decision test that a person, a form designer, or an integration developer can apply the same way every time.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Skill Demonstrated** | **Data Semantic & Translation Mapping** (Skill) |
| **Analysis Classification** | Descriptive / Diagnostic |
| **Tools Used** | `Markdown` for the rule documentation. The process lane that shows this layer in context is part of the canvas described in `docs/AS_IS_TO_BE_GAP_ANALYSIS.md`. |
| **Authoritative Vocabulary** | `DATA_GLOSSARY.md` |
| **Upstream Standards Referenced** | `ISO 3166-1 alpha-2` for country codes, `ISO 4217` for currency codes |
| **Input Format** | `JSON` payload with 10 keys, defined in the Payload Key Map below |
| **Companion Files** | `DATA_GLOSSARY.md`, `docs/SANDBOX_BUILD_RUNBOOK.md`, `payloads/web_form_payload_sample.json`, `docs/VALIDATION_TEST_MATRIX.md` |

---

## 🧠 Skill Layer Statement

| Dimension | Detail |
|:---|:---|
| **What the skill does** | Translates messy, cross-departmental business language into strict logic definitions and taxonomies that tools or developers can execute without data corruption |
| **Problem in this repository** | A web form sends free-typed text. `Salesforce` needs rigid tokens. The two cannot be connected without an explicit, agreed translation. |
| **What this file proves** | The analyst can name the ambiguities, decide each one explicitly, document the decision, and show where the platform backs up the decision |
| **What a reviewer can verify** | Every rule has a stated outcome, every outcome has a code, and every failure class has a named `Validation Rule` behind it |

---

## 🗣️ Semantic Alignment Table

The same real-world fact is named differently by the people and systems that touch it. The canonical term is the one this repository uses everywhere else.

| Concept | Payload Term (Marketing Form) | CRM Term (`Lead` Object) | Canonical Term | Governing Field | Definition Used in This Repository |
|:---|:---|:---|:---|:---|:---|
| Where the prospect is | `country` | `Country` (standard name) and `Intake_Country_Raw__c` (raw) | Country ISO Code | `Country_ISO_Code__c` | A two-letter code from `ISO 3166-1 alpha-2` identifying the prospect's country |
| Marketing geography | `region` | none | Intake Region Raw | `Intake_Region_Raw__c` | A free-typed geographic label with **no ownership meaning**. Evidence only. |
| Sales ownership unit | none | none | Geographic Territory Code | `Geographic_Territory_Code__c` | A sales-ownership unit **defined by country membership**. This is the routing key. |
| Company scale | `company_size` | `NumberOfEmployees` | Employees, then Account Size Tier | `NumberOfEmployees`, `Account_Size_Tier__c` | A whole number of employees, from which the tier is computed |
| Commercial currency | `currency` | none | Billing Currency Code | `Billing_Currency_Code__c` | The currency the account will be billed in, from `ISO 4217`, limited to seven tokens |
| Acquisition channel | `lead_source` | `LeadSource` | Lead Source | `LeadSource` | The channel the lead arrived through. Always `Web` in this scenario. |
| Record identity | `payload_id` | none | Intake Source Payload ID | `Intake_Source_Payload_ID__c` | The unique token tying a lead to one payload record |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **Region and territory are not synonyms.** A region is a label a marketer typed. A territory is a sales-ownership unit with a defined country list. Treating them as the same field is the root cause of mis-routed leads, and the rules below keep them apart: territory is derived from **country**, and region is used only as a cross-check.

---

## 🔑 Payload Key Map

| # | Payload Key | Raw Landing Field | Translated Field | Translation Class | Rule Set |
|:--|:---|:---|:---|:---|:---|
| 1 | `payload_id` | `Intake_Source_Payload_ID__c` | none | `Normalize` | Rule Set 5 |
| 2 | `first_name` | `FirstName` | none | `Pass-Through` | Rule Set 5 |
| 3 | `last_name` | `LastName` | none | `Pass-Through` | Rule Set 5 |
| 4 | `email` | `Email` | none | `Pass-Through` | Rule Set 5 |
| 5 | `company_name` | `Company` | none | `Pass-Through` | Rule Set 5 |
| 6 | `country` | `Intake_Country_Raw__c` (as sent), and `Country` (standard name) | `Country_ISO_Code__c` | `Alias-Resolve` | Rule Set 1 |
| 7 | `region` | `Intake_Region_Raw__c` | `Geographic_Territory_Code__c` (cross-check only) | `Alias-Resolve` plus `Cross-Check` | Rule Set 2 |
| 8 | `company_size` | `Intake_Company_Size_Raw__c` | `NumberOfEmployees`, then `Account_Size_Tier__c` | `Band-To-Number` | Rule Set 3 |
| 9 | `currency` | `Intake_Currency_Raw__c` | `Billing_Currency_Code__c` | `Alias-Resolve` | Rule Set 4 |
| 10 | `lead_source` | `LeadSource` | none | `Alias-Resolve` | Rule Set 5 |

### Translation Classes

| Class | Definition |
|:---|:---|
| `Pass-Through` | The value is stored as received after trimming. Nothing is interpreted. |
| `Normalize` | The value is cleaned to one canonical spelling, with no change in meaning |
| `Alias-Resolve` | Many accepted spellings resolve to exactly one token through a lookup table |
| `Band-To-Number` | A declared range or phrase is converted to one whole number by a stated rule |
| `Cross-Check` | A value is not stored as a classification. It is compared against another value to detect contradiction. |

> 📌 **[DESIGN OBJECTIVE]**: Every raw value is preserved in a `Raw-Preserved` field, and every translated value lands in a separate field. The translation never overwrites the evidence of what the form sent.

---

## 🧭 Translation Sequence (Vertical)

The ten steps below run in order for each payload record. A record that reaches step 10 without a hold is cleared to load.

```text
┌──────────────────────────────────────────────────────────────┐
│  STEP 1 — NORMALIZE                                          │
│  Apply N1 to N6 to every text value                          │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 2 — CHECK PRESENCE                                     │
│  Blank required value → HOLD with TR-MISSING                 │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 3 — RESOLVE COUNTRY                                    │
│  Rule Set 1 → Country_ISO_Code__c                            │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 4 — DERIVE TERRITORY                                   │
│  Look up the country in the territory country lists          │
│  → Geographic_Territory_Code__c and Sales_Territory__c       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 5 — CROSS-CHECK REGION                                 │
│  Rule Set 2 → agree, uninformative, known divergence,        │
│  or contradiction (HOLD with TR-CONFLICT)                    │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 6 — RESOLVE CURRENCY                                   │
│  Rule Set 4 → Billing_Currency_Code__c                       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 7 — TRANSLATE COMPANY SIZE                             │
│  Rule Set 3 → NumberOfEmployees, tier band checked           │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 8 — RESOLVE LEAD SOURCE AND IDENTITY FIELDS            │
│  Rule Set 5                                                  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 9 — CHECK IDENTITY UNIQUENESS                          │
│  Duplicate payload_id in the batch → HOLD with TR-DUPLICATE  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STEP 10 — DECIDE                                            │
│  Every step clear → LOAD. Any hold → HOLD with its code.     │
└──────────────────────────────────────────────────────────────┘
```

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The sequence reports the **first** hold it reaches. A record with two defects shows only one code. When the first defect is fixed, the second will surface. The worked seed set below deliberately carries one defect per held record so that each code can be demonstrated cleanly.

---

## 🔧 Normalization Rules

These apply to every text value before any lookup.

| Rule | Operation | Example Before | Example After |
|:---|:---|:---|:---|
| `N1` | Trim leading and trailing spaces and collapse repeated internal spaces | `  United   States ` | `United States` |
| `N2` | Compare case-insensitively | `united states` | matches `United States` |
| `N3` | Remove periods | `U.K.` | `UK` |
| `N4` | Remove diacritics | `México` | `Mexico` |
| `N5` | Replace `&` with `and` | `US & Canada` | `US and Canada` |
| `N6` | Treat a value as **blank** when its key is absent, its value is `null`, it is an empty string, or it contains only whitespace | `"currency": null` | blank |

---

## Rule Set 1 — Country

*Purpose: convert any accepted spelling of a country into its two-letter code, and reject what cannot be resolved with certainty.*

### 1.1 Country Alias Table

After normalization, a `country` value must match one alias in the table. Output tokens are uppercase.

| Token (`Country_ISO_Code__c`) | Standard Country Name | Territory Token | Accepted Aliases |
|:---|:---|:---|:---|
| `US` | `United States` | `NAM` | `US`, `USA`, `United States`, `United States of America` |
| `CA` | `Canada` | `NAM` | `CA`, `CAN`, `Canada` |
| `MX` | `Mexico` | `LATAM` | `MX`, `MEX`, `Mexico` |
| `BR` | `Brazil` | `LATAM` | `BR`, `BRA`, `Brazil`, `Brasil` |
| `GB` | `United Kingdom` | `EMEA` | `GB`, `GBR`, `UK`, `United Kingdom`, `Great Britain` |
| `DE` | `Germany` | `EMEA` | `DE`, `DEU`, `Germany`, `Deutschland` |
| `FR` | `France` | `EMEA` | `FR`, `FRA`, `France` |
| `AE` | `United Arab Emirates` | `EMEA` | `AE`, `ARE`, `UAE`, `United Arab Emirates` |
| `IN` | `India` | `APAC` | `IN`, `IND`, `India` |
| `SG` | `Singapore` | `APAC` | `SG`, `SGP`, `Singapore` |
| `AU` | `Australia` | `APAC` | `AU`, `AUS`, `Australia` |
| `JP` | `Japan` | `APAC` | `JP`, `JPN`, `Japan` |

### 1.2 Country Decision Rules

| # | Condition | Outcome |
|:---|:---|:---|
| 1.2.1 | `country` is blank | `HOLD`, `TR-MISSING` |
| 1.2.2 | `country` matches exactly one alias | Resolve to its token |
| 1.2.3 | `country` matches no alias, including valid countries outside the 12-country seed set | `HOLD`, `TR-UNMAPPED` |
| 1.2.4 | `country` is written in a non-Latin script | `HOLD`, `TR-UNMAPPED` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **`UK` is not an `ISO 3166-1 alpha-2` code.** The code for the United Kingdom is `GB`. Users type `UK` constantly, so it is an accepted alias that resolves to `GB`, and the stored token is always `GB`. A rule that stored `UK` would be rejected by `VR09`, because `UK` is not in any territory's `Included_Country_Codes__c` list.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **Two-letter country codes collide with US state abbreviations.** `CA` is Canada and also California. `IN` is India and also Indiana. In this repository the `country` payload key is read as a country, never as a state, so `CA` always resolves to Canada and `IN` always resolves to India. If a future payload adds a `state` key, these collisions must be re-examined.

> 📌 **[DESIGN ASSUMPTION]**: The alias table covers 12 countries because the build in `docs/SANDBOX_BUILD_RUNBOOK.md` seeds 12 routing rows. The territory country lists in `DATA_GLOSSARY.md` are wider. A country that is valid in a territory list but absent from this alias table is held back, not guessed.

> ⚠️ **[AMENDMENT APPLIED]**: `Change Request CR-01` in `docs/SANDBOX_BUILD_RUNBOOK.md` **is applied** in this build, because the org's country picklist is enabled. The raw `country` value is stored in `Intake_Country_Raw__c` exactly as sent, and the standard `Country` field is set to the **Standard Country Name** column above. No other part of this rule set changes. A record whose `country` has no alias is held under `TR-UNMAPPED`, so it never reaches the picklist and is never rejected by it.

---

## Rule Set 2 — Region and Territory

*Purpose: derive the routing territory from country, and use the marketing region only to detect contradictions.*

### 2.1 Territory Derivation

The territory token is **always** derived from the resolved country, using the `Territory Token` column of the Country Alias Table, which mirrors `Included_Country_Codes__c` in `DATA_GLOSSARY.md`. The `region` value is never the source of the territory token.

### 2.2 Region Alias Table

This table converts a `region` value to the territory token it implies. It is evidence for the cross-check and is never stored as a classification.

| Implied Token | Accepted Region Aliases |
|:---|:---|
| `NAM` | `North America`, `N America`, `US and Canada`, `United States and Canada` |
| `LATAM` | `LATAM`, `Latin America`, `South America`, `Central America` |
| `EMEA` | `EMEA`, `Europe`, `EU`, `Middle East`, `MEA`, `Africa`, `UK and Ireland` |
| `APAC` | `APAC`, `Asia Pacific`, `Asia-Pacific`, `Asia`, `Oceania`, `ANZ` |

| Class | Region Values | Meaning |
|:---|:---|:---|
| Uninformative | `Americas`, `AMER`, `NA`, `N/A`, `Global`, `Worldwide`, `Other`, `Rest of World`, a blank value, or any value not in the alias table above | Carries no usable geographic signal. The record proceeds and the country decides. |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **`NA` is not North America.** In free-typed forms `NA` is as likely to mean "not applicable" as "North America". This map classifies it as uninformative, so it can never contradict a country and can never silently assign a territory.

### 2.3 Cross-Check Decision Rules

| # | Condition | Outcome |
|:---|:---|:---|
| 2.3.1 | `region` is uninformative | `CLEAR`. The country-derived token stands. |
| 2.3.2 | `region` implies the same token as the country-derived token | `CLEAR` |
| 2.3.3 | `region` implies a different token, and the pair is listed in the Known Divergence table below | `CLEAR`. The country-derived token stands. |
| 2.3.4 | `region` implies a different token, and the pair is not in the Known Divergence table | `HOLD`, `TR-CONFLICT` |

### 2.4 Known Divergence Table

A known divergence is a pair where marketing geography and sales territory disagree **by design**.

| Country | Region Value | Region Implies | Country Derives | Reason |
|:---|:---|:---|:---|:---|
| `MX` | `North America` | `NAM` | `LATAM` | Mexico is geographically part of North America. In this territory design it belongs to `LATAM`, so the sales territory wins. |

> 📌 **[DESIGN DECISION]**: The precedence order is **country, then known divergence, then region**. Country is a fact the prospect stated about themselves, region is a label the form interpreted, and the territory design is a business decision. When the three conflict, the business decision applied through country governs.

---

## Rule Set 3 — Company Size

*Purpose: convert a declared size, which may be a band, a phrase, or an estimate, into one whole number, without letting a band silently straddle two size tiers.*

### 3.1 Tier Boundaries

The boundaries below come from `DATA_GLOSSARY.md`.

| Token | `NumberOfEmployees` Range |
|:---|:---|
| `T1_MICRO` | 1 to 10 |
| `T2_SMB` | 11 to 50 |
| `T3_MID_MARKET` | 51 to 200 |
| `T4_ENTERPRISE` | 201 or more |

### 3.2 Parsing Rules

| Step | Rule | Example Before | Example After |
|:---|:---|:---|:---|
| `S1` | Remove thousands separators | `1,001+` | `1001+` |
| `S2` | Remove the words `employees`, `employee`, `staff`, `people`, `approx`, `approximately`, `about`, `around`, and the symbol `~` | `~120 employees` | `120` |
| `S3` | Convert the phrases `just me`, `solo`, `self-employed`, and `freelance` to `1` | `just me` | `1` |
| `S4` | Read a single whole number as both its own lower and upper bound | `50` | lower 50, upper 50 |
| `S5` | Read a range written with a hyphen, an en dash, or the word `to` as a lower bound and an upper bound | `51-200` | lower 51, upper 200 |
| `S6` | Read a value ending in `+` as a lower bound with no upper bound | `1001+` | lower 1001, upper none |
| `S7` | Anything that matches none of S4 to S6 after S1 to S3 | `big` | `HOLD`, `TR-UNMAPPED` |

### 3.3 Translation and Tier-Check Rules

| # | Condition | Outcome |
|:---|:---|:---|
| 3.3.1 | `company_size` is blank | `HOLD`, `TR-MISSING` |
| 3.3.2 | The lower bound is below 1 | `HOLD`, `TR-UNMAPPED` |
| 3.3.3 | The lower bound and the upper bound fall in the **same** tier, or the upper bound is none | `NumberOfEmployees` is set to the **lower bound** |
| 3.3.4 | The lower bound and the upper bound fall in **different** tiers | `HOLD`, `TR-STRADDLE` |

### 3.4 Standard Band Reference

| Declared Band | `NumberOfEmployees` Stored | Resulting `Account_Size_Tier__c` |
|:---|:---|:---|
| `1-10` | 1 | `T1_MICRO` |
| `11-50` | 11 | `T2_SMB` |
| `51-200` | 51 | `T3_MID_MARKET` |
| `201-500` | 201 | `T4_ENTERPRISE` |
| `501-1000` | 501 | `T4_ENTERPRISE` |
| `1001+` | 1001 | `T4_ENTERPRISE` |
| `~120 employees` | 120 | `T3_MID_MARKET` |
| `just me` | 1 | `T1_MICRO` |
| `1-50` | none | Held, `TR-STRADDLE` |
| `10-50` | none | Held, `TR-STRADDLE` |
| `50-200` | none | Held, `TR-STRADDLE` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **A lower-bound rule alone would silently under-classify.** Storing the lower bound of `1-50` gives `1`, which computes as `T1_MICRO`, even though the company could be a `T2_SMB`. Rule 3.3.4 prevents this by refusing any band that spans two tiers instead of picking a number for it. The cost is that some leads are held for a human decision, which is the correct trade for a field that drives account handling.

> 📌 **[DESIGN ASSUMPTION]**: Using the lower bound for a same-tier band is a convention. A midpoint or upper bound would give the same tier because the band sits inside one tier, so the choice does not change classification. It does change the stored `NumberOfEmployees`, so the convention is fixed here to keep stored values reproducible.

---

## Rule Set 4 — Currency

*Purpose: convert any accepted way of writing a currency to one of the seven tokens, and refuse symbols and words that mean more than one currency.*

### 4.1 Currency Alias Table

| Token (`Billing_Currency_Code__c`) | Accepted Aliases |
|:---|:---|
| `USD` | `USD`, `US Dollar`, `US Dollars`, `United States Dollar`, `US$` |
| `EUR` | `EUR`, `Euro`, `Euros`, `€` |
| `GBP` | `GBP`, `Pound Sterling`, `Pounds Sterling`, `British Pound`, `£` |
| `INR` | `INR`, `Indian Rupee`, `Indian Rupees`, `₹` |
| `AUD` | `AUD`, `Australian Dollar`, `A$`, `AU$` |
| `CAD` | `CAD`, `Canadian Dollar`, `C$`, `CA$` |
| `SGD` | `SGD`, `Singapore Dollar`, `S$`, `SG$` |

### 4.2 Ambiguous Currency Expressions

| Expression | Why It Is Ambiguous | Outcome |
|:---|:---|:---|
| `$` | Used for `USD`, `CAD`, `AUD`, `SGD`, and others | `HOLD`, `TR-AMBIGUOUS` |
| `Dollar`, `Dollars` | Names several currencies | `HOLD`, `TR-AMBIGUOUS` |
| `Rs`, `Rupee`, `Rupees` | Names the currencies of several countries | `HOLD`, `TR-AMBIGUOUS` |
| `Pound`, `Pounds` | Names the currencies of several countries | `HOLD`, `TR-AMBIGUOUS` |

### 4.3 Currency Decision Rules

| # | Condition | Outcome |
|:---|:---|:---|
| 4.3.1 | `currency` is blank | `HOLD`, `TR-MISSING` |
| 4.3.2 | `currency` matches exactly one alias | Resolve to its token |
| 4.3.3 | `currency` is in the ambiguous table | `HOLD`, `TR-AMBIGUOUS` |
| 4.3.4 | `currency` is a valid `ISO 4217` currency that is **not** one of the seven tokens, such as `AED` or `JPY` | `HOLD`, `TR-UNMAPPED` |
| 4.3.5 | `currency` matches nothing else | `HOLD`, `TR-UNMAPPED` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **Currency is never inferred from country.** A `US` lead can be billed in `EUR`, and an `AU` lead can be billed in `USD`. Filling a blank or ambiguous currency from the territory's `Default_Billing_Currency_Code__c` would replace a missing fact with a guess, and it would pass every validation rule while being wrong. The default currency field in `DATA_GLOSSARY.md` is informational and is deliberately not used here.

> 📌 **[GOVERNANCE NOTE]**: A currency outside the seven tokens is not mapped to the nearest token. Supporting `AED` or `JPY` is a vocabulary change, which means a new value in the `Billing_Currency_Tokens` global value set, a new row in the Currency Alias Table, and an updated `DATA_GLOSSARY.md`, made together.

---

## Rule Set 5 — Lead Source, Identity Fields, and Payload ID

### 5.1 Lead Source

| Token | Accepted Aliases |
|:---|:---|
| `Web` | `Web`, `Website`, `Web Form`, `Webform`, `Landing Page`, `Contact Form`, `Signup Form` |

| # | Condition | Outcome |
|:---|:---|:---|
| 5.1.1 | `lead_source` matches an alias | Resolve to `Web` |
| 5.1.2 | `lead_source` is blank | Set to `Web` |
| 5.1.3 | `lead_source` matches nothing else | `HOLD`, `TR-UNMAPPED` |

> 📌 **[DESIGN DECISION]**: Rule 5.1.2 is the **only** default-fill in this entire map. It is permitted because the intake channel in this scenario is the web form by definition, so a blank source is not a missing fact. Every other blank is held.

### 5.2 Identity and Contact Fields

| Payload Key | Landing Field | Length Limit | Blank Allowed | Rule |
|:---|:---|:---|:---|:---|
| `first_name` | `FirstName` | 40 | Yes | Trim, then store. Over the limit: `HOLD`, `TR-OVERLENGTH` |
| `last_name` | `LastName` | 80 | No | Blank: `HOLD`, `TR-MISSING`. Over the limit: `HOLD`, `TR-OVERLENGTH` |
| `email` | `Email` | 80 | Yes | Trim, then store. Over the limit: `HOLD`, `TR-OVERLENGTH` |
| `company_name` | `Company` | 255 | No | Blank: `HOLD`, `TR-MISSING`. Over the limit: `HOLD`, `TR-OVERLENGTH` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **Values are held, never truncated.** Cutting an over-length name to fit a field produces a record that loads cleanly and is permanently wrong. This is the zero-truncation objective from `README.md`, applied to the fields where the platform limits are shortest.

> ⚠️ **[SCOPE GAP]**: Email format is not validated by this map or by any `Validation Rule`. A malformed address passes through. Email validity is outside the 9-rule gate in `DATA_GLOSSARY.md` and is recorded as a known limit below.

### 5.3 Payload ID

| # | Condition | Outcome |
|:---|:---|:---|
| 5.3.1 | `payload_id` is blank | `HOLD`, `TR-MISSING` |
| 5.3.2 | After trimming and uppercasing, the value is exactly `PL-` followed by six digits | Resolve to that value |
| 5.3.3 | The value does not match the format in 5.3.2 | `HOLD`, `TR-UNMAPPED` |
| 5.3.4 | The resolved value appears more than once in the same batch | `HOLD` every later occurrence, `TR-DUPLICATE` |

---

## 🚦 Outcome Codes

| Code | Name | Triggered By | Resolution Owner |
|:---|:---|:---|:---|
| `TR-MISSING` | Missing required value | A blank value where the field is required | Request the value from the source |
| `TR-UNMAPPED` | No accepted translation | A value matching no alias, a currency outside the seven tokens, an out-of-set country, or a malformed ID | Decide whether to extend the vocabulary under governance, or reject |
| `TR-AMBIGUOUS` | More than one valid meaning | A currency expression such as `$` | Request clarification from the source |
| `TR-CONFLICT` | Contradiction between country and region | A region that implies a different territory and is not a known divergence | Confirm which value is wrong |
| `TR-STRADDLE` | Size band spans two tiers | A band whose lower and upper bounds fall in different tiers | Request an exact or narrower size |
| `TR-OVERLENGTH` | Value exceeds the field limit | A name, email, or company longer than the limit | Request a shorter value, never truncate |
| `TR-DUPLICATE` | Repeated payload identity | A `payload_id` that already appeared in the batch | Confirm whether it is a resend or a different record |

| Outcome | Meaning |
|:---|:---|
| `LOAD` | Every step is clear. The record is cleared for entry into the `Salesforce Developer Sandbox`. |
| `HOLD` | At least one step failed. The record is not entered, and its code and raw values are recorded. |

---

## 🧪 Worked Seed Set

Seven fully specified payload records. They are the first seven records of `payloads/web_form_payload_sample.json` and must appear there **exactly as written below**. Held records carry exactly one defect each.

### Raw Payload Values

| `payload_id` | `first_name` | `last_name` | `email` | `company_name` | `country` | `region` | `company_size` | `currency` | `lead_source` |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| `PL-000001` | `Ava` | `Morgan` | `ava.morgan@example.com` | `Northwind Analytics` | `United States` | `North America` | `51-200` | `USD` | `Web` |
| `PL-000002` | `Ben` | `Okafor` | `ben.okafor@example.com` | `Harbour Freight Systems` | `U.K.` | `Europe` | `~120 employees` | `£` | `website` |
| `PL-000003` | `Chloe` | `Brandt` | `chloe.brandt@example.com` | `Desert Bloom Logistics` | `UAE` | `Middle East` | `1001+` | `AED` | `Web` |
| `PL-000004` | `Daniel` | `Reyes` | `daniel.reyes@example.com` | `Lakeshore Robotics` | `United States` | `Europe` | `201-500` | `USD` | `Web form` |
| `PL-000005` | `Emma` | `Tremblay` | `emma.tremblay@example.com` | `Maple Ridge Software` | `CA` | `North America` | `11-50` | `C$` | `Web` |
| `PL-000006` | `Farid` | `Khan` | `farid.khan@example.com` | `Southern Cross Retail` | `Australia` | `Oceania` | `11-50` | `$` | `Web` |
| `PL-000007` | `Grace` | `Iyer` | `grace.iyer@example.com` | `Deccan Cloud Services` | `India` | `Asia` | `1-50` | `INR` | `Web` |

### Translation Outcomes

| `payload_id` | `Country_ISO_Code__c` | Territory From Country | Region Cross-Check | `NumberOfEmployees` | `Account_Size_Tier__c` | `Billing_Currency_Code__c` | Outcome |
|:---|:---|:---|:---|:---|:---|:---|:---|
| `PL-000001` | `US` | `NAM` | Agrees (`NAM`) | 51 | `T3_MID_MARKET` | `USD` | `LOAD` |
| `PL-000002` | `GB` | `EMEA` | Agrees (`EMEA`) | 120 | `T3_MID_MARKET` | `GBP` | `LOAD` |
| `PL-000003` | `AE` | `EMEA` | Agrees (`EMEA`) | 1001 | `T4_ENTERPRISE` | none | `HOLD`, `TR-UNMAPPED` |
| `PL-000004` | `US` | `NAM` | Implies `EMEA`, not a known divergence | 201 | `T4_ENTERPRISE` | `USD` | `HOLD`, `TR-CONFLICT` |
| `PL-000005` | `CA` | `NAM` | Agrees (`NAM`) | 11 | `T2_SMB` | `CAD` | `LOAD` |
| `PL-000006` | `AU` | `APAC` | Agrees (`APAC`) | 11 | `T2_SMB` | none | `HOLD`, `TR-AMBIGUOUS` |
| `PL-000007` | `IN` | `APAC` | Agrees (`APAC`) | none | none | `INR` | `HOLD`, `TR-STRADDLE` |

> 📌 **[READING NOTE]**: The sequence stops at the first hold. For a held record, any value in the table that comes from a step **after** the hold (for example `NumberOfEmployees` on `PL-000004`) is shown only to demonstrate that the rest of the record is clean. It is not produced or stored. A held record has no stored translated values at all.

### Why Each Record Exists

| `payload_id` | Teaches |
|:---|:---|
| `PL-000001` | The clean path. Every value is already close to canonical, so the map changes almost nothing. |
| `PL-000002` | Four translations in one record: `U.K.` to `GB`, `~120 employees` to `120`, `£` to `GBP`, `website` to `Web` |
| `PL-000003` | A valid `ISO 4217` currency that is outside the seven tokens, held under `TR-UNMAPPED` |
| `PL-000004` | A contradiction between a stated country and a stated region, held under `TR-CONFLICT` |
| `PL-000005` | The `CA` collision: read as Canada, with `C$` resolving to `CAD` |
| `PL-000006` | The ambiguous `$`, held under `TR-AMBIGUOUS` rather than guessed from the country |
| `PL-000007` | A size band spanning two tiers, held under `TR-STRADDLE` rather than silently placed in `T1_MICRO` |

### Landed Values for the Three Loaded Records

For each record that loads, the raw fields keep exactly what the form sent.

| `payload_id` | `Country` | `Intake_Country_Raw__c` | `Intake_Region_Raw__c` | `Intake_Company_Size_Raw__c` | `Intake_Currency_Raw__c` | `LeadSource` |
|:---|:---|:---|:---|:---|:---|:---|
| `PL-000001` | `United States` | `United States` | `North America` | `51-200` | `USD` | `Web` |
| `PL-000002` | `United Kingdom` | `U.K.` | `Europe` | `~120 employees` | `£` | `Web` |
| `PL-000005` | `Canada` | `CA` | `North America` | `11-50` | `C$` | `Web` |

> 📌 **[DESIGN OBJECTIVE]**: Held records are never entered into `Salesforce`, so they never need to pass or fail a `Validation Rule`. The gate rules are tested separately in `docs/VALIDATION_TEST_MATRIX.md` by entering deliberately wrong **translated** values directly.

---

## 🛡️ Translation-to-Gate Backstop Matrix

The translation layer holds back what it can detect. The gate catches what slips through, which includes a skipped translation, a hand-keyed record, or a translation done wrongly.

| Defect Class | Translation Control | Gate Backstop | Mechanism |
|:---|:---|:---|:---|
| Country not translated (`United States` typed into the code field) | Rule Set 1 | `VR06_Country_ISO_Format` | `Validation Rule` |
| Country code missing | Rule 1.2.1 | `VR01_Require_Country_ISO` | `Validation Rule` |
| Territory classification missing | Step 4 | `VR04_Require_Territory_Classification` | `Validation Rule` |
| Territory token disagrees with its linked territory | Step 4 | `VR08_Territory_Code_Matches_Parent` | `Validation Rule` |
| Country does not belong to the linked territory | Steps 4 and 5 | `VR09_Country_Belongs_To_Territory` | `Validation Rule` |
| Currency missing | Rule 4.3.1 | `VR03_Require_Billing_Currency` | `Validation Rule` |
| Currency outside the seven tokens | Rules 4.3.4 and 4.3.5 | Restricted picklist on `Billing_Currency_Code__c` | Platform data layer, before any rule runs |
| Territory token outside the four tokens | Step 4 | Restricted picklist on `Geographic_Territory_Code__c` | Platform data layer, before any rule runs |
| Employee count missing | Rule 3.3.1 | `VR02_Require_Employee_Count` | `Validation Rule` |
| Employee count implausible | Rule 3.3.2 | `VR05_Employee_Count_Plausible_Range` | `Validation Rule` |
| Payload ID missing or malformed | Rule Set 5.3 | `VR07_Payload_ID_Format` | `Validation Rule` |
| Payload ID repeated | Rule 5.3.4 | `Unique` attribute on `Intake_Source_Payload_ID__c` | Platform data layer |
| Size tier wrong | None needed | None needed | `Account_Size_Tier__c` is a `Formula (Text)` field and cannot be wrong or edited |
| Over-length name, email, or company | Rule 5.2 | Platform field-length limit | Platform data layer |
| Region contradicts country | Rule 2.3.4 | None | **Not covered by any gate rule** |
| Currency chosen wrongly but validly (`EUR` for a `USD` customer) | None | None | **Not detectable by any rule** |
| Email malformed | None | None | **Not covered by any gate rule** |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The last three rows are the honest limits of this design. A region that contradicts its country is caught only by the translation step, a wrong-but-valid currency can be caught only by the source or a human, and a malformed email passes everything. A reviewer should see these stated, not hidden.

---

## 🚧 Execution Path: This Repository Versus Production

| Dimension | In This Repository | In a Production Deployment |
|:---|:---|:---|
| **Who applies the translation** | A person, working through the ten-step sequence on each synthetic record before entry | The web form and an integration layer |
| **Where the rules live** | In this `Markdown` file | In form field definitions and integration configuration |
| **Best long-term fix** | Not applicable | Replace the free-text `country`, `region`, `company_size`, and `currency` inputs with **controlled dropdowns that emit the canonical tokens**, which removes most of the translation need at the source |
| **What this file becomes** | The evidence of the analyst's reasoning | The requirement specification handed to the form owner and the engineering team |
| **Scale** | The 7-record seed set plus the records added in `payloads/web_form_payload_sample.json` | Every inbound sign-up |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Applying this map by hand is exactly the manual copy-paste effort that the scenario premise in `README.md` describes. That is intentional and must not be hidden. In this repository the map is the **specification** of the logic, and the manual application proves the specification is complete and unambiguous. It does not claim to remove the manual effort. The `To-Be` state in `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` shows where in the process the translation would be automated.

---

## 🔍 Limits and Open Items

| # | Limit | Consequence |
|:--|:---|:---|
| 1 | Alias tables cover 12 countries, 7 currencies, and one lead source value | Any other value is held under `TR-UNMAPPED`. This is deliberate and is not a defect. |
| 2 | No fuzzy matching, so `Untied States` is held, not corrected | Typos are surfaced and never guessed |
| 3 | Non-Latin scripts are not handled | Held under `TR-UNMAPPED` |
| 4 | Only the first hold in the sequence is reported per record | A record with several defects needs several passes |
| 5 | Email format is unvalidated | See the Backstop Matrix |
| 6 | The lower-bound size convention fixes the stored number, not the tier | See the design assumption in Rule Set 3 |
| 7 | Codes `TR-MISSING`, `TR-OVERLENGTH`, and `TR-DUPLICATE` are defined but not exercised by the seven seed records | They are exercised by records added to `payloads/web_form_payload_sample.json` |

---

## 🔁 Hand-Off

| Next File | Dependency on This Map |
|:---|:---|
| `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` | Places this translation layer in the `To-Be` lane and identifies it as the control that replaces manual re-keying |
| `payloads/web_form_payload_sample.json` | Must begin with `PL-000001` to `PL-000007` exactly as written in the Raw Payload Values table, and must add further records that exercise `TR-MISSING`, `TR-OVERLENGTH`, and `TR-DUPLICATE`. Valid records may use only the 12 seed countries. |
| `docs/VALIDATION_TEST_MATRIX.md` | Uses the Backstop Matrix to decide which mechanism each test expects to fire |
