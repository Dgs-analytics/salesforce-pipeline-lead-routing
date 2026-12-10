# 📋 `AS_IS_TO_BE_GAP_ANALYSIS.md`

**Skill evidence file: "As-Is" / "To-Be" Gap Analysis.** This document maps the manual lead-routing process as it is modelled in the scenario (`As-Is`), designs the target process that this repository specifies (`To-Be`), and itemizes the technical, process, resource, and time gaps between them. It also contains the complete specification, written in `Miro` terms, for the multi-lane canvas that visualizes both states.

> 📋 **[EXECUTIVE MEMO]**: *The `As-Is` state in this document is a modelled process built from the scenario premise in `README.md`. It is not an observed workflow, and no figure in this file is a measurement from a real employer. Quantities are arithmetic on the stated premise, with every assumption exposed.*

---

## 📌 Document Control

| Attribute | Value |
|:---|:---|
| **Skill Demonstrated** | **"As-Is" / "To-Be" Gap Analysis** (Skill) |
| **Analysis Classification** | Prescriptive |
| **Tools Used** | `Markdown` for the written analysis, and a vector drawing (`SVG` rendered to `PNG`) for the swimlane canvas. The canvas specification is written in `Miro` terms so it can be rebuilt in `Miro`. |
| **Process Under Analysis** | Inbound web-form sign-up to regional ownership of the lead |
| **Process Start** | A prospect submits the web form |
| **Process End** | A regional sales representative owns a classified lead |
| **Out of Scope** | Sales follow-up, conversion, forecasting, and anything after the lead is owned |
| **Authoritative Field Names** | `DATA_GLOSSARY.md` |
| **Companion Files** | `docs/SEMANTIC_TRANSLATION_MAP.md`, `docs/SANDBOX_BUILD_RUNBOOK.md`, `docs/VALIDATION_TEST_MATRIX.md`, `docs/SALESFORCE_DASHBOARD_VIEW.md` |
| **Canvas Output** | `assets/as_is_canvas.png` and `assets/to_be_canvas.png` |

---

## 🧠 Skill Layer Statement

| Dimension | Detail |
|:---|:---|
| **What the skill does** | Reviews an inefficient, messy process (`As-Is`), designs an optimized future-state workflow (`To-Be`), and calculates the technical, resource, and time gaps required to move between them |
| **Problem in this repository** | Lead classification and routing depend on a person reading unstructured text and re-keying it into a layout for each regional representative |
| **What this file proves** | The analyst can decompose a process step by step, name each defect, design a target state that removes the cause of each defect, and be honest about what the target state still leaves undone |
| **What a reviewer can verify** | Every `As-Is` step maps to a `To-Be` step or an explicit elimination, every defect maps to a gap, and every gap maps to a file in this repository or is declared out of scope |

---

## 🎯 Scenario Baseline

The baseline is the scenario premise from `README.md`. It is restated here so this file stands on its own.

> 📌 **[SCENARIO PREMISE]**: A fast-growing B2B SaaS startup is losing deals because raw marketing sign-ups are hitting the `CRM` as unorganized text fields. Incoming records lack region, company size, or currency markers. Sales operations managers spend 10 hours a week manually copy-pasting data across layouts to route leads to the correct regional sales representatives.

| Baseline Item | Value | Source Status |
|:---|:---|:---|
| Manual effort | 10 hours per week | Scenario premise, not measured |
| Weekly lead volume | Unknown | **Not stated in the premise**. Handled with a sensitivity table below. |
| Handling time per lead | Unknown | **Not stated in the premise**. Handled with a sensitivity table below. |
| Hold or exception rate | Unknown | **Not stated in the premise**. Handled with a sensitivity table below. |
| Mis-routing rate | Unknown | Not modelled, because no figure exists to support one |

### Actors and Systems

| Actor or System | Role in the Process |
|:---|:---|
| Prospect | Submits the web form |
| Web Form | Marketing-owned intake surface that sends the `JSON` payload |
| `Salesforce Developer Sandbox` | Holds the `Lead` records, validation, classification, and routing |
| Sales Operations Manager | Currently performs the manual classification and routing |
| Regional Sales Representative | Receives and works the routed lead |
| Translation Layer | Applies the sequence in `docs/SEMANTIC_TRANSLATION_MAP.md`. Exists only in the `To-Be` state. |

---

## 🔴 `As-Is` Process (Vertical Sequence)

