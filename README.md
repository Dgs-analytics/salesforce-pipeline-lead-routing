# 📋 `salesforce-pipeline-lead-routing`

**A zero-script Salesforce RevOps build: a data dictionary, validation rules, territory queues and a native dashboard that turn messy web-form sign-ups into classified, routed Lead records. Synthetic data, free Developer Edition org.**

> 📋 **[EXECUTIVE MEMO]**: *This repository documents a zero-script `Salesforce` build that converts unstructured marketing sign-up payloads into rigid, validated, territory-routed `Lead` records. Every artifact is a schema definition, a validation rule, a process map, or a data dictionary. No backend code, no custom `Apex`, and no integration middleware is used or required. The findings that can be recomputed from the committed data, and the next steps for a business, are in [`docs/FINDINGS_AND_RECOMMENDATIONS.md`](docs/FINDINGS_AND_RECOMMENDATIONS.md).*

---

## 🧭 Start Here

| If you want to | Go to |
|:---|:---|
| See the finished build | [Visual Evidence](#-visual-evidence) |
| Understand the design | [The Operational Problem](#-the-operational-problem-scenario-premise), [System Flow](#-system-flow-vertical-sequence), [Taxonomy Execution Layer](#-taxonomy-execution-layer) |
| See how raw form values become clean tokens | [`docs/SEMANTIC_TRANSLATION_MAP.md`](docs/SEMANTIC_TRANSLATION_MAP.md) |
| See the as-is and to-be process | [`docs/AS_IS_TO_BE_GAP_ANALYSIS.md`](docs/AS_IS_TO_BE_GAP_ANALYSIS.md) |
| Read the test results | [`docs/VALIDATION_TEST_MATRIX.md`](docs/VALIDATION_TEST_MATRIX.md) |
| See how the dashboard was built | [`docs/SALESFORCE_DASHBOARD_VIEW.md`](docs/SALESFORCE_DASHBOARD_VIEW.md) |
| Read the findings and the recommended next steps | [`docs/FINDINGS_AND_RECOMMENDATIONS.md`](docs/FINDINGS_AND_RECOMMENDATIONS.md) |
| Rebuild it in your own org | [`docs/SANDBOX_BUILD_RUNBOOK.md`](docs/SANDBOX_BUILD_RUNBOOK.md) |
| Look up a field or token | [`DATA_GLOSSARY.md`](DATA_GLOSSARY.md) |

**Result at a glance** (from the recorded run in `docs/VALIDATION_TEST_MATRIX.md` and the dashboard in `docs/SALESFORCE_DASHBOARD_VIEW.md`):

| Measure | Value |
|:---|:---|
| Synthetic leads in the final state | 4 |
| Validation rules | 9 (`VR01` to `VR09`) |
| Lead queues | 5 (four regional queues and one `Unrouted` queue) |
| Test cases recorded | 47, all recorded as passed |
| Routing exceptions on the dashboard | 0 of 4 leads |
| Dashboard | 8 chart and table widgets and a footnote, in a `Salesforce` dashboard that exists only inside the org |
| Findings and recommendations | 11 findings and 8 recommendations, each marked computed or proposed, in [`docs/FINDINGS_AND_RECOMMENDATIONS.md`](docs/FINDINGS_AND_RECOMMENDATIONS.md) |

> ⚠️ **[CONSTRUCTED DATA]**: The four leads and the 47 test cases were written to exercise every rule. They are a design check of the build, not findings about a real pipeline.

---

## 📌 Repository Classification

| Attribute | Value |
|:---|:---|
| **Portfolio Label** | `Standard Systems Project: Functional Relational Schema Build` |
| **Operational Domain** | Revenue Operations (RevOps) System Logic |
| **Build Environment** | Free `Salesforce Developer Edition` org, referred to in this repository as the `Salesforce Developer Sandbox` |
| **Data Used** | Synthetic records only. No real prospect, customer, or employer data exists anywhere in this repository. |
| **Coding Constraint** | Zero scripts. Logic is expressed as `Custom Objects`, `Lookup Relationships`, `Validation Rules`, `Lead Assignment Rules`, and `Queues`. |
| **Skills Evidenced** | **Data Semantic & Translation Mapping** (Skill) and **"As-Is" / "To-Be" Gap Analysis** (Skill) |

> ⚠️ **[TERMINOLOGY NOTE]**: In Salesforce's own vocabulary, a formal `Sandbox` is a copy of a paid production org. This repository uses "sandbox" in the practitioner sense of an isolated, disposable build environment. The org that hosts the build is a free `Salesforce Developer Edition` org, and no production org is involved.

---

## 🎯 The Operational Problem (Scenario Premise)

This repository models the following scenario. It is a documented design exercise, not a report on a real employer's results.

A fast-growing B2B SaaS startup is losing deals because raw marketing sign-ups are hitting the `CRM` as unorganized text fields. Incoming records lack region, company size, or currency markers. Sales operations managers spend 10 hours a week manually copy-pasting data across layouts to route leads to the correct regional sales representatives.

| Failure Point | System Cause | Business Consequence |
|:---|:---|:---|
| Region is missing or free-typed | No controlled territory vocabulary at the point of entry | Lead lands with the wrong regional sales representative, or with none |
| Company size is missing or free-typed | No rigid size classification | Enterprise and micro-account leads receive identical handling |
| Currency marker is missing | No required currency field | Downstream pipeline value cannot be compared across regions |
| Fields arrive as unstructured text | No field-level type, length, or domain constraint | Values are truncated, mistyped, or duplicated between platforms |
| Routing is performed by hand | No automated assignment logic | Manual copy-paste effort of 10 hours per week (scenario premise) |

---

## 🛠️ Core Infrastructure Architecture

| Layer | Tool | Role in This Repository | Primary Artifact |
|:---|:---|:---|:---|
| Build Environment | `Salesforce Developer Sandbox` | Hosts the custom schema, validation rules, and assignment logic | `docs/SANDBOX_BUILD_RUNBOOK.md` |
| Process Mapping | `SVG` swimlane drawing | Draws the `As-Is` and `To-Be` process lanes. The specification is written in `Miro` terms so it can be rebuilt in `Miro`. | `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` |
| Intake Format | `JSON` | Represents the raw web-form payload that the system must absorb | `payloads/web_form_payload_sample.json` |
| Reporting Layer | `Salesforce Dashboards` | Displays a pipeline view built from saved `Salesforce Reports` on the `Lead` object | `docs/SALESFORCE_DASHBOARD_VIEW.md` |
| Documentation Layer | `Markdown` | Carries the data dictionary, runbook, and gap analysis | `DATA_GLOSSARY.md` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: The reporting layer is a native `Salesforce` dashboard inside the `Developer Edition` org. It is current as of its last refresh, and only a logged-in user of that org can open it, and only while the org exists. It is not a public link. The screenshots in `assets/` are the permanent record, and the build is documented in `docs/SALESFORCE_DASHBOARD_VIEW.md`.

---

## 🧭 System Flow (Vertical Sequence)

```text
┌──────────────────────────────────────────────────────────────┐
│  STAGE 1 — RAW INTAKE                                        │
│  Unstructured JSON web-form payload                          │
│  Free-typed country, company size, and currency values       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 2 — SEMANTIC TRANSLATION                              │
│  Each payload key is mapped to one typed Lead field          │
│  Documented in docs/SEMANTIC_TRANSLATION_MAP.md              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 3 — VALIDATION GATE                                   │
│  Validation Rules reject incomplete or malformed records     │
│  Documented in docs/VALIDATION_TEST_MATRIX.md                │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 4 — RELATIONAL CLASSIFICATION                         │
│  Account_Size_Tier + Geographic_Territory_Code assigned      │
│  Lead linked to its parent Sales_Territory record            │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 5 — AUTOMATED ROUTING                                 │
│  Lead Assignment Rules place the record in a regional Queue  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  STAGE 6 — PIPELINE REPORTING                                │
│  Salesforce Reports → Salesforce Dashboard view              │
└──────────────────────────────────────────────────────────────┘
```

---

## 🧱 Schema Entity Map

Full field-level specifications (API names, data types, lengths, derivation logic) live in [`DATA_GLOSSARY.md`](DATA_GLOSSARY.md). This table is the executive view only.

| Entity | Type | Relationship | Purpose |
|:---|:---|:---|:---|
| `Lead` | Standard Object | Child of `Sales_Territory__c` through a `Lookup Relationship` | Receives every translated intake record |
| `Sales_Territory__c` | Custom Object | Parent | Controlled master list of territories, one record per `Geographic_Territory_Code` |
| `Territory_Routing_Rule__c` | Custom Object | Child of `Sales_Territory__c` through a `Master-Detail Relationship` | Documents which country resolves to which territory and regional `Queue` |

| Classification Field | API Name | Purpose |
|:---|:---|:---|
| Account Size Tier | `Account_Size_Tier__c` | Rigid company-size classification that replaces free-typed size text |
| Geographic Territory Code | `Geographic_Territory_Code__c` | Rigid region classification that replaces free-typed region text |
| Billing Currency Code | `Billing_Currency_Code__c` | Mandatory currency marker for cross-region pipeline comparison |

> 📌 **[DESIGN OBJECTIVE]**: Field lengths in `DATA_GLOSSARY.md` are sized to the longest value in `payloads/web_form_payload_sample.json`, so that no payload value is truncated on write. This objective is tested in `docs/VALIDATION_TEST_MATRIX.md`.

---

## 🧠 Taxonomy Execution Layer

### Skill 1 — Data Semantic & Translation Mapping

| Dimension | Detail |
|:---|:---|
| **What it proves** | Messy external web-form language can be translated into rigid internal object logic without data loss |
| **Input** | `JSON` keys and free-text values from the intake payload |
| **Output** | A one-to-one mapping from every payload key to a typed `Lead` field, with a documented rule for every value that does not fit cleanly |
| **Evidence file** | [`docs/SEMANTIC_TRANSLATION_MAP.md`](docs/SEMANTIC_TRANSLATION_MAP.md) |
| **Companion file** | [`DATA_GLOSSARY.md`](DATA_GLOSSARY.md) |

### Skill 2 — "As-Is" / "To-Be" Gap Analysis

| Dimension | Detail |
|:---|:---|
| **What it proves** | A broken manual process can be mapped, redesigned, and costed in the gap between current and target state |
| **Input** | The manual copy-paste routing workflow described in the scenario premise |
| **Output** | A multi-lane swimlane canvas showing the `As-Is` flow beside the `To-Be` validation and routing sequence, plus a written gap table. The canvas is a vector drawing, made to a specification written so it can be rebuilt in `Miro`. |
| **Evidence file** | [`docs/AS_IS_TO_BE_GAP_ANALYSIS.md`](docs/AS_IS_TO_BE_GAP_ANALYSIS.md) |
| **Visual artifact** | `assets/as_is_canvas.png` and `assets/to_be_canvas.png` |

---

## 🛡️ Validation Rule Families

Exact rule names, logic, and error messages are specified in [`docs/SANDBOX_BUILD_RUNBOOK.md`](docs/SANDBOX_BUILD_RUNBOOK.md). Test cases that prove each rule fires correctly are in [`docs/VALIDATION_TEST_MATRIX.md`](docs/VALIDATION_TEST_MATRIX.md).

| Rule Family | Intent |
|:---|:---|
| Completeness | Block any `Lead` that lacks a country, a company-size signal, or a `Billing_Currency_Code__c` |
| Domain Integrity | Block values that fall outside the controlled vocabulary for tier, territory, or currency |
| Format Integrity | Block malformed codes and values that would corrupt a downstream platform |
| Cross-Field Consistency | Block combinations that contradict each other, such as a country that does not belong to the selected territory |

---

## ✅ Validation Outcome

| Item | Result |
|:---|:---|
| Test cases defined | 47, in `docs/VALIDATION_TEST_MATRIX.md` |
| Passed in the recorded run | 47 of 47, run between 29 Nov 2026 and 9 Dec 2026 |
| Evidence | The Execution Log and the Wizard and Platform Observations table in the same file |
| Routing | All four regional queues receive leads when the assignment rule is chosen on a file load |

Findings that changed the design of the test or the documentation:

| Finding | Effect |
|:---|:---|
| With State and Country/Territory Picklists on, `Country` accepts only standard full names | The raw alias is kept in `Intake_Country_Raw__c` and the clean value goes in `Country` |
| The standard lead duplicate rule fires before the `Unique` payload ID check | The duplicate-ID test uses a file with new names and emails and reused payload IDs |
| The `Country ISO Code` form box allows 2 characters, while the server limit is a separate check | The length test is run through a file load |
| The standard `New` form does not run the assignment rule unless its checkbox is ticked | Routing is documented as opt-in on manual entry |

---

## 📊 Visual Evidence

| Asset | File | Source Platform |
|:---|:---|:---|
| `As-Is` process canvas | `assets/as_is_canvas.png` | Vector drawing (`SVG` rendered to `PNG`) |
| `To-Be` process canvas | `assets/to_be_canvas.png` | Vector drawing (`SVG` rendered to `PNG`) |
| Object relationship diagram | `assets/schema_builder_relationships.png` | `Schema Builder` in the `Salesforce Developer Sandbox` |
| Pipeline dashboard, header and four charts | `assets/salesforce_pipeline_dashboard_overview.png` | Native `Salesforce` dashboard in the `Salesforce Developer Sandbox` |
| Pipeline dashboard, full | `assets/salesforce_pipeline_dashboard.png` | Native `Salesforce` dashboard in the `Salesforce Developer Sandbox` |

![As-Is process canvas](assets/as_is_canvas.png)

![To-Be process canvas](assets/to_be_canvas.png)

![Object relationship diagram](assets/schema_builder_relationships.png)

[![Pipeline dashboard: header and four charts](assets/salesforce_pipeline_dashboard_overview.png)](assets/salesforce_pipeline_dashboard.png)

*Native `Salesforce` dashboard built on synthetic data, 4 records. Click the image for the full dashboard, including the routing check, the zero-exceptions tile and both raw-to-translated audit tables. The dashboard exists only inside the org, so these images are its permanent record.*

---

## 🗂️ Repository Directory Map

```text
salesforce-pipeline-lead-routing/
│
├── README.md                              ← Executive summary (this file)
├── LICENSE                                ← MIT licence
├── DATA_GLOSSARY.md                       ← Field-level data dictionary
│
├── docs/
│   ├── SEMANTIC_TRANSLATION_MAP.md        ← Skill 1 evidence
│   ├── AS_IS_TO_BE_GAP_ANALYSIS.md        ← Skill 2 evidence
│   ├── SANDBOX_BUILD_RUNBOOK.md           ← Exact build steps in the Developer Edition org
│   ├── VALIDATION_TEST_MATRIX.md          ← Rule-by-rule test cases
│   ├── SALESFORCE_DASHBOARD_VIEW.md       ← Reporting layer specification and build record
│   ├── FINDINGS_AND_RECOMMENDATIONS.md    ← Computed findings, next steps and a cost frame
│   └── LOCAL_ASSEMBLY_GUIDE.md            ← Local folder, Git, and publication procedure
│
├── payloads/
│   ├── web_form_payload_sample.json       ← Synthetic raw intake data and expected outcomes
│   └── lead_import_batch_01.csv           ← Translated records ready for the Data Import Wizard
│
└── assets/
    ├── as_is_canvas.png
    ├── to_be_canvas.png
    ├── schema_builder_relationships.png
    ├── salesforce_pipeline_dashboard_overview.png
    └── salesforce_pipeline_dashboard.png
```

---

## 🚧 Scope Boundaries

| This Repository Does | This Repository Does Not |
|:---|:---|
| Define the schema, validation, and routing logic declaratively | Contain `Apex`, `Python`, or any executable script |
| Use synthetic data to prove each rule | Use or store real prospect or customer data |
| Document a repeatable build in a free `Salesforce Developer Edition` org | Claim a live production deployment |
| Present a pipeline view as a native `Salesforce` dashboard on synthetic data | Claim that the dashboard can be opened from a public link, or that it reads a real pipeline |
| State the 10-hour weekly manual effort as a scenario premise | Claim a measured time saving from a real employer |
| Separate computed findings from proposals in [`docs/FINDINGS_AND_RECOMMENDATIONS.md`](docs/FINDINGS_AND_RECOMMENDATIONS.md) | Quote a hold rate from the 15-record batch. Its 11 holds (73.3%) reflect how the batch was written, and the hold rate on real sign-ups is the number that decides whether the design saves time |

> ⚠️ **[ENVIRONMENT RISK]**: Free `Salesforce Developer Edition` orgs can be terminated by Salesforce after a period of inactivity. The screenshots in `assets/` and the specifications in this repository are the durable record of the build. Capture them while the org is active.

---

## 🔁 Reproducing the Build

1. Create a free `Salesforce Developer Edition` org.
2. Follow [`docs/SANDBOX_BUILD_RUNBOOK.md`](docs/SANDBOX_BUILD_RUNBOOK.md) to create the objects, fields, relationships, and rules.
3. Load the synthetic records described in [`docs/VALIDATION_TEST_MATRIX.md`](docs/VALIDATION_TEST_MATRIX.md) and confirm that each rule behaves as specified.
4. Build the saved reports and the dashboard as specified in [`docs/SALESFORCE_DASHBOARD_VIEW.md`](docs/SALESFORCE_DASHBOARD_VIEW.md). The dashboard exists only inside the org, so `assets/salesforce_pipeline_dashboard.png` and `assets/salesforce_pipeline_dashboard_overview.png` are its durable record.
