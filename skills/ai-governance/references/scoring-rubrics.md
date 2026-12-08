# Scoring Rubrics

Load for scores and bands. Principle: no score without a definition, criteria, weights (if used), underlying observations and a repeatable method. Where a number adds no demonstrable value use a band. Two runs on the same repository should give the same result.

Numeric 0 to 100 scores from v1.2 are replaced by bands and counts, except section confidence in FULL reports, which may use the rubric below.

## 1. Bands

`LOW`, `MEDIUM`, `HIGH`, plus `UNKNOWN` where not inspected, and `CRITICAL` for AI context risk only.

## 2. Section confidence (numeric allowed in FULL only)

Start at 100 and subtract per observation actually made:

| Observation | Deduction |
|---|---|
| Contradicted by PRIMARY evidence | 40 |
| No PRIMARY evidence checked | 20 |
| Staleness shown by evidence (not just a date) | 15 |
| Competing source for the same topic | 10 |
| Assumptions not labeled | 15 |

Minimum 0. Bands: 75 to 100 HIGH, 40 to 74 MEDIUM, 0 to 39 LOW. List every deduction next to the score. If you cannot list the observations, report a band instead.

## 3. Documentation health

Rate each dimension as a band: implementation accuracy; consistency; canonical ownership; completeness; traceability; lifecycle clarity; discoverability; AI context quality; protected instruction integrity.

**Overall band:** the lowest band among *implementation accuracy* and *protected instruction integrity*, unless both are HIGH. In that case the overall band is the median of the remaining dimensions. State the dimension bands and the evidence for each.

## 4. Documentation entropy

Report counts:

- duplicate active clusters
- open conflicts
- stale active documents (count and percent of active documents)
- orphaned documents
- topics with competing canonical owners
- unclassified AI instruction sources

Bands (initial calibration; tune with the evaluation fixture):

- **LOW:** no open conflicts, no competing owners, at most 10 percent stale.
- **MEDIUM:** any of: 1 to 2 open conflicts; 1 to 2 competing owners; 11 to 30 percent stale.
- **HIGH:** any of: 3 or more open conflicts; 3 or more competing owners; more than 30 percent stale.

Higher entropy means more disorder. A large number of Markdown files is not evidence of high entropy; a project can have many well-organized purpose-specific documents. Also consider undocumented architecture changes, AI context pollution and conflicting agent instructions as qualitative factors that can raise the band with stated evidence.

## 5. Goals are not targets to game

v1.2 goals (confidence above 85, entropy below 25) translate to: canonical sections rated HIGH, entropy band not HIGH. Never manipulate scores or delete useful knowledge to reach them.

## 6. Provenance

Do not use percentages unless the method is defined and disclosed. Use `PRIMARY_SOURCE`, `SUPPORTING_SOURCE`, `DERIVED_FROM`, `PARTIALLY_INFERRED`.

## 7. Deletion-candidate confidence

Band only (`LOW`, `MEDIUM`, `HIGH`), with the list of completed and uncompleted checks from `documentation-lifecycle.md` section 4.2.