```text
┌──────────────────────────────────────────────────────────────┐
│  A1 — PROSPECT SUBMITS WEB FORM                              │
│  Lane: Prospect / Web Form                                   │
│  Free-typed country, region, company size, currency          │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A2 — PAYLOAD LANDS IN THE CRM AS UNORGANIZED TEXT           │
│  Lane: Salesforce                                            │
│  No controlled region, size, or currency values              │
│  DEFECTS: D1, D2                                             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A3 — SALES OPERATIONS MANAGER OPENS THE NEW-LEAD LIST       │
│  Lane: Sales Operations Manager                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A4 — [MANUAL] READ EACH LEAD, INFER REGION                  │
│  Lane: Sales Operations Manager                              │
│  DEFECTS: D1, D2                                             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A5 — [MANUAL] INFER COMPANY SIZE AND CURRENCY               │
│  Lane: Sales Operations Manager                              │
│  DEFECTS: D1, D2                                             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A6 — [MANUAL] COPY-PASTE INTO REGIONAL LAYOUT               │
│  Lane: Sales Operations Manager                              │
│  DEFECTS: D3, D5                                             │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A7 — [MANUAL] CHOOSE REPRESENTATIVE AND NOTIFY              │
│  Lane: Sales Operations Manager                              │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A8 — [MANUAL] REPRESENTATIVE RE-CHECKS THE DATA             │
│  Lane: Regional Sales Representative                         │
│  DEFECT: D4                                                  │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  A9 — DECISION: IS THE REGION CORRECT?                       │
│  Lane: Regional Sales Representative                         │
│  DEFECT: D6                                                  │
│                                                              │
│  YES → E1 (lead is worked)                                   │
│  NO  → return to A6 (bounce and re-route)                    │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  E1 — LEAD IS WORKED                                         │
└──────────────────────────────────────────────────────────────┘
```

### `As-Is` Defect Register

| ID | Defect | Root Cause | Consequence | Steps Affected |
|:---|:---|:---|:---|:---|
| `D1` | Inconsistent vocabulary | Region, size, and currency are free text with no controlled values at the point of entry | The same fact is written many ways and cannot be filtered or grouped | `A2`, `A4`, `A5` |
| `D2` | Missing classification data | No field requires region, size, or currency before a record is saved | A lead can exist with no basis for routing | `A2`, `A4`, `A5` |
| `D3` | Transcription error | Values are copied by hand between layouts | Each copy is a chance for a wrong or dropped value | `A6` |
| `D4` | Duplicate effort | The same lead is interpreted by Sales Operations, then re-checked by the representative | Effort is spent twice on one record | `A8` |
| `D5` | No audit trail | The pasted, interpreted value replaces the original text | It is impossible to see what the form actually sent | `A6` |
| `D6` | Routing bounce and latency | Errors surface only after a representative receives the lead | A mis-routed lead loops back and waits | `A9` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Defects `D1` and `D2` are **upstream causes**, and `D3` to `D6` are **downstream symptoms**. A solution that speeds up the copy-paste step would reduce the effort of `D3` while leaving `D1` and `D2` intact. The `To-Be` design therefore attacks the causes first and treats the symptoms as consequences.

---

## 🟢 `To-Be` Process (Vertical Sequence)

```text
┌──────────────────────────────────────────────────────────────┐
│  T1 — PROSPECT SUBMITS WEB FORM                              │
│  Lane: Prospect / Web Form                                   │
│  Target state: controlled inputs that emit canonical tokens  │
│  In this repository: the same free-text payload as As-Is     │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  T2 — [AUTO] APPLY THE TRANSLATION SEQUENCE                  │
│  Lane: Translation Layer                                     │
│  Ten steps in docs/SEMANTIC_TRANSLATION_MAP.md               │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  T2D — DECISION: HOLD?                                       │
│  Lane: Translation Layer                                     │
│                                                              │
│  YES (a TR- code was raised) → T3                            │
│  NO  (cleared to load)       → T4                            │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  T3 — [CONTROL] EXCEPTION REVIEW                             │
│  Lane: Sales Operations Manager                              │
│  Resolve by TR- code, then resubmit to T2                    │
│  Also receives gate failures from T5                         │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  T4 — [AUTO] LOAD THE LEAD                                   │
│  Lane: Salesforce                                            │
│  Raw fields: Intake_Country_Raw__c, Intake_Region_Raw__c,    │
│    Intake_Company_Size_Raw__c, Intake_Currency_Raw__c        │
│  Translated: Country, Country_ISO_Code__c, NumberOfEmployees,│
│    Billing_Currency_Code__c, Geographic_Territory_Code__c,   │
│    Sales_Territory__c                                        │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  T5 — DECISION: VR01 TO VR09 PASS?                           │
│  Lane: Salesforce                                            │
│                                                              │
│  NO  (a Validation Rule fired) → T3                          │
│  YES                           → T6                          │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  T6 — [AUTO] CLASSIFY                                        │
│  Lane: Salesforce                                            │
│  Formula computes Account_Size_Tier__c                       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  T7 — [AUTO] ROUTE                                           │
│  Lane: Salesforce                                            │
│  Lead Assignment Rules place the lead in a regional Queue,   │
│  for example Lead_Queue_NAM                                  │
└──────────────────────────────────────────────────────────────┘
                     │                        │
                     ▼                        ▼
┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│  T8 — REPRESENTATIVE CLAIMS     │  │  T9 — [AUTO] PIPELINE VIEW      │
│  Lane: Regional Sales Rep       │  │  Lane: Sales Operations Manager │
│  Lead arrives classified        │  │  Salesforce Reports →           │
│  No data re-check               │  │  Salesforce dashboard           │
└─────────────────────────────────┘  └─────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────────┐
│  E2 — LEAD IS WORKED                                         │
└──────────────────────────────────────────────────────────────┘
```

---

## 🔁 Step-by-Step Transformation

