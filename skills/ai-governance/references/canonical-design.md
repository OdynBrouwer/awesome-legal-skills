# Canonical Design, ADRs, Architecture and Provenance (Rules 2 to 5, Phases 8, 9, 10)

Load for STANDARD and FULL audits and whenever proposing canonical owners. Everything here is a proposal. Do not create ADR files, architecture documents or `AI_CONTEXT.md` without approval.

## 1. Principles

**One concept, one canonical owner (Rule 2).** Multiple active documents on the same topic create ambiguity. Prefer one canonical owner per topic and link from others. Do not force unrelated concepts into one oversized document; a domain may legitimately need several documents with distinct purposes.

**Historical information is isolated (Rule 3).** It may stay valuable for traceability, debugging, audits and understanding decisions, but must be classified and must not silently drive current decisions. Possible locations: `archive/`, `docs/history/`, `docs/research/`. Do not move or archive without explicit approval.

**AI context is curated, not merely minimized (Rule 4).** Context must be relevant, current, traceable, consistent, scoped, safe, and explicit about uncertainty and exclusions.

**Documentation exists to reduce ambiguity (Rule 5).** Every document needs a clear purpose, owner, lifecycle state and audience. Documentation should not exist merely because it can be generated.

## 2. Phase 8: ADR recovery

Recover undocumented decisions from: README; architecture documents; migration plans; project notes; implementation comments; commit messages (when available and authorized); issue or PR references (when available and authorized); configuration and infrastructure history.

Separate verified decisions from inferred ones. Do not label an inferred decision `Accepted` unless acceptance is supported by evidence or user confirmation. Do not create ADR files without approval.

```md
# ADR-XXX: Decision title
Status: Proposed / Accepted / Superseded / Unknown
## Context
Problem being solved.
## Decision
Chosen approach, with evidence.
## Alternatives
Known alternatives and evidence, if available.
## Consequences
Tradeoffs and benefits.
## Sources
Files, commits, issues or other evidence.
## Confidence
Band and rationale.
```

## 3. Phase 9: architecture reconstruction

Reconstruct from verified implementation and supporting evidence, not from old plans alone. Potential canonical output: `docs/architecture.md`, with where applicable:

```text
System Overview, Component Diagram, Module Boundaries, Data Flow, Services,
Integrations, API Contracts, Authentication and Authorization,
Data Stores and Migrations, Infrastructure, Deployment, Security Boundaries,
AI Systems, Operational Dependencies, Known Gaps and Unknowns
```

For every major section distinguish implemented reality from intended or planned architecture. Do not present a proposed architecture as current. Do not infer runtime state; use the runtime status labels.

## 4. Phase 10: canonical documentation design and provenance

### 4.1 Source selection

For each proposed canonical document identify which existing sources feed each section. Do not just name a target file; show lineage with exact source paths and, where possible, section headings or line ranges.

### 4.2 Provenance labels

Use qualitative labels, not percentages:

- `PRIMARY_SOURCE`
- `SUPPORTING_SOURCE`
- `DERIVED_FROM`
- `PARTIALLY_INFERRED`

Percentages such as "70% report, 20% migrations, 10% diagrams" are allowed only if the method that produced them is defined and stated. Otherwise do not use them.

### 4.3 Provenance per section

For every important proposed section record: section or topic; primary evidence source; supporting sources; implementation verification; conflicting sources; source date or commit where available; confidence band; unresolved questions.

| Canonical section | Primary source | Supporting sources | Implementation check | Confidence |
|---|---|---|---|---|
| Database schema | `migrations/` | implementation report | Verified against migrations (repository only) | HIGH |
| Deployment | `compose.yaml` | deployment notes | Partially verified | MEDIUM |

Do not fabricate provenance, dates or confidence.

### 4.4 Preserve distinct kinds of truth

Do not merge into one undifferentiated source: runtime implementation facts; architectural rationale; product requirements; operational procedures; future plans; historical research; AI agent instructions. A canonical document may link to these without replacing them.
