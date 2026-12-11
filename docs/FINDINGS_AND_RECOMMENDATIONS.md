# `docs/FINDINGS_AND_RECOMMENDATIONS.md`

> What the committed payloads, rules and test record of `salesforce-pipeline-lead-routing` show when they are recomputed, what they cannot show, and what the business should do next.

> 📌 **[SYNTHETIC DATA NOTICE]**: Every figure below comes from the 15 invented records in `payloads/web_form_payload_sample.json`, the 4 leads loaded from them, and the 47 recorded test cases. The records, the rules and the expected outcomes were written by the same author (D.G.S). Nothing here describes a real pipeline.

> ⚠️ **[SCOPE BOUNDARY]**: This document adds no code to the repository. Every number can be reproduced by hand or in a spreadsheet from the committed files, and each finding names the records to inspect. Each finding is labelled **Computed** (checked against the committed data) or **Proposed** (a design judgement that was not tested). A scratch re-implementation of the ten translation steps, kept outside the repository, was used only to double-check the arithmetic.

> ⚠️ **[SAMPLE ARTIFACT]**: The 73.3% hold rate that appears below (11 of 15) is a property of how the batch was written. The batch was built so that every reason code fires at least once. It must not be quoted as a hold rate, a defect rate or a forecast.

---

## 🎯 Bottom Line

**Headline.** The build does what its recorded tests say it does: 15 payloads in, 4 loaded and routed, 11 held with a reason, and 47 of 47 test cases passed. What the data cannot tell anyone is whether this design saves time. That depends on one number the repository does not contain, the hold rate on real sign-ups, compared with a break-even rate of `as_is_minutes_per_lead ÷ review_minutes_per_hold`. Everything else in this document is either a limit that the 15 records expose or a decision the business has to make before the number can be trusted.

**The next three actions, in priority order.**

| Priority | Action | Why it is in this position |
|:---|:---|:---|
| 1 | Run the gate in shadow mode on real sign-ups and record the hold rate, the reason mix, the minutes per held lead and the minutes per lead today (`R1`) | It is the only action that turns the cost model from a formula into an answer, and it costs the least |
| 2 | Decide the billing-currency vocabulary against the countries the company sells into (`R2`) | 4 of the 12 seed countries cannot be billed in their own currency under the seven allowed tokens (`F8`). This is a decision, not a build, and it has to be made before the hold rate is measured or the measurement will count a policy gap as a data defect |
| 3 | Move the controlled inputs to the web form so `country`, `currency` and size arrive as tokens (`R3`) | 8 of the 11 holds in the sample are preventable at the form (`F3`), but it is the largest effort of the three and only pays off if the measured hold rate in `R1` is above the break-even rate |

**Why the order matters.** If the form is rebuilt first, the business spends the most effort before it knows whether the problem is large. If the currency question is left until after measurement, every `AED`, `JPY`, `MXN` and `BRL` sign-up is counted as a hold and the measured rate is inflated by a policy choice. Measuring first, with the vocabulary decided, gives a number that can be compared with the break-even rate.

---

## 📑 Table of Contents