| `As-Is` Step | `To-Be` Step | Change Type | What Changed |
|:---|:---|:---|:---|
| `A1` Prospect submits form | `T1` Prospect submits form | Retained | The step is unchanged in this repository. The production fix at the source is `GT-07`. |
| `A2` Payload lands as unorganized text | `T4` Load the lead | Replaced | Unstructured values are replaced by raw fields plus separate translated fields, and the original text is preserved |
| `A3` Open the new-lead list | None | Eliminated | Nobody scans a list, because routing no longer depends on a person noticing the lead |
| `A4` Infer region | `T2` Translation sequence | Automated | Inference is replaced by a derivation rule: territory comes from country, and region is a cross-check only |
| `A5` Infer size and currency | `T2` Translation sequence | Automated | Inference is replaced by Rule Sets 3 and 4, with ambiguous or out-of-vocabulary values held |
| `A6` Copy-paste into a layout | `T4` and `T5` | Eliminated | The record is loaded once, and the gate rejects any malformed value before it is stored |
| `A7` Choose representative and notify | `T7` Route | Automated | Selection is replaced by `Lead Assignment Rules` and regional `Queues` |
| `A8` Representative re-checks data | `T8` Representative claims | Reduced | The lead arrives classified and validated, so the re-check is not needed |
| `A9` Region correct? Bounce if not | `T3` and `T5` | Redirected | Errors are caught **before** routing and sent to exception review, not after a representative receives the lead |
| None | `T3` Exception review | New control | A human decision point is introduced for what the rules cannot resolve |
| None | `T9` Pipeline view | New control | The state of the pipeline becomes visible |

### Defect-to-Cause-Removal Map

| Defect | `To-Be` Mechanism That Removes the Cause | Residual Risk |
|:---|:---|:---|
| `D1` Inconsistent vocabulary | Controlled tokens in `Billing_Currency_Code__c`, `Geographic_Territory_Code__c`, and `Account_Size_Tier__c`, with the alias tables in `docs/SEMANTIC_TRANSLATION_MAP.md` | Free text at the source remains until `GT-07` is closed |
| `D2` Missing classification data | `VR01`, `VR02`, `VR03`, and `VR04` block any save that lacks country, employees, currency, or territory | None for loaded records. Held records wait in exception review. |
| `D3` Transcription error | Single load, no re-keying | Errors can still occur in the translation step if the alias tables are wrong |
| `D4` Duplicate effort | Classification and validation happen once, before the representative sees the lead | Exception review is a new, smaller form of human effort |
| `D5` No audit trail | Separate `Raw-Preserved` fields keep what the form sent | None |
| `D6` Routing bounce and latency | The gate and exception review sit upstream of routing | A wrong-but-valid currency or a wrong-but-valid territory mapping is not detectable by any rule (see the Backstop Matrix in `docs/SEMANTIC_TRANSLATION_MAP.md`) |

---

## 🧱 Gap Analysis

### Effort Sizing Key

Effort is expressed as relative size, not hours, because no team, volume, or tooling data exists to support hour estimates.

| Size | Definition |
|:---|:---|
| `S` | A single configuration task of up to half a working day |
| `M` | A multi-part task of half a day to two working days |
| `L` | A task of two to five working days, or one that depends on another team |
| `XL` | A task that needs a project of its own and is outside this repository |

### Technical Gaps

