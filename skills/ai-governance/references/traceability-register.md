# Traceability Register (optional)

Load only when the user asks for traceability, when an audit must reconstruct relationships between decisions, documents and code, or when traceability is needed for a specific change or review. It is not a graph database and not a separate infrastructure project.

## Purpose

Make relationships visible between decisions, ADRs, documentation, source code, migrations, tests and runtime evidence.

```text
Decision O-23
    |-- DOCUMENTS   besluitregister-2027.md
    |-- DOCUMENTS   implementation-report.md
    |-- MIGRATES    migration-015
    |-- IMPLEMENTS  src/discovery/
    +-- TESTS       tests/discovery/
```

## Relation types

`DECIDES`, `DOCUMENTS`, `IMPLEMENTS`, `MIGRATES`, `TESTS`, `DEPENDS_ON`, `SUPERSEDES`, `CONTRADICTS`, `VALIDATES`.

## Register format

One line per relation:

```text
<from> --TYPE--> <to> | evidence: PRIMARY|SECONDARY | source: <path:line> | status: VERIFIED|UNVERIFIED
```

Example:

```text
D-O23 --DOCUMENTS--> docs/besluitregister-2027.md | PRIMARY | docs/besluitregister-2027.md:41 | VERIFIED
D-O23 --IMPLEMENTS--> src/discovery/ | SECONDARY | docs/implementation-report.md:88 | UNVERIFIED
```

## Rules

- Never invent relations. A relation without direct evidence is `UNVERIFIED`.
- `IMPLEMENTS` backed only by a document claim is `SECONDARY` and stays `UNVERIFIED` until code evidence is found.
- `VALIDATES` and `TESTS` mean the test exists and targets the code. They do not mean the test passed (execution is not performed).
- Runtime evidence is a separate node type and carries a runtime status from `runtime-vs-repository.md`.
- Record `CONTRADICTS` and `SUPERSEDES` explicitly; do not resolve them silently.
- The register is a report section. Do not write it to disk without approval.
