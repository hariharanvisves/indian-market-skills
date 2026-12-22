---
name: itr-filing-schedules
description: Choosing the Indian ITR form (ITR-1/2/3/4) and getting its schedules right — Schedule CG, 112A, OS, VI-A, FSI, TR, FA, CYLA/BFLA/CFL, AMT/AMTC, AL, TI/TTI — with cross-schedule reconciliation identities, foreign tax credit (Rule 128/Rule 76, Form 67/Form 44, Rule 115 FX rate), TDS credit from 26AS versus AIS and Form 16A, advance tax, §234B/§234C interest, §288A/§288B rounding, due dates, and ITR JSON emit pitfalls. Use when building or reviewing ITR preparation, form-suggestion or JSON-export code, deciding between ITR-1, ITR-2 and ITR-3, rounding tax payable, merging Form 26AS and AIS, reconciling AIS/26AS/portal figures, or when one loss or credit appears in several schedules and must agree, even if the user never says "schedule".
license: MIT
compatibility: Applies to resident-individual returns on the Indian e-filing portal. Form, schedule and rule facts verified 2026-11-11 for AY 2026-27 and tax year 2026-27; sections 4, 7, 8 and 12 on 2026-12-22. Not tax advice; rates and thresholds are deliberately left to the capital-gains skill and the statute.
metadata:
  author: hariharanvisves
  version: "1.5"
  verified: "2026-11-11"
  jurisdiction: India
---

# ITR Filing Schedules

Defect classes in ITR preparation code that produce a plausible return and are
found only by checking identities between schedules. Rates, thresholds,
holding periods and set-off rules live in [indian-capital-gains-tax](../indian-capital-gains-tax/SKILL.md); charges in
[indian-equity-charges](../indian-equity-charges/SKILL.md). This skill covers
**structure**: which form, which schedule, what must agree. Each section gives
the rule, why it matters, and a **Detector** to run against code.

## Core rules