| ID | Gap | `As-Is` State | `To-Be` State | Closing Artifact | Status in This Repository | Size |
|:---|:---|:---|:---|:---|:---|:---|
| `GT-01` | Controlled vocabulary | Free text for territory and currency | `Restricted Picklist` fields and the `Billing_Currency_Tokens` global value set | `docs/SANDBOX_BUILD_RUNBOOK.md`, Phases 1 and 4 | Built and verified. Out-of-vocabulary values were rejected on load (`TS-10a`, `TS-10b`). | `S` |
| `GT-02` | Raw and translated separation | One field holds whatever was typed | Raw fields and translated fields exist side by side | `DATA_GLOSSARY.md`, Groups B and C | Built and verified. Raw and translated values were stored side by side with no truncation (`TS-15`). | `M` |
| `GT-03` | Validation gate | No rule blocks a bad record | Nine rules, `VR01` to `VR09` | `docs/SANDBOX_BUILD_RUNBOOK.md`, Phase 7 | Built and verified. All nine rules were seen to fire (`TS-01` to `TS-09`). | `M` |
| `GT-04` | Relational territory model | No territory structure | `Sales_Territory__c`, `Territory_Routing_Rule__c`, and the `Lead` lookup | `DATA_GLOSSARY.md`, Entities 1 to 3 | Built and verified. The `Required` lookup filter was enforced on the form and on a file load (`TS-12`), and the `Unique` payload ID in `TS-11`. | `M` |
| `GT-05` | Automated routing | A person chooses the representative | `Lead Assignment Rules` into five `Queues` | `docs/SANDBOX_BUILD_RUNBOOK.md`, Phases 5 and 8 | Built and verified. Leads routed to all four regional queues when the rule was chosen in the `Data Import Wizard` (`TS-14`, branch A), and on the `New` form when `Assign using active assignment rule` was ticked. **Routing is opt-in on manual entry**: with the box unticked the lead stays with its creator (see Platform Assumption 5 in the runbook). | `M` |
| `GT-06` | Size classification | A person guesses company size | `Account_Size_Tier__c` computed by formula | `docs/SANDBOX_BUILD_RUNBOOK.md`, section 4.3 | Built and verified. Every tier boundary passed (`TS-13`). | `S` |
| `GT-07` | Translation at the source | Free-text inputs on the form | Controlled inputs that emit canonical tokens | None. **Not in this repository.** | Out of scope. Requires the form owner. | `L` |
| `GT-08` | Automated load path | Manual entry | An integration delivers translated payloads to `Salesforce` | None. **Not in this repository.** | Out of scope. Requires engineering. | `XL` |
| `GT-09` | Exception tooling | Not applicable | A queue or object that records held items with their `TR-` code | None. The hold register is a document concept only. | Out of scope. Building it would need `Flow` or custom code, which breaks the zero-script boundary. | `L` |
| `GT-10` | Pipeline visibility | Not available | Native `Salesforce` dashboard built from saved reports | `docs/SALESFORCE_DASHBOARD_VIEW.md` | Specified and built in `docs/SALESFORCE_DASHBOARD_VIEW.md`. The dashboard exists only inside the org. | `M` |
| `GT-11` | Email validation | Not available | A rule that checks email format | None | **Not closed.** No rule covers it. | `S` |
| `GT-12` | Vocabulary governance | No owner or process | A named owner and a change procedure for alias tables and vocabularies | `docs/SEMANTIC_TRANSLATION_MAP.md`, Governance Note | Described. No owner is assigned. | `S` |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: Three gaps, `GT-07`, `GT-08`, and `GT-09`, are the ones that would remove the **manual** effort from the process. All three are outside this repository. The zero-script repository closes the gaps that make the process **correct and traceable**. It does not close the gaps that make it **hands-free**, and this document does not claim otherwise.

### Process Gaps

| ID | Gap | Detail |
|:---|:---|:---|
| `GP-01` | Exception handling procedure | The `To-Be` state introduces a human decision point at `T3`. Nothing yet defines who owns it, how quickly it is cleared, or how a resolved record is resubmitted. |
| `GP-02` | Source-to-system ownership | The form belongs to Marketing and the routing logic belongs to Sales Operations. A change to either side's vocabulary breaks the other unless a shared owner exists. |
| `GP-03` | Representative adoption | Representatives must work from `Queues` instead of receiving a notification. This is a behaviour change, and it is not addressed by configuration. |

### Resource Gaps

| ID | Role | Responsibility in the `To-Be` State | Gap | Size |
|:---|:---|:---|:---|:---|
| `GR-01` | Revenue Operations analyst | Owns the glossary, the alias tables, and vocabulary changes | No owner is assigned in the scenario | `S` |
| `GR-02` | Sales Operations Manager | Owns exception review at `T3` | Role changes from routing every lead to reviewing only the exceptions | `M` |
| `GR-03` | Marketing or web form owner | Changes the form so inputs emit canonical tokens (`GT-07`) | Cross-department dependency, with no agreed priority | `L` |
| `GR-04` | Engineering or integration developer | Builds the automated load path (`GT-08`) | Outside the zero-script boundary | `XL` |
| `GR-05` | `Salesforce` administrator | Maintains `Queues` membership and the assignment rule | Not stated in the scenario | `S` |
| `GR-06` | Regional sales representatives | Work from regional `Queues` | Adoption (`GP-03`) | `S` |

### Time Gaps and Transition Waves

Durations are **not estimated**, because no volume, team size, or calendar data exists. Waves are ordered by dependency.

| Wave | Content | Depends On | Size | Exit Criterion |
|:---|:---|:---|:---|:---|
| `W0` | Agree the vocabulary and tier boundaries | None | `S` | `DATA_GLOSSARY.md` is signed off |
| `W1` | Build the schema, tokens, and validation gate | `W0` | `M` | Runbook Phases 1 to 7 complete and the nine rules active |
| `W2` | Build routing and verify the whole chain | `W1` | `M` | Runbook Phases 8 and 9 complete and every test in `docs/VALIDATION_TEST_MATRIX.md` run |
| `W3` | Add the reporting view | `W2` | `M` | `docs/SALESFORCE_DASHBOARD_VIEW.md` followed and the pipeline view captured |
| `W4` | Controlled inputs at the source (`GT-07`), automated load (`GT-08`), exception tooling (`GT-09`) | `W0` only | `XL` | Not defined in this repository |

> 📌 **[CRITICAL PATH]**: `W0` → `W1` → `W2` → `W3`. `W4` depends only on `W0` and could run in parallel, but it requires other teams and is not planned here.

---

## 📐 Effort Model (Premise Arithmetic)

This model converts the single scenario figure, 10 hours of manual effort per week, into relationships. It does **not** predict a result. Every input beyond the 10 hours is an assumption exposed in a table.

### Model Definitions

