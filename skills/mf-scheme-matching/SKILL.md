---
name: mf-scheme-matching
description: Rules for matching Indian mutual-fund scheme names across CAS, CAMS, KFintech, Groww and AMFI data without silently merging different funds — total-parse matching into identity, plan and option slots (Direct/Regular, Growth/IDCW), rename aliases, AMFI NAVAll.txt lookup by ISIN, folio normalisation and folio-aware FIFO grouping, and price-free cross-source dedupe. Use when importing mutual-fund transactions from more than one source, writing a scheme resolver, fuzzy or Jaccard name matcher, NAV lookup or ISIN-to-scheme map, when units of a fund double after a second import or Direct and Regular plans get merged, or when anything feeds FIFO lots or realised capital gains, even if the user only asks to "match fund names". File layouts are in indian-broker-statement-formats.
license: MIT
compatibility: Applies to AMFI, CAMS, KFintech and broker-app scheme naming conventions as of the SEBI 2021 IDCW rename.
metadata:
  author: hariharanvisves
  version: "1.3"
  jurisdiction: India
  verified: "2026-11-11"
---

# Mutual-Fund Scheme Matching

One wrong merge puts two funds into one FIFO queue: lots are consumed from the wrong fund
and realised gains are wrong, with nothing erroring. One wrong split leaves a fund visible
as "unresolved". **Every failure must fall toward unresolved, never toward a merge.**
Format facts for the source files are in
[indian-broker-statement-formats](../indian-broker-statement-formats/SKILL.md).

## Core rules

1. Parse every token into exactly one slot (identity, plan, option); a leftover token means
   unresolved. Never compare token bags (§1).
2. No similarity score, Jaccard threshold or edit distance, ever (§2).
3. An unstated option is `null`, not Growth; only a per-scheme sourced table may default it (§3).
4. Fix a failing name by adding vocabulary, never by loosening equality (§4).
5. Renames come from a sourced allow-list; AMC renames are flagged, not matched. Dividend
   to IDCW is a deliberate map (§5).
6. A dropped-AMC-prefix match needs an ordered suffix, equal plan and option, a unique hit,
   the stored name as the longer one, and no mismatching declared AMC (§6).
7. Key on ISIN where the source has one. Pick the AMFI `NAVAll.txt` row by ISIN against both
   ISIN columns, with columns read from the header (§7).
8. The cross-source dedupe key is price-free, with an absolute unit tolerance, and requires
   different sources (§8).
9. Group FIFO lots by `(fund identity, folio)` (§9).
10. After a re-import, realised gains must be unchanged to the rupee (§10).

Worked sketches are in sections 1, 7, 8 and 9.

## 1. Parse totally; do not compare token bags

**Rule.** Walk the name's tokens left to right and require that **every** token
lands in exactly one slot: `identity`, `plan` (direct | regular | not stated), or
`option` (growth | idcw payout | idcw reinvestment | bonus | not stated). A token
fitting no slot fails the whole parse, and a failed parse is unresolved: it raises,
so two failures can never compare equal. An empty identity is a failed parse too. Two
names match only if all three slots are equal, identity as an ordered exact
string.

**Why.** Every bag-of-tokens or subset approach lets a token that carries
identity vanish from the comparison, and a vanished token can only cause a false
accept. In the project this came from, six review rounds produced six distinct
silent merges, each introduced by the fix for the previous one.

**Detector.** Matching code with `Set`, `includes`, overlap ratios, "strip noise", or
"first matching word wins". Delete it.

```python
VOCAB = {"direct": ("plan", "direct"), "dir": ("plan", "direct"),
         "regular": ("plan", "regular"), "reg": ("plan", "regular"),
         "growth": ("option", "growth"), "gr": ("option", "growth"),
         "plan": ("filler", None), "option": ("filler", None)}
BOUNDARY = {"fund", "scheme"}   # identity ends here; plan and option come only after it

def parse(name):
    name = re.sub(r"\((formerly|erstwhile)[^)]*\)", "", name, flags=re.I)   # before tokenizing
    toks = re.findall(r"[a-z0-9&]+", name.lower())
    cut = max((i for i, t in enumerate(toks) if t in BOUNDARY), default=None)
    if cut is None:                          # no boundary: identity ends at the first vocabulary word
        cut = next((i for i, t in enumerate(toks) if t in VOCAB), len(toks))
        identity, tail = toks[:cut], toks[cut:]
    else:
        identity, tail = toks[:cut], toks[cut + 1:]
    slots = {"plan": None, "option": None}
    for tok in tail:
        if tok not in VOCAB:
            raise Unresolved(name)           # identity word after plan/option
        kind, val = VOCAB[tok]
        if kind == "filler":
            continue
        if slots[kind] not in (None, val):
            raise Unresolved(name)           # two plans or two options
        slots[kind] = val
    if not identity:
        raise Unresolved(name)               # vocabulary only: nothing to match on
    return tuple(identity), slots["plan"], slots["option"]
```