1. **Derive the form from facts**, not last year's form: any STCG, foreign asset, carried loss or business income rules out ITR-1 ([section 1](#1-pick-the-form-from-the-facts-not-from-the-users-last-year)).
2. **Every figure has one owning schedule**; CYLA, BFLA, CFL, TI and TTI read CG and OS outputs ([section 2](#2-schedule-map)).
3. **Assert cross-schedule identities** on the final emitted document, not the builder ([section 3](#3-cross-schedule-reconciliation-identities)).
4. **Set-off order is CYLA, then BFLA, then CFL**; a long-term loss never nets against short-term gain ([section 4](#4-capital-gains-ordering-inside-the-schedules)).
5. **FX rate is the SBI TT buying rate** at the last day of the month before the event (the cost-side reading is unsettled: [foreign-equity-for-residents section 4](../foreign-equity-for-residents/SKILL.md#4-currency-conversion-sbi-tt-buying-rate-month-before)); foreign tax credit is the lowest of foreign tax, the treaty limit and Indian tax, per country and source. **Form 67 becomes Form 44** from tax year 2026-27 ([section 5](#5-foreign-income-and-tax-credit)).
6. **§288A/§288B rounding:** drop the paise first, then round to the nearest ₹10, only at total income and final tax ([section 6](#6-rounding-288a-and-288b-are-the-same-rule)).
7. **Form 26AS sets the TDS credit.** Count only its own-credit parts, reconcile every other source per deductor and section, and never drop or add a row because amounts match ([section 7](#7-tds-credit-form-26as-sets-it-other-sources-only-check-it)).
8. **§234C:** a shortfall from income arising after an instalment date is excused if the tax is paid in the remaining instalments, or by 31 March. **§234B** is a separate charge when advance tax is under 90% of assessed tax ([section 8](#8-advance-tax-interest-and-challans)).
9. **Convert units once, at the emitter**; a missing value is a validation error, never `0` ([section 9](#9-json-emit-boundary-units-and-schema-per-year)).
10. **JSON keys keep 1961 literals** whatever the year; translate section numbers only in labels ([law version](#law-version-caveat-read-first)).
11. **Chapter VI-A deductions stop at slab-rate income**, and the age and disability reliefs need a resident ([section 12](#12-deductions-age-and-agricultural-income-in-the-tax-computation)).

## Law-version caveat: read first

The Income-tax Act 2025 is in force from 1 April 2026 with renumbered sections;
the CBDT ITR JSON schema **keeps the 1961 literals in field names and
enumerations** (regime code, relief-section codes, special-rate section codes)
regardless of year. Translate section numbers only in human-facing labels, never
in JSON keys. Never translate by memory; verify against the CBDT concordance
utility and the schema for the year. The full 1961-to-2025 table (§111A to §196,
§288A/§288B to §516, Rule 128 to Rule 76, and the rest) is in
[references/section-concordance.md](references/section-concordance.md); read it
when labelling a section.

Years: **AY 2026-27** is the return for FY 2025-26 (1961 Act); **tax year
2026-27** is FY 2026-27 (2025 Act). A financial year (FY) runs 1 April–31 March.
Rule 76 and Form 44 apply from tax year 2026-27; returns for AY 2026-27 and
earlier still use Rule 128 and Form 67.

## 1. Pick the form from the facts, not from the user's last year

**Rule.** Derive the form from income and asset facts, and surface the blocker
that forced it.

| Fact | Consequence |
|---|---|
| Business or profession income, including F&O (non-speculative) or intraday (speculative) business income | ITR-3 (or ITR-4 only if the presumptive scheme applies and nothing else blocks it) |
| Any STCG, any capital gain other than §112A, or §112A LTCG above ₹1,25,000 | Not ITR-1 or ITR-4; ITR-2 at minimum |
| §112A LTCG of ₹1,25,000 or less, and no other capital gain | ITR-1/ITR-4 still allowed (a form limit, kept separate from the exemption constant) |
| Foreign asset, foreign income, or signing authority abroad | ITR-2 or ITR-3 (Schedule FA/FSI/TR); never ITR-1 |
| Brought-forward loss, or a loss to carry forward | Not ITR-1 or ITR-4 |
| Director in a company, or unlisted equity held at any time in the year | Not ITR-1 or ITR-4 |
| Salary, up to two house properties, interest only, within ITR-1 limits | ITR-1 |

ITR-1/ITR-4 total-income ceiling is 50 lakh, excluding §112A LTCG within the
form's ₹1,25,000 limit (AY 2026-27 portal instructions); eligibility should be evaluated at **record**
level (an eligible-looking filer holding one foreign lot or one carried loss is
not eligible). Surface prerequisites (Form 67, or Form 44 from tax year 2026-27, for an FTC claim) too. F&O and
intraday income, ITR-3 and tax audit: [fno-tax-and-charges](../fno-tax-and-charges/SKILL.md).

**Why.** A form lacking a schedule drops data silently or gets the return treated
as defective.

**Detector.** List every input the form-suggestion function branches on; each
row above must be one. Fixtures with only (a) one foreign holding, (b) one carried
loss, (c) F&O turnover, (d) a ₹1 STCG must each reject ITR-1 and name the
reason; (e) only a small §112A LTCG must not.

## 2. Schedule map

**Rule.** Every figure has one owning schedule; others read it.

- CG: gains by asset class, cost, sale, exemptions. Feeds CYLA, BFLA, TI.
- 112A: lot- or total-level detail of the specially taxed listed-equity gain. Feeds CG.
- OS: interest, dividend, winnings. Feeds TI.
- VI-A: deductions, an input to total income.
- FSI / TR: income outside India and tax paid there / relief claimed. TR feeds tax payable.
- FA: foreign assets, disclosure only.
- CYLA / BFLA / CFL: current-year set-off / brought-forward set-off / carry-forward.
- AMT / AMTC: alternate minimum tax and its credit.
- AL: assets and liabilities, required when total income exceeds 1 crore
  (AY 2026-27 ITR-2 utility; raised from 50 lakh).
- TI / TTI: total income / total tax and refund.

Schedule CG and the portal's capital-gains tables must be built from the **same
netted records** as the tax engine (after exemptions, deemed gains, transfer
expenses and substituted cost); two code paths drift. Chapter VI-A (Part C)
deduction keys must reach the engine with their caps. A pass-through map that
silently drops an unknown key loses the deduction, so reject unknown keys instead.

**Why.** A figure computed in two schedules by two code paths drifts, and the
portal either rejects the mismatch or accepts it.

**Detector.** For each emitted field, grep where it is assigned; more than one
site outside the owner is a defect. Confirm `cyla|bfla|cfl|ti|tti` functions take
CG/OS outputs as arguments rather than re-reading raw transactions.

## 3. Cross-schedule reconciliation identities

**Rule.** The same loss or credit appears in 2–3 schedules; assert they agree,
at the emit boundary, in the final document.

Identities to assert (all on emitted values, in one unit):

1. Sum of CG line gains by bucket == the bucket totals CYLA starts from.
2. CYLA + BFLA set-off + CFL carry-forward == loss available, meaning the
   current-year loss plus the brought-forward loss (none created or destroyed;
   leave out a brought-forward loss past its 8-year window); CFL == loss
   unabsorbed after CYLA and BFLA.
3. Total of §112A-schedule rows == the corresponding CG line.
4. For **each country**, TR tax paid and TR relief == the FSI totals, and FSI relief ==
   the lower of its foreign-tax and Indian-tax columns (ITR-2 validation rules 442, 454, 455).
5. TI == sum of heads after set-off, less Chapter VI-A deductions.
6. TTI tax payable == tax on TI + surcharge + cess − relief/credit − TDS − TCS
   − advance tax − self-assessment tax, with refund = −(that) when negative.
7. TDS total in TTI == sum of the own-credit parts of Form 26AS (section 7).
8. Portal CG quarterly-accrual table row totals equal the matching BFLA items,
   including §112A gains covered by the exemption.
9. Foreign dividend appears in OS and the **same rupee amount** in FSI.

Items 8 and 9 and the measured double-count of brought-forward losses are in
[references/portal-notes.md](references/portal-notes.md); read it when matching
the portal's quarterly table. Add the identity test in the same change as any new
schedule.

```python
def reconcile(doc):
    bad = []
    cg = doc["CG"]
    available = cg["loss_current"] + cg["loss_brought_forward"]
    if doc["CYLA"]["setoff"] + doc["BFLA"]["setoff"] + doc["CFL"]["carry"] != available:
        bad.append("loss created or destroyed across CYLA/BFLA/CFL")
    fsi = sum(r["allowed_credit"] for r in doc["FSI"]["countries"])
    if doc["TR"]["claimed"] != fsi:
        bad.append("TR credit != sum of FSI allowed credit")
    return bad
```

**Why.** Each schedule can be individually correct and the document wrong. A
loss counted in both CYLA and CFL, or a credit in both FSI and TR, only
shows when you add across.

**Detector.** Run `reconcile(doc)` over every golden fixture and over the final
emitted JSON. Prove it fires by perturbing one schedule by one unit. Include a
fixture with a brought-forward loss: current-year loss 100 (CYLA 60), brought-forward
loss 50 (BFLA 20), CFL 70 reconciles; comparing against the current-year loss alone
fails that valid document.

## 4. Capital-gains ordering inside the schedules

**Rule.** The set-off order, the long-/short-term asymmetry and the annual §112A
exemption are owned by [indian-capital-gains-tax](../indian-capital-gains-tax/SKILL.md) (its "Correct computation order"). In
schedule terms: CYLA first, then BFLA, then CFL. Never net a long-term loss
against short-term gain.

**Losses under other heads.** Net each head first (§108; §70), then set a loss-making
head against the others (§109; §71):

| Loss | Other heads in the same year |
|---|---|
| House property, old regime | any head, capital gains included, up to ₹2,00,000; the rest is carried forward 8 years against house property only (§110) |
| House property, new regime | none, and the unused loss lapses (§202(2)(b)(ii), §202(3); ITR-2 validation rules 264, 265) |
| Business | any head except salary; speculative losses and year limits are in [fno-tax-and-charges section 5](../fno-tax-and-charges/SKILL.md#5-loss-set-off-and-carry-forward) |
| Capital gains | none |

These steps are fixed. A lowest-tax search may vary only what the Act leaves open, such as
which gain absorbs a loss. A brought-forward business loss is used before unabsorbed
depreciation (§112(3)).

**Why.** The wrong order lowers tax in the draft and is reversed on assessment.

Defects seen in practice when the schedule writer needs the classifier, the
rebate or the surcharge cap (one shared residency predicate, one implementation
of each classification rule, both realised and unrealised holding-period paths
changed together): [references/classification-defects.md](references/classification-defects.md).
Read it before wiring those into Schedule CG.

**Detector.** Grep set-off code for any path where an `ltcl`/long-term loss
variable is subtracted from a short-term bucket. Fixture: STCG = 100, LTCL = 50,
LTCG = 0; expect STCG unchanged and 50 carried forward.

## 5. Foreign income and tax credit

**Rule.**

- Capital-gain conversion (**Rule 115**; Rule 206 of the 2026 Rules) uses the SBI
  telegraphic-transfer buying rate on the last day of the month **preceding** the
  month of transfer; tax-credit conversion (**Rule 128(5)**; Rule 76(7)) uses the
  same rate on the last day of the month preceding the month the foreign **tax was
  paid or deducted**. Keep the rate table per financial year with a source; a stale
  table silently mis-converts. For capital gains the month-before-transfer rate is
  settled for the sale side only; whether cost converts at the purchase-side rate is
  unsettled, per [foreign-equity-for-residents](../foreign-equity-for-residents/SKILL.md#4-currency-conversion-sbi-tt-buying-rate-month-before).
- **Form 67** (Form 44 from tax year 2026-27; Rule 76(12); Rule 128(9)) must be filed within 12 months
  after the end of the financial year of the income, with the return itself filed
  under §139(1) or §139(4); for an updated return, by the date that return is filed.
  Filing it before the return is safe practice, not a legal precondition; never
  filing it is the usual failure.
- A US broker's **Form 1042-S** and similar withholding statements are the
  evidence for the tax paid; match the withheld amount, not the gross.
- In FSI, relief = min(foreign tax paid, foreign tax the treaty allows, Indian tax on that
  income), worked out **separately for each source of income in each country** and then
  added (Rule 128(5); Rule 76(7)). An untaxed country's spare limit never raises another's.
- **Compute the Indian-tax column; never copy the foreign tax into it.** Left at 0 it
  **silently zeroes the credit with no validation error**. Run loss set-off first, because
  income a loss has absorbed bears no Indian tax (derived from "tax payable under the Act
  on such income"). The rule names neither a marginal nor an average rate; for non-treaty
  countries §160(3)(c) uses the average Indian rate (Indian tax divided by total income).
- Part B-TTI's foreign-asset question defaults to No even with Schedule FA filled;
  a false No is a black-money-law exposure. Warn loudly.
- What goes into Schedule FA, RSU and US-stock cost, LRS/TCS:
  [foreign-equity-for-residents](../foreign-equity-for-residents/SKILL.md).

**Why.** A different rate moves income and credit; a missing Form 67/44 voids the claim.

**Detector.** Grep the converter for how it picks a rate (a hardcoded
`usdInr`, today's rate, or the transaction date's rate are three different
defects). Check that the emit path warns on a TR claim with no Form 67/44
acknowledgement recorded and tracks its due date. Verify the cap with a fixture
where foreign tax exceeds Indian tax.

## 6. Rounding: §288A and §288B are the same rule

**Rule.** §288A (total income) and §288B (amount payable, refund) have the same text, and
the 2025 Act merges them into §516: **ignore the paise** (truncate toward zero to
the rupee), then round to the nearest ten, a last digit of 5 or more going up.
Neither rounds 50 paise up first: ₹1,234.60 is ₹1,230, while a round-to-rupee
first step gives ₹1,240. One shared helper is correct; a tax-side helper that
rounds the paise is non-statutory. Apply statutory rounding at
total income and final tax **only**, never in intermediate schedules; marginal
relief, surcharge and rebate must use the same rounded base as the tax they
adjust (a sub-ten drift appears at the rebate cliff otherwise).

```python
from decimal import Decimal, ROUND_DOWN

def round_288(amount):
    rupees = int(Decimal(str(amount)).to_integral_value(ROUND_DOWN))  # paise dropped toward zero
    tens, last = divmod(abs(rupees), 10)
    tens += last >= 5
    return (tens * 10) if rupees >= 0 else -(tens * 10)

round_288("1234.60")   # 1230: 1234 -> last digit 4 rounds down
round(1234.60)         # 1235 first, then to ten gives 1240: the wrong order
```

`Math.round` rounds halves toward +infinity, so signed pairs may not net to zero;
derive totals (gain = consideration - cost) from rounded parts.

**Why.** A ten-rupee drift in TI or tax payable is a portal mismatch or a wrong
demand, and it hides in every fixture that does not land on a boundary.

**Detector.** Grep `Math.round|toFixed|round(` in tax paths; each hit must sit at
the final TI or TTI step. Confirm one helper serves both and has tests for
positive, negative, last-digit-5 and x4.50-paise inputs (negative rounding and the
paise case are commonly untested).

## 7. TDS credit: Form 26AS sets it, other sources only check it

**Rule.** The credit claimed in a return is "restricted/provided to the amount as
reflected in your Form 26 AS" ([e-filing FAQ](https://www.incometax.gov.in/iec/foportal/help/e-filing-manage-tax-credit-mismatch-faq), Q4).

- **Count only the parts that hold the taxpayer's own credit** (part titles from the
  [TRACES FAQ](https://traces61contents.tdscpc.gov.in/en/faq-taxpayer-26AS-general.html), Q10):

| From AY 2023-24 | Before | Holds | Own credit |
|---|---|---|---|
| I | A | TDS | yes |
| IV | A2 | TDS under §194IA/IB/M/S, for the seller, landlord or payee | yes |
| VI | B | TCS | yes |
| II | A1 | 15G/15H payments | flag any non-zero tax |
| III, V | none | transactions under provisos to §194B/R/S/BA | no, show for review |
| VIII, IX | F | tax the taxpayer deducted or paid as buyer, tenant or payer | **no** |
| VII, X | D, G | refunds, deductor defaults | no |

- **Form 16/16A, AIS and the prefill are evidence for the same credits, never more
  credit.** Compare totals per deductor and section. Form 16A is quarterly, so four
  certificates and one deductor's yearly total in 26AS are one credit. An AIS value can be
  a yearly total with no date, so a match on date and amount misses it (observed).
- **Identify the deductor by TAN, else PAN, else normalised name.** Part IV rows carry the
  deductor's PAN, not a TAN ([TRACES tutorial](https://traces61contents.tdscpc.gov.in/docs/E-Tutorial%20Form%2026AS-Annual%20Tax%20Statement.pdf), p. 17),
  so a missing TAN does not make a row a duplicate. Map 1961 and 2025 section numbers
  to one form before comparing.
- **Never remove a 26AS row because its amount repeats.** Equal quarterly interest or rent
  is normal. Do skip each deductor's summary line, which repeats the total of its rows.
- **Certificate TDS missing from 26AS:** leave it out of the credit, flag it, and ask the
  deductor to correct the TDS statement. Still report the gross income: §396 treats tax
  deducted as income received.
- **No 26AS yet:** an estimate takes one document per deductor. Check an unidentified row
  against every other document, lower-ranked ones too, and flag it instead of adding it: an
  AIS salary row and a Form 16 with an unreadable employer name were both counted (observed).

AIS is a broader record (it carries items with no TDS) and informs income reporting. Never
overwrite broker capital-gains figures with it: see
[indian-broker-statement-formats](../indian-broker-statement-formats/SKILL.md) section 17.

```python
OWN_CREDIT = {"I", "IV", "VI", "A", "A2", "B"}        # VIII, IX, F: tax deducted from others
norm = lambda name: " ".join((name or "").lower().split())

def tax_credit(as26, evidence):   # detail rows: tan, pan, name, section, tax; as26 adds part
    own = [r for r in as26 if r["part"] in OWN_CREDIT]
    totals = {}
    for e in evidence:                                # Form 16/16A, AIS, prefill
        who = e.get("tan") or e.get("pan") or norm(e.get("name"))
        key = (e["source"], who, e["section"])
        totals[key] = totals.get(key, 0) + e["tax"]
    flags = []
    for (source, who, section), total in totals.items():
        booked = sum(r["tax"] for r in own if who and r["section"] == section
                     and who in (r.get("tan"), r.get("pan"), norm(r.get("name"))))
        if booked != total:
            flags.append((source, who, section, total, booked))   # tell the user, add nothing
    return sum(r["tax"] for r in own), flags

# 26AS: four rows of 2,500 from one TAN; AIS: one yearly 10,000. Credit 10,000, no flag
# certificate for 5,000 from a deductor absent from 26AS: credit unchanged, one flag
```

Measured double-counts: [references/portal-notes.md](references/portal-notes.md).

**Why.** Adding a certificate or an AIS total to 26AS doubles the credit. Counting
Part VIII claims tax that belongs to the seller or landlord. Merging equal amounts loses
a real credit.

**Detector.** Look for a credit total summed over more than one source, a duplicate key
that contains the amount, and a 26AS parser that ignores the part heading. The credit
must equal the sum of the own-credit parts.

## 8. Advance tax, interest and challans

**Rule.** Cumulative targets are 15%, 45%, 75% and 100% of the year's tax by
15 June, 15 September, 15 December and 15 March (§211; §408 of the 2025 Act).
Presumptive (§44AD/§44ADA) filers pay the whole by 15 March. Anything paid by
31 March still counts as advance tax for that year (§408(3)); a deposit after it is
self-assessment tax (§140A; §266).

**§234C (§425), deferment.** Interest is on the shortfall against the **cumulative**
target. A shortfall caused by capital gains, dividends, winnings or first-year business
income is excused if the tax on that income is paid in full in the remaining
instalments, **or by 31 March** (§425(4)(b)), which covers a gain after 15 March. So the
quarterly accrual split of capital gains and dividends must be tracked and is also
entered in the portal's quarterly accrual table. The §112A exemption is annual, applied
to the year's total, not per instalment.

**§234B (§424), default.** It applies when advance tax was due (₹10,000 or more, §404; a
resident aged 60 or over without business income is exempt, §403(3)) and the amount paid
is **under 90% of assessed tax**, which is tax after TDS/TCS, reliefs and AMT credit.
Interest is simple, 1% for every month or part of a month from **1 April after the year**,
on the shortfall from 100%, not from 90%. When self-assessment tax is paid, interest runs
on the full shortfall to that date and only on what is still unpaid after it (§424(4)).

**§234A (§423), late filing.** It is charged on tax net of advance tax, TDS/TCS,
§89/§90/§91 relief and MAT/AMT credit. The statutory list does not name self-assessment
tax, but CBDT Circular 2/2015, which §536(2)(j) of the 2025 Act continues (following CIT
v. Prannoy Roy, 309 ITR 231 (SC)) says no §234A interest is charged on self-assessment tax
paid before the due date: net self-assessment tax paid on or before the due date, not tax
paid after it.

**Order of a self-assessment payment.** A payment that falls short of tax, interest and
fee covers the fee first, then the interest, then the tax (§266(3)). Paying the tax figure
alone leaves tax unpaid.

Challan matching:
[indian-broker-statement-formats section 21](../indian-broker-statement-formats/SKILL.md#21-form-26as-ais-and-challan-rows).

**Why.** One wrong rule here shows interest not owed, or omits interest that is.

**Detector.** Fixture with all gains in the last quarter: earlier instalments must show
no shortfall, including a gain on 20 March whose tax is paid by 31 March. Advance tax at
89% and at 90% of assessed tax must differ. Code with §234C but no §234B is incomplete.

## 9. JSON emit boundary: units and schema per year

**Rule.** The portal schema wants rupees as integers in most fields. If the
engine is paise-integer internally, convert exactly once, at the emitter, and
test the **emitted document**, not the builder.

- Check unit at the boundary: a 100x error passes every builder-level test.
- The schema, enumerations and required fields change every year (AY, then tax
  year); pin the schema version in the emitter and fail loudly on an unknown year.
- Do not default a missing field to 0 on emit; a missing value must be a
  validation error, since a zero reads as a statement.
- Assert each new section against a committed, value-free shape fixture taken
  from a portal-accepted JSON (shapes only, never values).
- Portal quirks (prefill supersedes an earlier AIS PDF, unpaid tax payable yields
  a demand, Schedule 112A has two modes) and the measured 100x defect:
  [references/portal-notes.md](references/portal-notes.md).

**Why.** Unit and default-zero errors survive every builder test and reach the
filed return.

**Detector.** Pick one emitted field (a TDS total), derive it independently in
rupees from the raw 26AS rows, and compare. Grep the emitter for `/ 100` and
`* 100`; more than one conversion site on a path is a double conversion.

## 10. Staleness of the rule data itself

**Rule.** Every rate, threshold and slab carries an as-of date and source.

**Why.** Limits move with each Finance Act and form release; an undated constant
cannot be re-verified and silently applies to the wrong year.

**Detector.** List constants lacking an adjacent date or source.

## 11. Filing window: due date, belated and revised returns

**Rule.** The due date (§263(1)(c); §139(1) in 1961 numbering) depends on the assessee.
The Act as passed (Gazette, Act No. 30 of 2025,
https://egazette.gov.in/WriteReadData/2025/265620.pdf) has 31 July, 31 October and
30 November. The 31 August row for non-audit business cases comes from the Finance Act 2026
(Act No. 4 of 2026, s.66(a), https://egazette.gov.in/WriteReadData/2026/271439.pdf), which substitutes the §263(1)(c) table.

| Assessee | Due date |
|---|---|
| Others (salary, capital gains, no business head) | 31 July |
| Business or profession, no audit (ITR-3/ITR-4; partners of non-audited firms) | 31 August |
| Audit case | 31 October |
| Transfer-pricing report case | 30 November |

The clock keys on whether the return has a **business head** (presumptive, books, or
F&O, even at a loss), not on the form alone. Late fee, §234A interest and the
`ItrFilingDueDate` field all read it. Check CBDT extensions before fixing a date;
CBDT Circular 07/2026 (28 Sep 2026) moved the AY 2026-27 return due date for the 31 October (audit) row to 21 Nov 2026 and the §44AB audit-report date to 21 Oct 2026 (https://www.incometax.gov.in/iec/foportal/sites/default/files/2026-09/Circular-7-2026.pdf).

A belated return (§263(4); §139(4)) cannot select the old regime and carries no
capital or business loss forward; a revised return has a 12-month window and a fee after 9 months. The
regime rules, fee amounts and the fail-closed filing-section rule are in
[references/filing-window.md](references/filing-window.md); read it when emitting a
late or revised return.

**Why.** A wrong clock mis-states late fee and interest, and a belated return
silently forfeits the old regime and the loss carry-forward.

**Detector.** Fixture: ITR-3 with F&O loss only and no audit is a 31 August case.

## 12. Deductions, age and agricultural income in the tax computation

**Rule.**

- **Deductions stop at slab-rate income.** Part B-TI allows the lower of the Schedule VI-A
  total and gross total income less special-rate income
  ([ITR-2 validation rules, AY 2026-27](https://www.incometax.gov.in/iec/foportal/sites/default/files/2026-05/CBDT__e-Filing_ITR%202_Validation%20Rules_AY%202026-27_V1.0.pdf), rule 509).
- **Residence gates relief.** The higher old-regime slabs at 60 and 80 and §80DD, §80DDB
  and §80U (§127, §128, §154) need a resident taxpayer. For §80D (§126) the ₹50,000 limit
  needs the **insured person** to be a senior citizen, which §2(100) defines as a resident
  aged 60 or more.
- **Age is reached the day before the birthday.** A person born on 1 April turns 60 on
  31 March, so the relief starts in the year just ended (CBDT Circular 28/2016).
- **Net agricultural income above ₹5,000 raises the rate, not the income.** If total
  income also exceeds the basic exemption, slab tax = tax(total + agricultural) −
  tax(agricultural + basic exemption), under either regime (Finance Act 2026 s.2(2) for
  AY 2026-27, s.3(2) for tax year 2026-27).
- **§80G or §44AE:** read [references/deduction-notes.md](references/deduction-notes.md) first.

**Why.** Each error gives a plausible total that the portal recomputes to a different one.

**Detector.** Fixtures: slab income 1,00,000 with a §111A gain of 5,00,000 and §80C of
1,50,000 allows 1,00,000; a non-resident aged 65 gets the ordinary slabs; agricultural
income of 5,000 and of 5,001 differ; a 1 April birthday.

## Verifying an implementation

Run each Detector above as a test. The minimum fixture set:

- `reconcile(doc)` over every golden fixture and the final emitted JSON, plus one
  schedule perturbed by one unit to prove it fires.
- Form choice: fixtures (a)–(d) from section 1 reject ITR-1 and name the blocker; (e) does not.
- Set-off: STCG = 100, LTCL = 50, LTCG = 0 leaves STCG at 100 and carries 50.
- Rounding: ₹1,234.60 gives ₹1,230; add negative and last-digit-5 cases.
- TDS: quarterly certificates or an AIS yearly total for a deductor already in 26AS add nothing; two equal 26AS rows both count; a Part VIII row never counts; a certificate missing from 26AS is flagged, not claimed.
- FTC: foreign tax above Indian tax or the treaty limit is capped; one country's spare limit never lifts another's.
- Interest: all gains in the last quarter show no earlier §234C shortfall; §234B starts below 90% and a later payment reduces it.
- House-property loss: old regime stops at ₹2,00,000 and reaches capital gains; new regime sets off and carries forward nothing.
- Deductions, age and agricultural income: the section 12 fixtures.
- Filing window: due-date clock keyed on business head; belated return cannot select the old regime; unmapped filing section raises.
- Units: one emitted total re-derived in rupees from raw rows matches.

## Scope

Return structure for resident individuals on the e-filing portal. Informational
only; **not tax advice**. Rates and charges: the skills linked at the top. Also
not here: F&O and intraday business income
([fno-tax-and-charges](../fno-tax-and-charges/SKILL.md)); buybacks, bonus, splits,
demergers, dividends ([corporate-action-taxation](../corporate-action-taxation/SKILL.md));
US stocks, RSUs, LRS/TCS ([foreign-equity-for-residents](../foreign-equity-for-residents/SKILL.md)).