| Quantity | Definition |
|:---|:---|
| `As-Is` minutes per lead | Minutes a Sales Operations Manager spends on one lead today |
| Weekly volume | `As-Is` weekly minutes (10 hours × 60 = 600) divided by `As-Is` minutes per lead |
| Hold rate | The share of weekly leads that the `To-Be` translation layer holds for exception review |
| Review minutes per hold | Minutes of human effort to resolve one held lead |
| `To-Be` weekly hours | Weekly volume × hold rate × review minutes ÷ 60 |
| Break-even hold rate | The hold rate at which `To-Be` hours equal `As-Is` hours, which simplifies to `As-Is` minutes per lead ÷ review minutes per hold |

### Implied Weekly Volume From the 10-Hour Premise

| Assumed `As-Is` Minutes per Lead | Implied Weekly Volume |
|:---|:---|
| 3 | 200 |
| 5 | 120 |
| 6 | 100 |
| 10 | 60 |

### `To-Be` Weekly Hours at 10 Review Minutes per Hold

Cells show hours per week of residual human effort. The `As-Is` figure to compare against is 10.

| Hold Rate | Volume 200 | Volume 120 | Volume 100 | Volume 60 |
|:---|:---|:---|:---|:---|
| 5% | 1.67 | 1.00 | 0.83 | 0.50 |
| 10% | 3.33 | 2.00 | 1.67 | 1.00 |
| 20% | 6.67 | 4.00 | 3.33 | 2.00 |
| 40% | 13.33 | 8.00 | 6.67 | 4.00 |

### Break-Even Hold Rate at 10 Review Minutes per Hold

| Assumed `As-Is` Minutes per Lead | Break-Even Hold Rate |
|:---|:---|
| 3 | 30% |
| 5 | 50% |
| 6 | 60% |
| 10 | 100% |

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **The `To-Be` state is not automatically better.** If the hold rate is high enough, exception review costs more than the manual process it replaced. For a lead that takes 3 minutes to route by hand, a 40% hold rate at 10 review minutes per hold gives 13.33 hours per week against 10 today. The design pays off only if the translation rules are good enough, or the source inputs are controlled enough, to keep the hold rate low. This is why `GT-07` matters more than any gap that the repository itself closes.

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: **The seed set cannot be used to estimate the hold rate.** In `docs/SEMANTIC_TRANSLATION_MAP.md`, 4 of 7 seed records are held. Those records were **constructed** to demonstrate each hold code. They are not a sample of real traffic, and quoting 57% as a hold rate would be wrong.

### What the Model Omits

| Omission | Effect |
|:---|:---|
| One-time build effort | Not included in `To-Be` weekly hours |
| Ongoing maintenance of alias tables and queues | Not included |
| Representative re-check time and mis-routing rework in the `As-Is` state | Not included in the 10-hour premise, so the model understates the `As-Is` cost |
| Residual undetected errors, such as a wrong-but-valid currency | Not modelled, because no rule detects them |

---

## 🎨 Canvas Specification (Written in `Miro` Terms)

*Purpose: a complete specification, so the canvas can be drawn without design decisions. It is written in `Miro` terms (boards, frames, sticky notes) so that it can be rebuilt in `Miro`. The delivered canvas, `assets/as_is_canvas.png` (Frame 1) and `assets/to_be_canvas.png` (Frame 2), was not built in `Miro`. It is a vector drawing (`SVG` rendered to `PNG`) that follows this specification's structure, labels, colours, and tags, and it is embedded in `README.md`. Where a pixel value below differs from the drawing, for example the size of a node or a sticky note, the drawing is what was delivered. In the delivered images, the Frame 3 legend and note are repeated beneath each frame so that each image stands alone.*

> ⚠️ **[OPERATIONAL SYSTEM TRAP]**: This specification has not been executed in `Miro`, and the limits of the free `Miro` plan, such as the number of editable boards, were not verified. Anyone rebuilding the canvas in `Miro` should check the plan's board limit first and build everything on **one** board.

### 1. Board and Frame Structure

| Item | Specification |
|:---|:---|
| **Board Title** | `salesforce-pipeline-lead-routing: As-Is and To-Be` |
| **Frame 1 Title** | `AS-IS: Manual Lead Routing` |
| **Frame 2 Title** | `TO-BE: Validated, Classified, Routed` |
| **Frame 3 Title** | `LEGEND AND GAP KEY` |
| **Frame Order** | Frame 1 on top, Frame 2 directly below it, Frame 3 directly below Frame 2 |
| **Gap Between Frames** | 200 pixels |
| **Data on the Board** | Synthetic or generic labels only. No real prospect data. |

### 2. Grid

| Item | Specification |
|:---|:---|
| **Lane Label Column Width** | 200 pixels |
| **Column Width** | 260 pixels |
| **Columns** | `C1` to `C10` for Frame 1, and `C1` to `C9` for Frame 2, running left to right after the lane label column |
| **Lane Height** | 220 pixels |
| **Lanes in Frame 1** | 4 |
| **Lanes in Frame 2** | 5 |
| **Standard Node Size** | 200 wide by 90 tall |
| **Decision Node Size** | 200 wide by 120 tall |
| **Lane Fill** | Alternate `#F5F5F5` and `#FFFFFF` |
| **Lane Label Font Size** | 24 |