`parse("Example Flexi Cap Fund - Direct Growth")` equals
`parse("Example Flexi Cap Direct Plan Growth Option")`. The Regular name differs in its plan
slot, so the pair never merges. "Growth Opportunities Fund - Direct Growth" keeps `growth`
in its identity because the option is read only after the `fund` boundary
([references/name-vocabulary.md](references/name-vocabulary.md)); without a boundary,
"Growth Opportunities Direct Growth" fails closed to unresolved. Only the vocabulary,
never `==`, grows.

## 2. No fuzzy, Jaccard, edit-distance or token-subset matching

**Rule.** Do not "generalise" the resolver into a similarity score.
Equivalence between two different spellings comes only from an explicit,
sourced allow-list (section 5), never from closeness.

**Why.** "Flexi Cap" vs "Focused" differ by one word; "Direct" vs "Regular"
differ by one token and by a different expense ratio and NAV. Similarity cannot
tell a rename from a different fund.

**Detector.** A threshold constant (0.45, 0.8) in a name matcher.

## 3. `option: null` is not Growth

**Rule.** A name that never states an option has `option = null` (the "not
stated" value of section 1). Default it only
by a **per-scheme** table with a cited source, never globally. Compare null to
null; never null to growth.

**Why.** Defaulting globally merges a Growth holding into its IDCW sibling and
corrupts the lots. Likewise a name that is silent on plan must not match a
Direct name.

**Detector.** `option ?? 'growth'` anywhere outside a per-scheme table.

## 4. Widen the vocabulary, never the rule

**Rule.** When a real name fails, add what a token **means** (a new alias, a new
abbreviation) and keep the equality rule unchanged. Each addition needs an
anti-over-merge test proving two genuinely different funds stay distinct;
Direct vs Regular is the standard probe.

**Vocabulary.** Abbreviations (`DG`, `RG`, `DP`, `Dir`, `Reg`, `Gr`), custody suffixes,
whole-word plan detection, `(formerly ...)` stripping before tokenizing, repeated identical
options, and option words inside a scheme's own name are listed in
[references/name-vocabulary.md](references/name-vocabulary.md). Read it when a real name
fails to parse.

**Why.** A loosened rule applies to every name; a vocabulary entry applies only
to the token it defines.

**Detector.** A fix that edits the comparison function instead of a vocabulary table.

## 5. Renames and dividend-to-IDCW: explicit and sourced

**Rule.** Hold scheme renames as an allow-list of name groups, each with a
source. AMC renames (house name changes) are **flagged for review, never
matched**. SEBI's rename of Dividend options to IDCW (1 Apr 2021; SEBI/HO/IMD/DF3/CIR/P/2020/194, 5 Oct 2020, para 7, <https://www.sebi.gov.in/sebi_data/attachdocs/oct-2020/1601906688276.pdf>) is a vocabulary map
you add deliberately; do not let the matcher treat the two words as equal by
default.

**Why.** An unresolved old-name row is visible and recoverable. A wrong graft is
silent.

**Detector.** A resolver that returns a match for names no source says are the same
fund.

## 6. Dropped AMC prefix: last-resort suffix match, narrowly

**Rule.** RTA exports state the fund house in its own column and omit it from the
scheme name. Allow a prefix-dropped match only when all hold: the shorter name
is an **ordered suffix** of the longer; plan and option are exactly equal; the
hit is **unique** (0 = unknown, more than 1 = ambiguous; both reject); and only
the *stored* name may be the longer one. A declared AMC that does not match is
disqualifying evidence, not missing evidence.

**Why.** Each relaxed condition admits a same-suffix fund of another house, and
that merge is silent.

**Detector.** Two stored funds both satisfying the suffix test: the row must stay
unresolved.

## 7. Prefer the ISIN; pick AMFI schemes by ISIN

**Rule.** When a source carries the ISIN (CAS scheme headers do), key on it and
treat name matching as the fallback. The AMFI `NAVAll.txt` file
(`portal.amfiindia.com/spages/NAVAll.txt`; the `www.amfiindia.com` URL redirects) is
semicolon-delimited. Checked 2026-11-11, the header has 8 columns:

```
Scheme Code ; ISIN Div Payout/ ISIN Growth ; ISIN Div Reinvestment ; Scheme Name ; Plan ; Option ; Net Asset Value ; Date
```

Older copies had 6 columns, without `Plan` and `Option`. Missing ISINs are `-`;
`Plan` and `Option` are empty on matured schemes; dates are `dd-Mon-yyyy`.
Section headers (category lines, AMC name lines) and blank lines are
interleaved with data rows; skip anything that does not split into the header's
column count. Select the row by **ISIN**, matched against **both** ISIN columns;
selecting by name text re-introduces everything above. For a CAS scheme, resolve
by ISIN first, then carry the matched folio, plan and option onto the lot.
Normalise folios in one shared helper: `1234 / 56` and `1234/56` are the same
folio, and two spellings double the imported units.

**Why.** A scheme code is one plan/option, and the ISIN is the stable per-option
identifier across sources. `Option` is spelled many ways (`IDCW`, `Growth Option`,
`Payout of Income Distribution cum capital withdrawal option`), so do not match on
it. Read the column order from the file header on every download.

**Detector.** An NAV looked up by a name search returning a Regular-plan NAV for a
Direct holding.

```python
def amfi_row(lines, isin):
    if not isin or isin.strip() == "-":
        return None                           # no ISIN: never match a row whose ISIN is missing
    header = isin_cols = None
    for line in lines:
        parts = [p.strip() for p in line.split(";")]
        if re.sub(r"\s+", "", parts[0]).lower() == "schemecode":
            header = parts                    # layout comes from the header, every download
            isin_cols = [i for i, c in enumerate(parts) if re.sub(r"\s+", "", c).lower().startswith("isin")]
            if len(isin_cols) != 2:
                raise LayoutChanged(line)     # both ISIN columns, or stop
            continue
        if header is None or len(parts) != len(header):
            continue                          # category lines, AMC lines, blanks
        if isin.strip() in (parts[i] for i in isin_cols):
            return dict(zip(header, parts))   # matched by ISIN, never by name
    return None                               # unresolved, not a name-search fallback

def norm_folio(raw):
    if raw is None or not raw.strip():
        return None                           # no folio stated
    return re.sub(r"\s*/\s*", "/", raw.strip())   # "1234 / 56" == "1234/56"; "1234 56" stays distinct

lot_key = (resolved_identity, norm_folio(folio))   # section 9: FIFO queue per fund and folio
```

## 8. Cross-source dedupe: price-free, precision-tolerant, one-to-one

**Rule.** The same purchase arrives from the RTA and from the broker app. Key
the duplicate check on `asset class | resolved symbol | side | date | units`,
**without price**.

- **Price-free:** NAV differs between sources by stamp duty and rounding, units
  do not. A price-including hash can never dedupe across sources.
  Never dedupe on amount alone: a second SIP instalment has a near-identical amount.
- **Precision-tolerant:** broker apps often report units to 2 decimals and RTAs
  to 3. Compare `|a - b| <= tolerance` as an **absolute** unit bound (guard the float
  boundary as in
  [indian-market-data-pitfalls](../indian-market-data-pitfalls/SKILL.md) §8), never
  `round2(a) === round2(b)` (sources that round `x.xx5` down disagree with
  half-up rounding) and never a percentage (a percentage scales with trade size).
- **Date-tolerant:** the same transaction can differ by a few days between order
  and allotment; accept a small day tolerance, but keep it small: two genuine SIP
  instalments sit a month apart. Compare the day difference, not a month bucket: a
  bucket splits a pair either side of a month end.
- **One-to-one:** each row of one source pairs with at most one row of the other.
  Two genuine same-source repeats must not both match one other-source row.
- **Different sources only:** require the two `source` values to differ;
  identical-source rows are real repeats.
- Resolve names to the stored canonical symbol **before** the dedupe, or the key
  never matches.

**Detector.** Units of a fund double after importing a second statement.
Reconcile per fund against a holdings statement: expect a ratio of **1.000**;
exactly 2.000 is a duplicate; 1.1-1.9 usually means one source covers only part of
the position. Aggregate the statement per fund first (a fund in two folios reads as
a spurious multiple), and a switch pair is not a duplicate.

```python
def is_cross_source_dup(a, b, unit_tol, day_tol):
    return (a.source != b.source                          # same-source rows are real repeats
            and (a.asset_class, a.symbol, a.side) == (b.asset_class, b.symbol, b.side)
            and abs((a.date - b.date).days) <= day_tol    # small: SIP instalments sit a month apart
            and round(abs(a.units - b.units), 9) <= unit_tol)   # absolute bound; no price anywhere

def cross_source_dups(a_rows, b_rows, unit_tol, day_tol):
    used, dups = set(), []                                # each A row absorbs at most one B row
    for b in b_rows:
        hits = [i for i, a in enumerate(a_rows)
                if i not in used and is_cross_source_dup(a, b, unit_tol, day_tol)]
        if hits:
            i = min(hits, key=lambda i: abs((a_rows[i].date - b.date).days))
            used.add(i)
            dups.append(b)                                # drop b; its partner a stays
    return dups
```

Check with plain arithmetic: 12.34 (2dp) and 12.345 (3dp) differ by 0.005, so `unit_tol`
must cover 0.005. In binary float the raw difference is slightly above 0.005, which is why
the sketch rounds it before the `<=` (the float-boundary rule in
[indian-market-data-pitfalls](../indian-market-data-pitfalls/SKILL.md) §8). A test pair
differing by exactly `unit_tol` and one by slightly more must give opposite answers
(section 11).

**Unit dust.** Float residue (about 1e-14 units) trips a strict FIFO oversell
check, so give it a tolerance (see the float-boundary rule in
[indian-market-data-pitfalls](../indian-market-data-pitfalls/SKILL.md) §8). A
broker's 2dp units against the RTA's 3dp leave an exited fund with a residual
holding. Unit-balance checks must allow 2dp rounding per coarse row and run per
ISIN: a ledger-level check is not a holdings check.

## 9. Folio belongs in the FIFO grouping key

**Rule.** Group lots by `(fund identity, folio)`, not by fund alone, wherever
the source carries a folio. Merge folios only for display aggregates. Pair a reversal with
its original on the folio **stated in the file**, before alias resolution; what to do with an
unmatched one is in
[indian-broker-statement-formats section 22](../indian-broker-statement-formats/SKILL.md#22-commit-an-import-whole-and-never-delete-a-stored-sale).

**Why.** Two folios of one fund hold different lot ages and costs; a switch or
redemption consumes from the folio it was placed in. Pooling them changes which
lots are sold, so changes the realised gain and the holding period. A folio filled in by
alias resolution can pair a redemption in one folio with a purchase in another (observed).

**Detector.** A fund with two folios whose realised STCG/LTCG split disagrees with
the RTA's own statement.

## 10. Re-import gate: realised gains unchanged to the rupee

**Rule.** After importing a second statement covering history already held,
recompute the realised capital gains for the financial year. They must be
**identical to the rupee** to the figure before the import. Any change means a
duplicate slipped past the key or a lot was mis-grouped.

**Why.** Duplicate or merged rows do not crash; they alter FIFO consumption and
the tax figure. This is the one end-to-end check that sees both defects.

**Detector.** Total units rise while cash flow is unchanged. Run the gate on real
files before declaring an importer done; unit tests pin the key, not the
outcome.

## 11. Verifying an implementation

- **Anti-over-merge cases per slot:** Direct vs Regular; Growth vs IDCW
  Payout vs IDCW Reinvestment; "X Fund" vs "X Focused Fund"; a name with the
  AMC prefix dropped that fits two stored funds.
- **A discriminating dedupe fixture:** two records at 2dp vs 3dp units that
  differ by exactly the tolerance and by slightly more; a fixture with equal
  inputs cannot fail an inequality.
- **Mutation-check the guard:** weaken the matcher to a subset test and watch
  the anti-over-merge test fail, then restore.
- **Unresolved is a reported outcome:** return the list of unresolved names to
  the user; a silent skip is the same defect as a wrong merge.
- **Run the re-import gate on real files** (section 10) before calling an
  importer done.

## Scope

Scheme identity, NAV lookup, cross-source dedupe and FIFO grouping for Indian
mutual funds. Source file layouts are in
[indian-broker-statement-formats](../indian-broker-statement-formats/SKILL.md);
tax on the realised gains is in
[indian-capital-gains-tax](../indian-capital-gains-tax/SKILL.md).

Naming conventions differ by AMC and change at SEBI re-categorisations. Use
synthetic names in tests, for example "Example Flexi Cap Fund - Direct Growth".