- [Bottom Line](#-bottom-line)
- [Why This Document Exists](#-why-this-document-exists)
- [Findings](#-findings)
  - [F1: The batch does not demonstrate the problem the README leads with](#f1-the-batch-does-not-demonstrate-the-problem-the-readme-leads-with)
  - [F2: Where the 11 holds stop, and what the "first hold only" rule hides](#f2-where-the-11-holds-stop-and-what-the-first-hold-only-rule-hides)
  - [F3: Who has to act on a hold](#f3-who-has-to-act-on-a-hold)
  - [F4: The dashboard cannot see 11 of the 15 records](#f4-the-dashboard-cannot-see-11-of-the-15-records)
  - [F5: Five holds have nothing to do with the queue](#f5-five-holds-have-nothing-to-do-with-the-queue)
  - [F6: The tier boundaries and the form bands are one definition](#f6-the-tier-boundaries-and-the-form-bands-are-one-definition)
  - [F7: The employee-count convention changes totals but never tiers](#f7-the-employee-count-convention-changes-totals-but-never-tiers)
  - [F8: The seven currency tokens do not cover four of the twelve countries](#f8-the-seven-currency-tokens-do-not-cover-four-of-the-twelve-countries)
  - [F9: Four duplicate definitions, two answers](#f9-four-duplicate-definitions-two-answers)
  - [F10: The region check fires once, and one exception was never exercised](#f10-the-region-check-fires-once-and-one-exception-was-never-exercised)
  - [F11: Queue coverage depends on a probe file](#f11-queue-coverage-depends-on-a-probe-file)
- [What the Business Should Do Next](#-what-the-business-should-do-next)
- [Tying the Output to Cost](#-tying-the-output-to-cost)
- [How I Would Validate It](#-how-i-would-validate-it)
- [Questions I Would Put to the Stakeholders](#-questions-i-would-put-to-the-stakeholders)
- [What I Would Challenge in This Design](#-what-i-would-challenge-in-this-design)
- [What Was Not Verified](#-what-was-not-verified)

---

## 🧭 Why This Document Exists

`README.md` and `docs/VALIDATION_TEST_MATRIX.md` answer "does it run". They show that the rules fire, that the 4 loaded leads land in the right queues, and that all 47 test cases passed. A decision-maker has two further questions. The first is what is true in the output once it is looked at from a different angle than the one the rules were written from. The second is what to do next, in what order, and who should do it.

This document answers those two questions from the files already committed. It also states, per finding, what the sample is able to support and what it is not.

| Source Read | What It Supplied |
|:---|:---|
| `payloads/web_form_payload_sample.json` | The 15 raw records, the 15 expected outcomes and the batch definitions |
| `payloads/lead_import_batch_01.csv` | The 4 loaded leads as they were imported |
| `docs/SEMANTIC_TRANSLATION_MAP.md` | The ten translation steps, the alias tables, the outcome codes and their resolution owners |
| `docs/SANDBOX_BUILD_RUNBOOK.md` | The `Territory Routing` rule entries (routing reads `Geographic_Territory_Code__c` only) |
| `docs/VALIDATION_TEST_MATRIX.md` | The 47 recorded cases, the routing discovery test `TS-14` and the known limits |
| `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` | The `10 hours per week` scenario premise and the existing cost sensitivity model |
| `docs/SALESFORCE_DASHBOARD_VIEW.md` | What the dashboard widgets read |

> 📌 **[DESIGN ASSUMPTION]**: Throughout this document, "loaded" means `PL-000001`, `PL-000002`, `PL-000005` and `PL-000013`, the four records the translation layer cleared. "Held" means the other 11. Record numbers such as "record 14" are the `batch_seq` positions in the JSON file, so `PL-000001` appears at positions 1 and 14, and `pl-000005` at position 15.

---

## 🔍 Findings

### F1: The batch does not demonstrate the problem the README leads with

**Computed.**

`README.md` states that incoming records "lack region, company size, or currency markers". The 15 records can be checked against that sentence directly.

| Field | Required by the gate? | Blank in the 15 records | Which records |
|:---|:---|:---|:---|
| `region` | No (optional) | 0 | None |
| `company_size` | Yes | 1 | `PL-000009` (key absent) |
| `currency` | Yes | 1 | `PL-000010` (`null`) |
| `last_name` | Yes | 1 | `PL-000008` (empty string) |

The dominant intake defect in the batch is not a missing marker. It is a marker in the wrong form.

| Field | Values already in canonical form | Values that needed an alias translation | Values with no valid translation |
|:---|:---|:---|:---|
| `country` | 2 of 15 (`CA` twice) | 13 of 15 | 0 |
| `currency` | 8 of 14 non-blank | 4 of 14 (`£`, `C$`, `€`, `C$`) | 2 of 14 (`AED` is outside the seven tokens, `$` is ambiguous) |

The batch also carries two different "hold rates" that a reader could confuse. `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` correctly refuses to quote the first.

| Set | Held | Total | Share |
|:---|:---|:---|:---|
| The 7 seed records `PL-000001` to `PL-000007` | 4 | 7 | 57.1% |
| The full 15-record batch | 11 | 15 | 73.3% |

**So what.** The sample demonstrates that the translation rules handle free-text variation, which is the honest claim. It does not demonstrate that missing region is a problem, because `region` is never blank and is not even a required key. It also cannot demonstrate how often any defect occurs.

**Caveat.** The same author wrote the records and the rules. A batch written to fire every code will always show a high hold share.

### F2: Where the 11 holds stop, and what the "first hold only" rule hides

**Computed** (counts). **Proposed** (the test that would settle the hidden-defect question).

| Translation step | Holds that stop here | Records |
|:---|:---|:---|
| 2 Presence | 3 | `PL-000008`, `PL-000009`, `PL-000010` |
| 5 Region cross-check | 1 | `PL-000004` |
| 6 Currency | 2 | `PL-000003`, `PL-000006` |
| 7 Company size | 1 | `PL-000007` |
| 8 Lead source and identity (lengths) | 2 | `PL-000011`, `PL-000012` |
| 9 Duplicate `payload_id` | 2 | records 14 and 15 |
| 10 Decide (`LOAD`) | 0 holds, 4 loads | `PL-000001`, `PL-000002`, `PL-000005`, `PL-000013` |

Every one of the 11 held records carries exactly one defect. The map says so: the seed set "deliberately carries one defect per held record". That means the documented limit "only the first hold in the sequence is reported per record" has never been exercised on a record with two defects.

The threshold analysis in `F6` shows why that matters. When a boundary is moved by one, `PL-000011` and record 15 change from `TR-OVERLENGTH` and `TR-DUPLICATE` to `TR-STRADDLE`, because the size step runs before the length and duplicate steps and the new code masks the old one.

**So what.** A reviewer who fixes the reported defect on a real record may meet a second hold on the next pass. The number of review rounds per held lead is therefore at least 1 and is unmeasured. The cost model in `Tying the Output to Cost` uses minutes per hold and does not include extra rounds.

**Caveat.** The sample cannot say how common two-defect records are. A record such as `$` currency plus a 256-character company name has never been run through the sequence.

### F3: Who has to act on a hold

**Computed.** The owner for each code comes from the Outcome Codes table in `docs/SEMANTIC_TRANSLATION_MAP.md`.

| Resolution owner (from the map) | Codes | Holds | Share of 11 |
|:---|:---|:---|:---|
| Request the value, clarification, narrower size or shorter value from the source | `TR-MISSING` (3), `TR-AMBIGUOUS` (1), `TR-STRADDLE` (1), `TR-OVERLENGTH` (2) | 7 | 63.6% |
| Confirm which value or record is correct | `TR-CONFLICT` (1), `TR-DUPLICATE` (2) | 3 | 27.3% |
| Decide whether to extend the vocabulary, or reject | `TR-UNMAPPED` (1) | 1 | 9.1% |

Of the 11, 8 could in principle have been prevented at the web form (`TR-MISSING` by required fields, `TR-AMBIGUOUS` and `TR-STRADDLE` by dropdowns, `TR-OVERLENGTH` by field limits, `TR-CONFLICT` by deriving region from country). The 2 duplicates need identity handling and the 1 `TR-UNMAPPED` needs a vocabulary decision.

**So what.** 7 of the 11 holds need a reply from the prospect or the form owner. The lead is waiting on a third party, and nothing in the repository measures how long that takes.

**Caveat.** The 8-of-11 split is my classification of what a form can prevent, not a tested result. Whether a form can reject an `AED` sign-up is a business decision (`F8`).

### F4: The dashboard cannot see 11 of the 15 records

**Computed.**

Held records never enter `Salesforce` (`T2D` in `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` sends them to exception review before `T4` loads anything). The dashboard reads `Lead` records, so it sees 4 of 15.

| Territory (derived from `country`) | Visible on the dashboard (loaded) | Invisible (held) | Total |
|:---|:---|:---|:---|
| `NAM` | 2 | 3 | 5 |
| `EMEA` | 1 | 4 | 5 |
| `APAC` | 1 | 3 | 4 |
| `LATAM` | 0 | 1 | 1 |
| Total | 4 | 11 | 15 |

The `Routing Exceptions` widget reads `0 of 4`. That figure measures only whether the owner of a loaded lead matches its territory queue. It does not measure the 11 records that never became leads.

**So what.** A team that watches only the dashboard would see 4 leads and a clean exception count while 73.3% of the batch sat outside `Salesforce`. In this build the real exception count is the hold list, and it has no home in the org (`What I Would Challenge in This Design`, challenge 4).

**Caveat.** The territory of each held record is derived from `country` using the alias table. For `PL-000004` the region contradicts the country, so its territory (`NAM`) is the country-derived value and not a confirmed one.

### F5: Five holds have nothing to do with the queue

**Computed** (the count). **Proposed** (the design change).

The `Territory Routing` rule has four entries that read `Geographic_Territory_Code__c` and nothing else (`docs/SANDBOX_BUILD_RUNBOOK.md`, Phase 8.2). Five of the 11 holds are for a billing currency or a company size, neither of which the rule reads. Their queue is already determined by `country`.

| Record | Hold reason | Territory fixed by `country` | Queue it would have reached |
|:---|:---|:---|:---|
| `PL-000003` | `TR-UNMAPPED` currency (`AED`) | `EMEA` | `Lead Queue EMEA` |
| `PL-000006` | `TR-AMBIGUOUS` currency (`$`) | `APAC` | `Lead Queue APAC` |
| `PL-000007` | `TR-STRADDLE` size (`1-50`) | `APAC` | `Lead Queue APAC` |
| `PL-000009` | `TR-MISSING` size | `EMEA` | `Lead Queue EMEA` |
| `PL-000010` | `TR-MISSING` currency | `APAC` | `Lead Queue APAC` |

The other 6 holds cannot be routed safely: `PL-000008` has no `last_name`, `PL-000011` and `PL-000012` exceed a field length, `PL-000004` has a country and region that disagree, and the two duplicates are repeats.

**So what.** 5 of 11 prospects wait for a data fix that has no bearing on who should call them. If lead response time matters, the design pays that wait for a defect that does not affect routing.

**Caveat.** Loading these 5 would need `VR01`, `VR02` and `VR03` to be relaxed, because those rules block a save with a blank currency or employee count, and `AED` is not in the picklist. Relaxing a validation rule loses the guarantee the gate was built to give. This is a design trade, not a free fix, and none of it was tested.

### F6: The tier boundaries and the form bands are one definition

**Computed.**

The size bands the form offers (`11-50`, `51-200`, `201-500`) sit exactly on the tier boundaries (T1 1 to 10, T2 11 to 50, T3 51 to 200, T4 201 and above). I moved each of the three boundaries by one, one change at a time, and recomputed the translation outcome for all 15 records.

| Single change | New boundaries (T1 ends, T2 ends, T3 ends) | Loaded leads that go from `LOAD` to `HOLD` | Held records whose reason code changes |
|:---|:---|:---|:---|
| T1 ends at 9 | 9, 50, 200 | None | None |
| T1 ends at 11 | 11, 50, 200 | `PL-000005` | `PL-000011`, record 15 |
| T2 ends at 49 | 10, 49, 200 | `PL-000005` | `PL-000011`, record 15 |
| T2 ends at 51 | 10, 51, 200 | `PL-000001`, `PL-000013` | `PL-000012`, record 14 |
| T3 ends at 199 | 10, 50, 199 | `PL-000001`, `PL-000013` | `PL-000012`, record 14 |
| T3 ends at 201 | 10, 50, 201 | None | None |

- 4 of the 6 single changes put at least one loaded lead on hold.
- 3 of the 4 loaded leads (`PL-000001`, `PL-000005`, `PL-000013`) are exposed to some single change. `PL-000002` (a point value of 120 inside T3) never moves.
- In every case the cause is the same: the band `11-50` or `51-200` now spans two tiers and is held as `TR-STRADDLE`. No loaded lead is reassigned to a different tier.
- No routing outcome changes under any of the six changes, because routing reads the territory and not the tier.

**So what.** The gate holds rather than guesses, which is deliberate and correct. The consequence is that the form bands and the tier boundaries cannot be changed independently. If the business moves a boundary, the form has to move the same day or every lead in the affected band is held.

**Caveat.** The boundaries in `Account_Size_Tier__c` and the bands in the form were both set by the same author, so their alignment is by construction. The sensitivity was computed on the documented rules, not by editing the formula in the org.

### F7: The employee-count convention changes totals but never tiers

**Computed.** A null result for tiers, a large result for totals.

A band is stored as its lower bound (`51-200` is stored as `51`). I recomputed the four loaded leads with the midpoint and with the upper bound.

| Lead | Raw `company_size` | Lower bound (stored) | Midpoint | Upper bound | Tier under all three |
|:---|:---|:---|:---|:---|:---|
| `PL-000001` | `51-200` | 51 | 125.5 | 200 | `T3_MID_MARKET` |
| `PL-000002` | `~120 employees` | 120 | 120 | 120 | `T3_MID_MARKET` |
| `PL-000005` | `11-50` | 11 | 30.5 | 50 | `T2_SMB` |
| `PL-000013` | `51-200` | 51 | 125.5 | 200 | `T3_MID_MARKET` |
| Total | | 233 | 401.5 | 570 | |
| Average per lead | | 58.25 | 100.375 | 142.5 | |

The total is 1.72 times larger under the midpoint and 2.45 times larger under the upper bound. The tier of every lead is identical under all three conventions.

**So what.** `Account_Size_Tier__c` is safe to report on. An average or total of `NumberOfEmployees` is a statement about the storage convention, not about the companies, and it should not appear on a dashboard or in a pipeline review.

**Caveat.** Open-ended bands such as `1001+` have no upper bound, so the upper-bound definition is undefined for them. None of the four loaded leads is open-ended, so the comparison above is complete for the loaded set only.

### F8: The seven currency tokens do not cover four of the twelve countries

**Computed** (the token set and the country set come from the repository). **General knowledge** (the native currency of each country is ISO 4217 knowledge and is not stored in the repository).

The seven tokens are `USD`, `EUR`, `GBP`, `INR`, `AUD`, `CAD` and `SGD`. The 12 seed countries are those of the four territories.

| Territory | Countries in the seed set | Countries whose native currency is outside the seven tokens | Which |
|:---|:---|:---|:---|
| `NAM` | 2 | 0 | None |
| `LATAM` | 2 | 2 | Mexico (`MXN`), Brazil (`BRL`) |
| `EMEA` | 4 | 1 | United Arab Emirates (`AED`) |
| `APAC` | 4 | 1 | Japan (`JPY`) |
| Total | 12 | 4 | |

Two records in the batch show the effect:

| Record | Country | Currency sent | Outcome |
|:---|:---|:---|:---|
| `PL-000003` | UAE | `AED` (the correct local currency) | Held, `TR-UNMAPPED` |
| `PL-000013` | Japan | `USD` | Loaded |

The gate treats the correct local currency as an error and accepts a different valid token without question. 1 of the 4 loaded leads (25%) is in a country whose own currency cannot be entered at all.

**So what.** Both countries in `LATAM` can only ever load with a currency that is not their own. Whether that is acceptable depends on how the company bills, which the repository does not say. If it bills those customers in `USD`, the vocabulary is fine and the `AED` rule is a policy. If it bills in local currency, the vocabulary is a defect.

**Caveat.** This is the same gap the Backstop Matrix in `docs/SEMANTIC_TRANSLATION_MAP.md` names as "wrong-but-valid currency", seen from the country side. The native-currency column is general knowledge and was not checked against a source during this work.

### F9: Four duplicate definitions, two answers

**Computed.**

The gate treats a repeated `payload_id`, after upper-casing, as a duplicate. I recomputed the batch under three other definitions.

| Duplicate definition | Pairs found (by `batch_seq`) | Does it agree with the gate? |
|:---|:---|:---|
| `payload_id`, upper-cased (the gate) | 1 and 14, 5 and 15 | Reference |
| `email`, case-insensitive | 1 and 14 | No: misses 5 and 15 |
| `company_name` and `last_name` | 1 and 14, 5 and 15 | Yes, for this batch |
| `company_name` only | 1 and 14, 5 and 15 | Yes, for this batch |

The two pairs are different kinds of event. Records 1 and 14 are the same person (`Ava Morgan`, `ava.morgan@example.com`) sent twice. Records 5 and 15 are two different contacts at `Maple Ridge Software`: `Emma Tremblay` and `Olivier Tremblay`, with different emails, that share a `payload_id` once the case is ignored.

**So what.** The `payload_id` rule is the only one of the four that flags both pairs without assuming the answer. Deduplicating on company would merge two real contacts at one account, which is the opposite of what a B2B sales team wants. Because the gate holds a duplicate and does not delete it, record 15 is not lost. It waits for the "resend or different record" decision that the map assigns to a person.

**Caveat.** Two pairs, both written by the author, is not enough to rank the definitions. It shows only that they disagree on the pair the author designed to be a conflicting duplicate.

### F10: The region check fires once, and one exception was never exercised

**Computed.** Mostly a null result.

| Question | Result |
|:---|:---|
| Records where `region` implies a different territory token than `country` | 1 of 15 (`PL-000004`, country United States, region `Europe`) |
| Would routing on `region` first change any loaded lead? | No. The four loaded leads have regions that agree with their countries |
| Records in the payload that exercise the known divergence (Mexico with region `North America`) | 0. The only Mexico record, `PL-000011`, has region `Latin America` |

The one record the check catches was written to be caught. Under region-first routing it would be sent to `EMEA`, which is wrong for a United States company, and it would load instead of being held.

**So what.** Country-first routing with a region cross-check is the safer definition, and the sample supports it only weakly. The known-divergence exception, the single rule that stops `Mexico` and `North America` from raising false conflicts, has no payload record behind it.

**Caveat.** I did not find the divergence case in `docs/VALIDATION_TEST_MATRIX.md` either. If it is covered there under a name I did not search for, this finding is narrower than stated.

### F11: Queue coverage depends on a probe file

**Computed** (counts). The probe result comes from `docs/VALIDATION_TEST_MATRIX.md`.

| Queue | Leads loaded from the 15-record batch | How the queue was evidenced |
|:---|:---|:---|
| `Lead Queue NAM` | 2 | `TS-14a`, `TS-14c` |
| `Lead Queue EMEA` | 1 | `TS-14b` |
| `Lead Queue APAC` | 1 | `TS-14d` |
| `Lead Queue LATAM` | 0 | `TS-14e`, using a separate file `latam_probe.csv` (`PL-900140`) |
| `Lead Queue Unrouted` | 0 | Not reachable by any valid lead (the repository's own design finding) |

**So what.** The batch alone exercises 3 of the 5 queues. The fourth was covered by a probe that is not part of the 15-record payload, and the fifth is a catch-all that no valid record can reach. A team that watches the dashboard will see a `LATAM` queue that is permanently empty in this dataset, and the empty bar is a property of the sample, not a market.

**Caveat.** The 2/1/1/0 split is the product of which records the author chose to make valid. `LATAM` has 2 of the 12 seed countries and 1 of the 15 records, and that record is held.

---

## 🚀 What the Business Should Do Next

| # | Recommendation | Owner | Effort | Evidence | Status |
|:---|:---|:---|:---|:---|:---|
| `R1` | Run the gate in shadow mode on real sign-ups for at least four weeks. Record hold rate, reason mix, minutes per held lead, rounds per held lead and minutes per lead under the manual process | Sales Operations Manager | S | `F1`, `F2`, `F3`, cost section | Not tested. Needs real traffic, which the repository does not have |
| `R2` | Decide the billing-currency vocabulary against the countries the company sells into, then either extend the picklist and alias table or document `USD` as the billing default | Revenue Operations lead with finance | S to decide, M to build | `F8` | Gap computed. No change built or tested |
| `R3` | Make the web form emit tokens: country, currency and size band as dropdowns, required fields enforced, field limits set, region derived from country | Form or web owner | L | `F1`, `F3` | Proposed. The 8-of-11 preventable count is my classification |
| `R4` | Give held records a place and a clock: a list the exception reviewer works from, with the hold code, the date held and the owner | Sales Operations Manager | M | `F3`, `F4` | Proposed. Not built, because the build is zero-script and uses no custom object for holds |
| `R5` | Decide whether a hold that does not affect territory should route with a flag instead of waiting | Head of Sales with Sales Operations | M | `F5` | Proposed. Needs `VR01` to `VR03` relaxed, which is untested |
| `R6` | Name one owner for the size bands and the tier boundaries, and change them only together | Revenue Operations lead | S | `F6` | Computed on the documented rules. Not tested by editing the formula in the org |
| `R7` | Report `Account_Size_Tier__c` counts only. Do not total or average `NumberOfEmployees` | Analytics | S | `F7` | Computed |
| `R8` | Add two records to the payload before the next test cycle: one with two defects, and one Mexico record with region `North America` | Build author | S | `F2`, `F10` | Proposed. Adds data to a committed file, so it needs a re-run of the affected test cases |

**My view.** If I owned this rollout I would ship `R1` this week, together with `R6` and `R7`, which cost nothing and remove two ways to misread the output. I would put `R2` on the agenda for the same meeting because it is a decision and not work. I would not ship `R3` yet: it is the biggest piece of effort and I cannot justify it without the hold rate from `R1`. I would not ship `R5` at all until the business confirms that response time, and not data completeness, is what it is losing deals on, because relaxing the validation rules gives up the guarantee that makes the loaded leads trustworthy. `R4` is the one I would build next after `R1`, since the hold list is invisible today and the measurement in `R1` needs it anyway.

---

## 💰 Tying the Output to Cost

The existing model in `docs/AS_IS_TO_BE_GAP_ANALYSIS.md` already converts the `10 hours per week` scenario premise into a table of hold rates and break-even points. This section adds one thing that the sample does support, the mix of who has to act on a hold (`F3`), and shows what it does to the review time.

**Observed (from the committed data).**

| Quantity | Value | Where it comes from |
|:---|:---|:---|
| Holds in the batch | 11 of 15 | `payloads/web_form_payload_sample.json` |
| Holds that need the source | 7 | `F3` |
| Holds that need confirmation | 3 | `F3` |
| Holds that need a vocabulary decision | 1 | `F3` |
| Weekly manual effort | 10 hours | Scenario premise, not measured |

None of these is a measured rate. The mix of 7, 3 and 1 is as authored as the 73.3%.

> ⚠️ **[ILLUSTRATIVE ASSUMPTION]**: The review minutes below are stand-ins for figures the business would supply. They are chosen to show how the formula behaves, not to forecast a result. The three scenarios are labelled low, mid and high effort. No hourly cost is used, because the repository contains no pay rate and this document does not convert hours to money.

| Assumed review minutes | `m_source` (waiting on the source) | `m_confirm` (confirm a value or record) | `m_gov` (vocabulary decision) |
|:---|:---|:---|:---|
| Low | 5 | 3 | 10 |
| Mid | 10 | 5 | 15 |
| High | 15 | 10 | 30 |

**Formulas.**

`review_min = (n_source × m_source + n_confirm × m_confirm + n_gov × m_gov) ÷ n_holds`

`to_be_hours_per_week = weekly_volume × hold_rate × review_min ÷ 60`

`break_even_hold_rate = as_is_min_per_lead ÷ review_min`

Using the observed mix (7, 3, 1 of 11), the weighted review time is:

| Scenario | Weighted `review_min` |
|:---|:---|
| Low | 4.91 minutes |
| Mid | 9.09 minutes |
| High | 15.00 minutes |

**Break-even hold rate by scenario and by assumed minutes per lead today.** A value above 100% means the `To-Be` hours cannot exceed the `As-Is` hours at any hold rate.

| Assumed `As-Is` minutes per lead | Low | Mid | High |
|:---|:---|:---|:---|
| 3 (implied volume 200 per week) | 61.1% | 33.0% | 20.0% |
| 5 (implied volume 120 per week) | Above 100% | 55.0% | 33.3% |
| 6 (implied volume 100 per week) | Above 100% | 66.0% | 40.0% |
| 10 (implied volume 60 per week) | Above 100% | Above 100% | 66.7% |

**Residual weekly hours at a volume of 120 leads (5 minutes per lead today).** The `As-Is` figure to compare against is 10.

| Hold rate | Low | Mid | High |
|:---|:---|:---|:---|
| 10% | 0.98 | 1.82 | 3.00 |
| 20% | 1.96 | 3.64 | 6.00 |
| 40% | 3.93 | 7.27 | 12.00 |

**What the table says.** At the volume the premise implies and a 10% to 20% hold rate, the residual effort is 1 to 6 hours against 10 today, so the saving is large if the hold rate is low. It disappears when the hold rate is high and the review is slow: the `High` scenario at a 40% hold rate costs 12.00 hours, more than the 10 it replaced. The scale also cuts the other way. At 60 leads a week (10 minutes per lead today) the break-even rate is 66.7% or above in every scenario. At 200 leads a week (3 minutes per lead) the break-even rate is only 20% to 61%. The factor that decides the result is the hold rate, which is why `R1` comes first.

**What the model leaves out.** One-time build effort, maintenance of the alias tables, extra review rounds (`F2`), the cost of a wrong-but-valid value that no rule catches, and the response-time cost of a lead that waits on a hold (`F5`).

---

## 🧪 How I Would Validate It

The recorded test run proves that the rules do what the author wrote them to do. It cannot prove that the rules are right, because the author also wrote the expected outcomes. My scratch re-implementation of the ten steps from `docs/SEMANTIC_TRANSLATION_MAP.md` reproduced all 15 expected outcomes, which shows that the map is unambiguous enough for a second reader to get the same answers. It does not show that the answers match real prospects.

**The backtest I would run.**

| Element | Design |
|:---|:---|
| Data | At least 200 real inbound sign-ups, or four consecutive weeks, whichever is larger |
| Method | The gate runs in shadow mode. The Sales Operations Manager routes the same sign-ups by hand, without seeing the gate's output |
| Outcomes | The manual territory, the manual currency and size reading, and the time spent on each lead |

**Pass marks, set before any real data is seen.**

| # | Measure | Pass mark |
|:---|:---|:---|
| 1 | Territory agreement between the gate and the manual routing, on loaded leads | At least 99% |
| 2 | False holds: held records that the reviewer says should have loaded | At most 5% of holds |
| 3 | Wrong-but-valid values found in a 50-lead audit of loaded leads (currency or region wrong, yet accepted) | At most 2 of 50 |
| 4 | Measured hold rate | At most 80% of the measured break-even rate (`as_is_min ÷ review_min`) |

These pass marks are my own judgement and were not fitted to the sample. If the business states a tolerance for a mis-routed lead, mark 1 should be replaced by it.

**Why I have not run this on the repository's data.** The 15 expected outcomes were written by the same person who wrote the rules and the records, so a test against them passes by construction. A backtest is only informative when the outcomes come from somewhere the rules did not control, and nothing in this repository does. Inventing real-looking outcomes to fill the gap would produce a passing result that means nothing, so the backtest stays a proposal.

---

## 🤝 Questions I Would Put to the Stakeholders

| # | Question | Why the answer changes the design |
|:---|:---|:---|
| 1 | What decision does a loaded lead drive: who calls, how fast, or what the lead is worth? | `F5` argues that holds which do not affect the queue could route. That only matters if speed is the goal |
| 2 | Who owns the tier boundaries, and who owns the size bands on the form? | `F6`: they have to move together, so one name has to be on both |
| 3 | In which currencies does the company actually bill, and does it bill Japan, Mexico, Brazil and the UAE in local currency? | `F8` and `R2` depend on it |
| 4 | What does a false hold cost compared with a mis-routed lead? | It sets the pass marks for `R1`: tolerating a mis-route, or a delay |
| 5 | How long can a lead wait for a reply from a prospect before it is worth routing anyway? | It decides `R5` |
| 6 | Who contacts the prospect for a held lead, and from which tool? | `R4` and the review minutes in the cost section |
| 7 | Is `payload_id` generated by the form, or by marketing automation, and can the same value ever be reused for a different person? | `F9`: it decides whether `payload_id` can stay the duplicate key |
| 8 | What should happen to a sign-up from a country outside the 12: hold it, or route it to `Lead Queue Unrouted`? | The queue exists but nothing reaches it (`F11`) |
| 9 | Does the manual process include re-check or bounce time that the `10 hours per week` omits? | The premise understates the `As-Is` cost if it does, as noted in the gap analysis |

---

## 🧱 What I Would Challenge in This Design

| # | Challenge | Why it matters | What I would change |
|:---|:---|:---|:---|
| 1 | One author wrote the payloads, the rules and the expected outcomes | Every test passes by construction (see validation section). The build is documented, not independently confirmed | Get a second person to write 20 records blind and run them through the map |
| 2 | The lower-bound convention stores `51` for the band `51-200` | The stored number looks like data and is a convention (`F7`) | Store the band as text next to the tier, and drop `NumberOfEmployees` from any report |
| 3 | The gate reports only the first hold | A record with two defects needs two rounds, and a changed threshold masks the original reason (`F2`) | Collect every failing step and report all of them, even though the decision stays `HOLD` |
| 4 | Held records live outside `Salesforce` with no list, no age and no owner | The dashboard is blind to 73.3% of the batch (`F4`) and a lead can wait indefinitely | Give the exception reviewer a place to work from before the build is used for anything real |
| 5 | A hold on a billing or size defect delays routing that the defect cannot affect | 5 of 11 holds (`F5`) | Decide whether to route with a flag, knowing that it relaxes the gate |
| 6 | Seven currency tokens for twelve countries | 4 of 12 countries cannot bill in their own currency (`F8`) | Extend the vocabulary or make the `USD` default an explicit policy |
| 7 | Tier boundaries and form bands are two copies of one definition | A change to one holds every lead in the other's band (`F6`) | Keep a single reference table that both read |
| 8 | Routing on manual entry is opt-in | A lead entered by hand without ticking `Assign using active assignment rule` stays with its creator (documented in `docs/VALIDATION_TEST_MATRIX.md`) | Check whether a load path or page layout can apply the rule by default. I did not test this |
| 9 | Email is not validated | The backstop matrix names malformed email as caught by no rule | Add a format rule at the form. Do not add it to the gate without testing |
| 10 | The alias tables cover 12 countries and one lead source | Anything else is held (`TR-UNMAPPED`), which is deliberate but means growth equals more holds | Review the `TR-UNMAPPED` list monthly and extend the tables under governance |

---

## 🔎 What Was Not Verified

| Item | State |
|:---|:---|
| Real hold rate, real defect mix, real review time | Not available. Every rate in this document is authored |
| Time a held lead waits for the source to reply | Not measurable. The payload carries no timestamps |
| Native currency of each seed country (`F8`) | General ISO 4217 knowledge. Not checked against a source during this work |
| Threshold sensitivity (`F6`) | Computed on the documented rules with a scratch re-implementation. The formula in the org was not edited |
| Effect of relaxing `VR01` to `VR03` (`F5`, `R5`) | Not tested |
| Whether the Mexico and `North America` divergence appears in the test matrix (`F10`) | I did not find it. A search under another name may have missed it |
| `Salesforce` Developer Edition expiry | The inactivity period was not confirmed from an official source. The screenshots in `assets/` are the permanent evidence if the org is removed |
| Any claim about web form capabilities (`R3`) | A proposal. No form was built or inspected |

**Left out on purpose.** Hourly cost or any currency conversion of the saved hours, because there is no rate in the data. A ranking of the four duplicate definitions, because two pairs are not enough. Any estimate of how many sign-ups per week the company receives, because the only source is the `10 hours per week` premise and the minutes per lead that I would have to assume.

---

*Document control: written 12/11/2026 for `Dgs-analytics` (D.G.S). Figures recomputed from `payloads/web_form_payload_sample.json` and the committed documents named above.*