### 3. Frame 1 Lanes (Top to Bottom)

| Lane Order | Lane Label |
|:---|:---|
| 1 | `Prospect / Web Form` |
| 2 | `Salesforce Developer Sandbox` |
| 3 | `Sales Operations Manager` |
| 4 | `Regional Sales Representative` |

### 4. Frame 1 Nodes

| Node ID | Lane | Column | Shape | Fill | Border | Exact Label Text |
|:---|:---|:---|:---|:---|:---|:---|
| `A1` | Lane 1 | `C1` | Start or end (rounded rectangle) | `#EEEEEE` | `#616161` | `A1: Prospect submits web form` |
| `A2` | Lane 2 | `C2` | Rectangle | `#FDECEA` | `#C0392B` | `A2: Payload lands as unorganized text` |
| `A3` | Lane 3 | `C3` | Rectangle | `#FDECEA` | `#C0392B` | `A3: Open new-lead list` |
| `A4` | Lane 3 | `C4` | Rectangle | `#FDECEA` | `#C0392B` | `A4: [MANUAL] Read lead, infer region` |
| `A5` | Lane 3 | `C5` | Rectangle | `#FDECEA` | `#C0392B` | `A5: [MANUAL] Infer size and currency` |
| `A6` | Lane 3 | `C6` | Rectangle | `#FDECEA` | `#C0392B` | `A6: [MANUAL] Copy-paste into regional layout` |
| `A7` | Lane 3 | `C7` | Rectangle | `#FDECEA` | `#C0392B` | `A7: [MANUAL] Choose rep and notify` |
| `A8` | Lane 4 | `C8` | Rectangle | `#FDECEA` | `#C0392B` | `A8: [MANUAL] Rep re-checks data` |
| `A9` | Lane 4 | `C9` | Decision (diamond) | `#FFFFFF` | `#C0392B` | `A9: Region correct?` |
| `E1` | Lane 4 | `C10` | Start or end (rounded rectangle) | `#EEEEEE` | `#616161` | `E1: Lead is worked` |

### 5. Frame 1 Connectors

| From | To | Label | Style |
|:---|:---|:---|:---|
| `A1` | `A2` | none | Solid, black, arrowhead at the destination |
| `A2` | `A3` | none | Solid, black, arrowhead |
| `A3` | `A4` | none | Solid, black, arrowhead |
| `A4` | `A5` | none | Solid, black, arrowhead |
| `A5` | `A6` | none | Solid, black, arrowhead |
| `A6` | `A7` | none | Solid, black, arrowhead |
| `A7` | `A8` | none | Solid, black, arrowhead |
| `A8` | `A9` | none | Solid, black, arrowhead |
| `A9` | `E1` | `Yes` | Solid, black, arrowhead |
| `A9` | `A6` | `No: bounce and re-route` | Dashed, `#C0392B`, arrowhead, routed above the lane so it does not cross other nodes |

### 6. Frame 1 Defect Markers

Place a small circle, 36 pixels across, fill `#C0392B`, white text, at the top right corner of each node listed.

| Marker Text | Node |
|:---|:---|
| `D1` and `D2` | `A2`, `A4`, `A5` |
| `D3` and `D5` | `A6` |
| `D4` | `A8` |
| `D6` | `A9` |

If a node carries two markers, place them side by side. Do not stack them.

### 7. Frame 2 Lanes (Top to Bottom)

| Lane Order | Lane Label |
|:---|:---|
| 1 | `Prospect / Web Form` |
| 2 | `Translation Layer` |
| 3 | `Salesforce Developer Sandbox` |
| 4 | `Sales Operations Manager` |
| 5 | `Regional Sales Representative` |

### 8. Frame 2 Nodes

| Node ID | Lane | Column | Shape | Fill | Border | Exact Label Text |
|:---|:---|:---|:---|:---|:---|:---|
| `T1` | Lane 1 | `C1` | Start or end (rounded rectangle) | `#EEEEEE` | `#616161` | `T1: Prospect submits web form` |
| `T2` | Lane 2 | `C2` | Rectangle | `#E8F5E9` | `#2E7D32` | `T2: [AUTO] Apply translation sequence` |
| `T2D` | Lane 2 | `C3` | Decision (diamond) | `#FFFFFF` | `#2E7D32` | `T2D: Hold?` |
| `T3` | Lane 4 | `C3` | Rectangle | `#FFF4E0` | `#E67E22` | `T3: [CONTROL] Exception review by TR- code` |
| `T4` | Lane 3 | `C4` | Rectangle | `#E8F5E9` | `#2E7D32` | `T4: [AUTO] Load lead: raw and translated fields` |
| `T5` | Lane 3 | `C5` | Decision (diamond) | `#FFFFFF` | `#2E7D32` | `T5: VR01 to VR09 pass?` |
| `T6` | Lane 3 | `C6` | Rectangle | `#E8F5E9` | `#2E7D32` | `T6: [AUTO] Compute Account_Size_Tier__c` |
| `T7` | Lane 3 | `C7` | Rectangle | `#E8F5E9` | `#2E7D32` | `T7: [AUTO] Assign to regional Queue` |
| `T8` | Lane 5 | `C8` | Rectangle | `#E8F5E9` | `#2E7D32` | `T8: Rep claims classified lead` |
| `T9` | Lane 4 | `C8` | Rectangle | `#E8F5E9` | `#2E7D32` | `T9: [AUTO] Reports to dashboard view` |
| `E2` | Lane 5 | `C9` | Start or end (rounded rectangle) | `#EEEEEE` | `#616161` | `E2: Lead is worked` |

