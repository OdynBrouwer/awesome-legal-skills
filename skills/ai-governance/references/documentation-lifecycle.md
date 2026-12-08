# Documentation Lifecycle, Quality Analysis and Cleanup (Phases 3, 5, 7, 14, 15)

Load for classification, duplicate and staleness analysis, cleanup assessment and lifecycle governance. All outputs are recommendations. Do not merge, archive, deprecate, rename or delete anything.

## 1. Phase 3: classification of ordinary documentation

Categories: `README`, `Architecture`, `Development`, `Deployment`, `Status`, `Roadmap`, `Migration`, `ADR`, `Research`, `Notes`, `Specification`, `Changelog`, `Operations`, `Security`, `Testing`, `API`, `User Guide`, `Archive`, `Unknown`.

For each document determine: primary topic; intended audience; lifecycle state; canonical ownership; evidence quality; relationship to implementation; relationship to AI instructions; current, supporting, historical or obsolete.

Do not classify an instruction file as ordinary documentation because it is Markdown.

## 2. Phase 5: duplicate and semantic overlap

Compare: content overlap, topic overlap, semantic similarity, repeated decisions, repeated status descriptions, repeated setup instructions, conflicting versions of the same explanation.

For each duplicate cluster report: documents involved; shared topic; unique information in each; contradictions; references and dependents; proposed canonical owner; information that must be preserved; confidence band.

Possible recommendations: `KEEP_SEPARATE`, `LINK_TO_CANONICAL`, `MERGE_CANDIDATE`, `SUPERSEDED_CANDIDATE`, `ARCHIVE_CANDIDATE`, `DELETE_CANDIDATE` (see section 5 for the delete scale).

Do not use similarity as the sole reason to merge or delete. Two documents can share text yet serve different audiences or operational purposes. AI instruction files are never merged on the basis of overlap.

## 3. Phase 7: staleness

Look for: completed TODOs; resolved migration plans; deprecated technologies; abandoned initiatives; superseded architecture; obsolete setup instructions; outdated screenshots or diagrams; dead links and missing references; old assumptions contradicted by implementation.

A date alone is not proof of staleness. For each candidate give evidence and classify as: still current, partially current, stale, superseded, historical but useful, unknown.

## 4. Phase 14: cleanup candidate assessment

Output is a candidate assessment, not a cleanup operation.

### 4.1 Categories

```text
LOW_RISK_DELETE_CANDIDATE        (v1.2 name: SAFE_DELETE_CANDIDATE)
DELETE_AFTER_REFERENCE_CHECK
ARCHIVE_CANDIDATE
MERGE_CANDIDATE
SUPERSEDED_CANDIDATE
KEEP
KEEP_AS_PROTECTED_CONFIGURATION
NEEDS_OWNER_DECISION
INSUFFICIENT_EVIDENCE
HISTORICAL_ONLY
```

`LOW_RISK_DELETE_CANDIDATE` was renamed because "safe" contradicts the rule that deletion is never unconditionally safe. It means only that the checks below found little evidence of dependencies or active use. **No file is deleted, moved, archived or renamed without explicit approval.**

### 4.2 Required checks before any delete-type label

Check where available:
1. Git tracking and working-tree status
2. References from documentation and code
3. Links from README, indexes, manifests and navigation
4. References from AI instructions, skills, prompts and workflows
5. References from CI/CD, scripts, tests and tooling
6. Whether it holds unique decisions, rationale or research
7. Whether its content is preserved in a verified canonical source
8. Whether an external tool or convention requires it
9. Whether it is generated or source-controlled
10. Whether it is protected configuration
11. Whether the owner explicitly approved deletion

State any check you could not perform. With insufficient evidence use `NEEDS_OWNER_DECISION` or `INSUFFICIENT_EVIDENCE`.

### 4.3 Protected files

AI instructions, skills, prompts, agent rules and tool configuration default to `KEEP_AS_PROTECTED_CONFIGURATION`, including untracked ones. They may be flagged for review but never labeled a delete candidate without explicit owner approval and a documented reason.

### 4.4 Confidence for a deletion assessment

Give a separate confidence band and rationale. A high band means the evidence supports the assessment; it does not authorize deletion.

| File | Candidate | Confidence | Evidence | Approval required |
|---|---|---|---|---|
| `OLD-STATUS.md` | DELETE_AFTER_REFERENCE_CHECK | HIGH | Fully superseded; no inbound links found | Yes |
| `.github/copilot-instructions.md` | KEEP_AS_PROTECTED_CONFIGURATION | n/a | AI instruction file | Explicit approval for any change |

### 4.5 No destructive defaults

Never delete, archive, rename or move files during an audit. Never use broad destructive commands or bulk cleanup without explicit, scoped approval.

## 5. Phase 15: lifecycle governance

### 5.1 States (ordinary documentation only)

- **Draft:** work in progress; not authoritative.
- **Active:** current and authoritative for its assigned topic.
- **Supporting:** useful but not the canonical owner.
- **Deprecated:** no longer authoritative; kept with a pointer to the replacement where appropriate.
- **Archived:** historical reference only; excluded from normal current-context reading unless needed.
- **Unknown:** insufficient evidence.

AI instruction and configuration files are classified separately and protected. Do not force them into this lifecycle.

### 5.2 Ownership model (adapt to the repository)

| Topic | Canonical document |
|---|---|
| Project overview | `README.md` |
| AI context entry point | `AI_CONTEXT.md` |
| Architecture | `docs/architecture.md` |
| Development | `docs/development.md` |
| Deployment | `docs/deployment.md` |
| Status | `docs/status.md` |
| Roadmap | `docs/roadmap.md` |
| Decisions | `docs/adr/*` |
| Change history | `CHANGELOG.md` |

This is a target model, not an instruction to create all files. Adapt to existing conventions and do not create files merely to match it.

### 5.3 Creation rules

Before proposing a new Markdown file: search for an existing canonical owner; check whether the information belongs in an existing document; check whether it is a distinct domain or decision; explain why a new document is necessary; identify its owner, audience, lifecycle and sources. Prefer `UPDATE EXISTING DOCUMENTATION`.

Do not create versioned names (`STATUS_V2.md`, `STATUS_NEW.md`, `ROADMAP_FINAL.md`, `ARCHITECTURE_LATEST.md`). Version history belongs in Git history, ADRs or changelogs. This applies to ordinary documentation only. Do not rename or consolidate AI instruction files to enforce naming preferences.

### 5.4 Deprecation criteria

A document may be a deprecation candidate when: confidence is LOW; duplicate overlap is high; an implementation conflict exists; it references deprecated technology; a migration is demonstrably complete; a canonical replacement exists. These signals require review; they do not change lifecycle state automatically. (v1.1 used fixed thresholds of confidence below 50 and overlap above 80 percent; v1.3 treats these as indicators, not triggers, to avoid false precision.)
