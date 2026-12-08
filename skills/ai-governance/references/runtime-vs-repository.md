# Runtime vs Repository Reality (Rule 1, Phases 4 and 6)

Load for reality analysis and drift analysis, together with `evidence-and-confidence.md`.

## 1. Rule 1: implementation is the primary evidence for runtime reality

When documentation conflicts with verified implementation:

```text
IMPLEMENTATION WINS FOR CURRENT RUNTIME BEHAVIOR
```

Implementation evidence includes: source code and tests; active configuration; database migrations and schema definitions; infrastructure-as-code; Docker and deployment definitions; CI/CD workflows; API contracts and generated schemas; runtime observations when available and authorized.

**Limits of this rule:**
- Code does not necessarily explain why a decision was made.
- A feature flag may make code present but inactive.
- A migration file does not prove that a production database applied it.
- A deployment definition does not prove the deployed environment matches it.
- A test may describe intended behavior but may itself be stale.
- Security, legal, product or business requirements cannot automatically be inferred from code.

Distinguish implementation facts, design intent, operational state and historical rationale. Do not use "code wins" to erase valid decisions or requirements.

## 2. Three realities

| Reality | Meaning | Example evidence |
|---|---|---|
| Repository Reality | What exists in the repository | Source, migrations, configuration, tests |
| Runtime Reality | What is actually active | Live status, database version, logs, running services |
| Documented Reality | What the documentation claims | README, architecture doc, ADR |

Report deviations between the three explicitly. Never fill in missing runtime information yourself.

### 2.1 Repository Reality sub-states

For each finding choose one: `implemented`, `configured`, `tested`, `planned`, `experimental`, `deprecated`, `unknown`. ("Deployed" is a runtime claim and needs runtime evidence.)

A dependency in `package.json` does not prove it is used. A source file does not prove a feature is enabled. A migration does not prove a live database applied it.

### 2.2 Mandatory runtime status

Every runtime finding carries one status:

- `RUNTIME: VERIFIED`
- `RUNTIME: PARTIALLY VERIFIED`
- `RUNTIME: NOT INSPECTED`
- `RUNTIME: INACCESSIBLE`
- `RUNTIME: CONFLICTING EVIDENCE`

**Default is `RUNTIME: NOT INSPECTED`.** `VERIFIED` or `PARTIALLY VERIFIED` is allowed only with a runtime source, inspection date and scope.

### 2.3 Runtime inspection

Runtime inspection is a separate activity. It requires: an available and authorized runtime source; an explicit inspection scope; read-only access where possible; a record of inspection date and source; no changes to production environments. If not available or not permitted, status stays `NOT INSPECTED` or `INACCESSIBLE`.

### 2.4 Deviation table (include in STANDARD and FULL)

| Topic | Repository | Runtime | Documentation | Deviation |
|---|---|---|---|---|
| Database schema | Migration 016 present | NOT INSPECTED | README says v14 | Repository differs from documentation; runtime unknown |
| Repair Engine | Implementation present | NOT INSPECTED | Described as operational | Operational state cannot be established |
| Discovery pipeline | Code and tests present | PARTIALLY VERIFIED | Described as implemented | No deviation found |

## 3. Phase 4: repository reality scan

Inspect relevant sources where present:

```text
package.json  requirements.txt  pyproject.toml  Dockerfiles  docker-compose.yml
terraform/  .github/  src/  app/  server/  client/  tests/  migrations/  infrastructure/
```

Determine, where evidence permits: technology stack; frameworks; runtime architecture; services and modules; deployment model; integrations; database technologies; schema and migrations; authentication and authorization; API contracts; AI providers and models; vector databases; queues and event systems; observability; security controls; feature flags; test coverage and execution.

For every important finding cite the concrete implementation evidence (path, line, symbol). Do not run tests to establish "tested"; report that tests exist and what they cover, and that execution results were not observed.

## 4. Phase 6: contradiction and documentation drift

Compare documentation with implementation and with other authoritative sources.

**Technology conflict.** Docs: "uses OpenAI embeddings". Implementation: configured provider is Ollama. Report both with evidence.

**Schema conflict.** README says schema v14, migrations include 015 and 016, an implementation report says v16. Do not assume the live database is v16 unless runtime evidence confirms it.

**Feature status conflict.** Docs say OAuth is planned while code contains an implementation. Check whether it is enabled and tested. Do not call it operational without runtime evidence.

**Architecture conflict.** A design doc says a Repair Engine is planned while code shows a partial implementation. Classify the exact difference rather than reducing it to "implemented".

**For every conflict include:**
- `[FACT·...]` evidence from each source
- `[INTERPRETATION]` what the discrepancy means
- `[HYPOTHESIS]` possible cause, if useful
- affected documents and code
- impact on humans and AI agents
- recommended canonical resolution (`[RECOMMENDATION]`)
- confidence band

Generate the conflict report as a section of the response. In READ-ONLY mode do not create or modify report files.

## 5. Rules of thumb

- Absence of runtime evidence is not evidence of absence. Say `NOT INSPECTED`, not "not running".
- A passing-looking test file is not a passing test.
- When the three realities disagree, report the disagreement; do not pick a winner except where Rule 1 clearly applies to current repository behavior, and say so.