### 9. Frame 2 Sticky Notes (Field Continuity)

Attach one sticky note, 160 by 120 pixels, fill `#FFFDE7`, directly beneath each node listed. The text is exact.

| Attach Beneath | Sticky Note Text |
|:---|:---|
| `T2` | `Rule Sets 1 to 5 in SEMANTIC_TRANSLATION_MAP.md` |
| `T4` | `Raw: Intake_Country_Raw__c, Intake_Region_Raw__c, Intake_Company_Size_Raw__c, Intake_Currency_Raw__c. Translated: Country, Country_ISO_Code__c, NumberOfEmployees, Billing_Currency_Code__c, Geographic_Territory_Code__c, Sales_Territory__c` |
| `T5` | `Gate: VR01 to VR09` |
| `T6` | `Formula-Derived: T1_MICRO, T2_SMB, T3_MID_MARKET, T4_ENTERPRISE` |
| `T7` | `Queues: Lead_Queue_NAM, Lead_Queue_LATAM, Lead_Queue_EMEA, Lead_Queue_APAC, Lead_Queue_Unrouted` |

### 10. Frame 2 Connectors

| From | To | Label | Style |
|:---|:---|:---|:---|
| `T1` | `T2` | none | Solid, black, arrowhead |
| `T2` | `T2D` | none | Solid, black, arrowhead |
| `T2D` | `T3` | `Yes: HOLD` | Solid, `#E67E22`, arrowhead |
| `T2D` | `T4` | `No: LOAD` | Solid, `#2E7D32`, arrowhead |
| `T3` | `T2` | `Resubmit corrected` | Dashed, `#E67E22`, arrowhead, routed so it does not cross `T2D` |
| `T4` | `T5` | none | Solid, black, arrowhead |
| `T5` | `T3` | `No: rule fired` | Solid, `#E67E22`, arrowhead |
| `T5` | `T6` | `Yes` | Solid, `#2E7D32`, arrowhead |
| `T6` | `T7` | none | Solid, black, arrowhead |
| `T7` | `T8` | none | Solid, black, arrowhead |
| `T7` | `T9` | none | Solid, black, arrowhead |
| `T8` | `E2` | none | Solid, black, arrowhead |

### 11. Frame 2 Gap Tags

Place a small rounded tag, 70 by 30 pixels, fill `#1565C0`, white text, at the bottom right corner of each node listed.

| Tag Text | Node |
|:---|:---|
| `GT-07` | `T1` |
| `GT-07`, `GT-08` | `T2` |
| `GT-09`, `GP-01` | `T3` |
| `GT-01`, `GT-02`, `GT-04` | `T4` |
| `GT-03` | `T5` |
| `GT-06` | `T6` |
| `GT-05`, `GP-03` | `T7` |
| `GT-10` | `T9` |

Tags `GT-07`, `GT-08`, and `GT-09` must use border `#C0392B` with a 3 pixel width, so a viewer sees at a glance which gaps are **not** closed by this repository.

### 12. Frame 3: Legend and Gap Key

Build the legend as a table with these rows. Each row begins with a small sample of the shape or color it describes.

| Legend Entry | Sample | Meaning |
|:---|:---|:---|
| `[MANUAL]` | Rectangle, fill `#FDECEA`, border `#C0392B` | A person performs the step by hand |
| `[AUTO]` | Rectangle, fill `#E8F5E9`, border `#2E7D32` | The system performs the step with no person involved |
| `[CONTROL]` | Rectangle, fill `#FFF4E0`, border `#E67E22` | A deliberate human decision point |
| Decision | Diamond | A yes or no question that changes the path |
| Defect marker | Red circle with `D` number | A defect from the `As-Is` Defect Register |
| Gap tag | Blue tag | A gap from the Gap Analysis tables |
| Red-bordered gap tag | Blue tag with red border | A gap **not** closed by this repository |
| Dashed connector | Dashed line | A loop back to an earlier step |

Beneath the legend, add the three-line note below as a sticky note, fill `#FFFDE7`.

```text
As-Is is a modelled process, not an observed one.
The 10 hours per week is a scenario premise, not a measurement.
All data shown is synthetic or generic.
```

### 13. Typography and Accessibility

| Item | Specification |
|:---|:---|
| **Minimum Font Size** | 14 for node text, 12 for tags and sticky notes |
| **Font** | Use the board's default sans-serif font throughout |
| **Meaning Without Color** | Every step carries a text prefix, `[MANUAL]`, `[AUTO]`, or `[CONTROL]`, so the diagram stays readable in grayscale |
| **Alignment** | Align every node to the grid so connectors run straight wherever possible |

