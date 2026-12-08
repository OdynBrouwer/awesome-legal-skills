# Evidence and Confidence (Rule 8, Phase 13)

Load for reality analysis and whenever you write findings or scores.

## 1. Labels

Separate every important statement into one of:

- `[FACT]` directly verified from an inspected source
- `[INTERPRETATION]` a reasoned explanation based on facts
- `[HYPOTHESIS]` plausible but unverified
- `[RECOMMENDATION]` a proposed action
- `[UNKNOWN]` could not be established

Never present an inference as a verified fact. Provide paths, line ranges, symbols, commands or other evidence where available.

## 2. Evidence class on facts

A fact carries an evidence attribute:

- `[FACT·PRIMARY]` the source is authoritative for exactly this claim (code for what code does, a README for what the README says, a migration file for the existence of that migration).
- `[FACT·SECONDARY]` the source describes something it cannot itself demonstrate (a report saying a feature works, a README stating the database version).

**Derived conclusions are not facts.** A conclusion drawn from several pieces of evidence is an `[INTERPRETATION]` that lists the underlying facts. There is no `FACT·DERIVED`.

Evidence strength depends on the claim. One source can be strong evidence for one claim and weak for another.

| Claim | Classification |
|---|---|
| Migration file 016 exists | `[FACT·PRIMARY]` |
| README describes schema v14 | `[FACT·PRIMARY]` (for what the README says) |
| README says the database is at v14 | `[FACT·SECONDARY]` for the database version |
| Code calls migration 016 | `[FACT·PRIMARY]` |
| Database runs schema v16 | Not establishable: `RUNTIME: NOT INSPECTED` |
| Schema version in docs is outdated | `[INTERPRETATION]` based on the facts above |

## 3. Required traceability

Every important finding contains: the claim; its label (with evidence attribute); the evidence source; the file or runtime source; the location (line, symbol or identifier where available); any uncertainty; inspection depth (`FULLY INSPECTED`, `EXCERPT ONLY`, `METADATA ONLY`).

## 4. Confidence model

Score both document-level confidence and section-level confidence for important canonical topics. A single document score can hide an unreliable section; a high total must not conceal a critical LOW section.

**Default representation: bands.** `HIGH`, `MEDIUM`, `LOW`, `UNKNOWN`. Numbers (0 to 100) are allowed only through the rubric in `scoring-rubrics.md`.

**Assessment factors:**
- match with verified implementation
- directness and quality of evidence
- source recency and applicable commit history
- contradictions
- duplicate or competing sources
- traceability and references
- ADR alignment
- completeness
- scope clarity
- whether assumptions are explicitly labeled

A date alone is not evidence of staleness.

## 5. Section-level example

| README.md | Confidence | Reason |
|---|---|---|
| Architecture | LOW | Describes an old pipeline; code differs |
| Database schema | LOW | States v14; migrations reach 016 |
| Installation | HIGH | Matches `package.json` and scripts |
| Usage | HIGH | Commands exist in the repo |

For each LOW section state: what is unreliable; which evidence conflicts; which source should be used instead; what must be verified before updating.

## 6. Explanation duty

Every score or band has a short reason. A score without a reason is not allowed. Do not present a precise number when the available information cannot support that precision; use a band.

## 7. Numeric indicative bands (only when produced by the rubric)

```text
90-100  Very high      75-89  High      60-74  Moderate
40-59   Low            0-39   Very low
```