### 14. Delivery and Quality Checks

1. The delivered canvas is two `PNG` images rendered from one `SVG` drawing: `assets/as_is_canvas.png` (the title, Frame 1, and Frame 3, 2980 by 1688 pixels) and `assets/to_be_canvas.png` (Frame 2 and Frame 3, 2980 by 1988 pixels).
2. If the canvas is rebuilt in `Miro`, select all three frames, or the whole board, export each frame, with the legend, as a separate `PNG` at the highest resolution offered, and save them over those file names.
3. Run every check in the table below on whichever version is published.

| # | Quality Check | Pass Condition |
|:--|:---|:---|
| 1 | Node count | Frame 1 has 10 nodes, Frame 2 has 11 nodes |
| 2 | Connector count | Frame 1 has 10 connectors, Frame 2 has 12 connectors |
| 3 | Label accuracy | Every node label matches the Exact Label Text column character for character |
| 4 | Defect markers | Each of `D1` to `D6` appears at least once in Frame 1 |
| 5 | Gap tags | Each of `GT-01` to `GT-10` that appears in the tag table is present in Frame 2 |
| 6 | Readability | At 100% zoom, no text is clipped, overlapping, or smaller than 12 |
| 7 | Crossings | No connector crosses a node, and crossings between connectors are kept to a minimum |
| 8 | Field names | Every field name in a sticky note matches `DATA_GLOSSARY.md` exactly |
| 9 | Disclaimer | The three-line note is present in Frame 3, and Frame 3 appears under each image |
| 10 | Data | No real prospect, company, or personal data appears anywhere |

> 📌 **[DELIVERY NOTE]**: One combined image was too tall to read comfortably when opened at full size, so the canvas is delivered as two images, one per frame. `README.md` embeds both.

---

## 🧾 Traceability Matrix

| `To-Be` Step | Fields Involved | Rules Involved | Defined In |
|:---|:---|:---|:---|
| `T2` Translate | `Country_ISO_Code__c`, `Billing_Currency_Code__c`, `Geographic_Territory_Code__c`, `NumberOfEmployees` | `TR-` codes | `docs/SEMANTIC_TRANSLATION_MAP.md` |
| `T3` Exception review | None stored | `TR-MISSING`, `TR-UNMAPPED`, `TR-AMBIGUOUS`, `TR-CONFLICT`, `TR-STRADDLE`, `TR-OVERLENGTH`, `TR-DUPLICATE` | `docs/SEMANTIC_TRANSLATION_MAP.md` |
| `T4` Load | All ten custom `Lead` fields | None | `DATA_GLOSSARY.md` |
| `T5` Gate | `Country_ISO_Code__c`, `NumberOfEmployees`, `Billing_Currency_Code__c`, `Geographic_Territory_Code__c`, `Sales_Territory__c`, `Intake_Source_Payload_ID__c` | `VR01` to `VR09` | `docs/SANDBOX_BUILD_RUNBOOK.md`, Phase 7 |
| `T6` Classify | `Account_Size_Tier__c`, `NumberOfEmployees` | Formula | `docs/SANDBOX_BUILD_RUNBOOK.md`, section 4.3 |
| `T7` Route | `Geographic_Territory_Code__c`, `OwnerId` | `Lead Assignment Rules` entries 1 to 5 | `docs/SANDBOX_BUILD_RUNBOOK.md`, Phase 8 |
| `T9` Pipeline view | All `Lead` fields in the report | None | `docs/SALESFORCE_DASHBOARD_VIEW.md` |

---

## 🚧 Limits of This Analysis

| # | Limit | Consequence |
|:--|:---|:---|
| 1 | The `As-Is` process is modelled from a one-paragraph premise | The steps are a reasoned reconstruction. No interviews, observation, or system logs support them. |
| 2 | No lead volume, handling time, or hold rate is known | The effort model gives relationships and break-even points, not savings |
| 3 | Gaps `GT-07`, `GT-08`, and `GT-09` are open | The process is made correct and traceable by this repository, but it is not made hands-free |
| 4 | Routing from the `Lightning Experience` interface is unconfirmed | `T7` depends on the outcome of the smoke test in `docs/SANDBOX_BUILD_RUNBOOK.md`, Phase 9 |
| 5 | Effort is sized relatively, not in hours | No hour estimate is defensible without team and tooling data |
| 6 | The canvas was drawn as a vector diagram, not built in `Miro` | The specification is written in `Miro` terms but has not been executed in `Miro`. A rebuild there would be done by hand. |

---

## 🔁 Hand-Off

| Next File | Dependency on This Analysis |
|:---|:---|
| `payloads/web_form_payload_sample.json` | Supplies the records that the `To-Be` process in this document operates on |
| `docs/VALIDATION_TEST_MATRIX.md` | Tests `T5` and `T7`, and records the outcome that decides whether `GT-05` is closed. `GT-05` closed for file loads, branch A. |
| `docs/SALESFORCE_DASHBOARD_VIEW.md` | Closes `GT-10` and defines `T9` |
| `README.md` | Embeds `assets/as_is_canvas.png` and `assets/to_be_canvas.png` |
