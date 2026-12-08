# Migration Map: v1.2 (and earlier) to v1.3

Source: `SKILL-V1.2.md` (1852 lines) in the OdynBrouwer/awesome-legal-skills repo, plus v1.0 and v1.1 for items v1.2 dropped. Every v1.2 element has one destination: **KEPT** (in SKILL.md), **MOVED** (to a reference file), **MERGED** (combined, no loss), **CHANGED** (deliberately altered, reason given), **REMOVED** (with reason). Destinations: `SKILL` = `SKILL.md`; others are files in `references/`.

## A. Structure of v1.2

| v1.2 element | Status | Destination | Note |
|---|---|---|---|
| Frontmatter (name, description, version, author) | CHANGED | SKILL | Description rewritten for triggering, includes Dutch triggers and the "not for" boundary; version 1.3 |
| Mission | MERGED | SKILL (Purpose) | Condensed; background list of what agents consume is in `discovery.md` |
| Primary Objectives (10 questions) | MERGED | SKILL (Purpose), `report-templates.md` | Questions are answered by the report sections; the objective is stated in SKILL |
| Rule 1 Implementation is primary evidence | MOVED | `runtime-vs-repository.md` §1 | Limits list kept in full |
| Rule 2 One concept, one owner | MOVED | `canonical-design.md` §1 | |
| Rule 3 Historical isolated | MOVED | `canonical-design.md` §1 | |
| Rule 4 AI context curated | MOVED | `canonical-design.md` §1, `ai-context-governance.md` | |
| Rule 5 Docs reduce ambiguity | MOVED | `canonical-design.md` §1 | |
| Rule 6 AI instructions protected | KEPT + MOVED | SKILL rule 3, `security-and-protection.md` §2 | Expanded with skill dir itself |
| Rule 7 Audit/recommend/mutate separate | KEPT | SKILL rule 1, Operating modes | |
| Rule 8 Traceable claims | KEPT + MOVED | SKILL rule 7, `evidence-and-confidence.md` | |
| Operating Modes and Safety | KEPT + MOVED | SKILL (Operating modes), `security-and-protection.md` §6 | |
| Mutation Mode approval requirements | MOVED | `security-and-protection.md` §6 | All six approval items kept |
| Scope Boundary | MOVED | `security-and-protection.md` §5 | Added: symlinks outside scope |
| Responsibilities (18 items) | MERGED | SKILL (Procedure stages) | Each responsibility maps to a stage; see §C |
| Phase 0 Scope and baseline | MOVED | `discovery.md` | |
| Phase 1 Documentation discovery | MOVED | `discovery.md` | Secrets rule added to inspection |
| Phase 2 AI instruction discovery (2.1 to 2.6) | MOVED | `discovery.md`, `security-and-protection.md` | 2.4 protection rule → security §2; 2.6 register → discovery §2.5 |
| Phase 3 Classification | MOVED | `documentation-lifecycle.md` §1 | |
| Phase 4 Repository reality scan | MOVED | `runtime-vs-repository.md` §3 | "Deployed" now requires runtime evidence |
| Phase 5 Duplicate detection | MOVED | `documentation-lifecycle.md` §2 | `DELETE_CANDIDATE` kept as recommendation |
| Phase 6 Contradiction and drift | MOVED | `runtime-vs-repository.md` §4 | All four examples kept |
| Phase 7 Staleness | MOVED | `documentation-lifecycle.md` §3 | |
| Phase 8 ADR recovery | MOVED | `canonical-design.md` §2 | ADR template kept |
| Phase 9 Architecture reconstruction | MOVED | `canonical-design.md` §3 | |
| Phase 10 Canonical design and provenance (10.1 to 10.4) | MOVED + CHANGED | `canonical-design.md` §4, `documentation-lifecycle.md` §5.2 | Percentages replaced by qualitative labels unless method defined; ownership table also in lifecycle |
| Phase 11 AI context risk (11.1 to 11.5) | MOVED | `ai-context-governance.md` §2, §3 | Four risk levels, dimensions and register kept |
| Phase 12 Context inventory, Top 10, exclusions, reading order, stop rules | MOVED | `ai-context-governance.md` §1, §4, §6, §7 | |
| Phase 13 Section-level confidence | MOVED + CHANGED | `evidence-and-confidence.md` §4 to §7, `scoring-rubrics.md` §2 | Bands by default, numeric only via rubric |
| Phase 14 Cleanup (14.1 to 14.6) | MOVED + CHANGED | `documentation-lifecycle.md` §4 | `SAFE_DELETE_CANDIDATE` renamed; see §B |
| Phase 15 Lifecycle governance | MOVED | `documentation-lifecycle.md` §5 | States, ownership, creation rules, deprecation criteria |
| Phase 16 AI_CONTEXT.md design | MOVED | `ai-context-governance.md` §8 | Structure kept |
| Phase 17 Governance reporting (22 sections) | MOVED + CHANGED | `report-templates.md` | Mapped to QUICK/STANDARD/FULL; two sections added |
| Documentation Health Score | CHANGED | `scoring-rubrics.md` §3 | Numeric score replaced by dimension bands and a defined overall rule |
| Documentation Entropy Score | CHANGED | `scoring-rubrics.md` §4 | Numeric score replaced by counts plus band |
| Success Criteria | MOVED | `evaluation.md`, SKILL (Final check) | Targets 85/25 become band goals (`scoring-rubrics.md` §5) |
| Standard Execution Workflow (Stages 1 to 9) | KEPT | SKILL (Procedure) | |
| Final Rules (creation and deletion questions) | KEPT | SKILL (Final rules) | Verbatim intent |

## B. Labels, statuses and categories

| v1.2 item | v1.3 | Status |
|---|---|---|
| `[FACT]` | `[FACT·PRIMARY]` or `[FACT·SECONDARY]` | CHANGED (attribute added) |
| `[INTERPRETATION]`, `[HYPOTHESIS]`, `[RECOMMENDATION]`, `[UNKNOWN]` | same | KEPT |
| Documentation categories (19) | same | KEPT |
| AI classifications (9 values from 2.3) | same | KEPT |
| Risk levels LOW/MEDIUM/HIGH/CRITICAL | same | KEPT |
| `AUTO_LOADED_VERIFIED`, `REFERENCED_BY_INSTRUCTIONS`, `TOOL_DISCOVERABLE`, `MANUALLY_READ`, `POTENTIALLY_AVAILABLE`, `NOT_VERIFIED` | same names | KEPT (draft spec had renamed them; restored) |
| `DO_NOT_USE_AS_AUTHORITY`, `DO_NOT_LOAD_FOR_THIS_TASK`, `DO_NOT_READ_UNLESS_AUTHORIZED`, `EXCLUDED_PENDING_REVIEW`, `HISTORICAL_ONLY` | same | KEPT (now a separate "treatment" dimension) |
| Duplicate recs: `KEEP_SEPARATE`, `LINK_TO_CANONICAL`, `MERGE_CANDIDATE`, `SUPERSEDED_CANDIDATE`, `ARCHIVE_CANDIDATE`, `DELETE_CANDIDATE` | same | KEPT |
| Cleanup: `SAFE_DELETE_CANDIDATE` | `LOW_RISK_DELETE_CANDIDATE` | CHANGED: "safe" contradicts "never unconditionally safe" |
| Cleanup: `DELETE_AFTER_REFERENCE_CHECK`, `ARCHIVE_CANDIDATE`, `MERGE_CANDIDATE`, `SUPERSEDED_CANDIDATE`, `KEEP`, `KEEP_AS_PROTECTED_CONFIGURATION`, `NEEDS_OWNER_DECISION`, `INSUFFICIENT_EVIDENCE` | same | KEPT; `HISTORICAL_ONLY` added to cleanup scale |
| Lifecycle: Draft, Active, Supporting, Deprecated, Archived, Unknown | same | KEPT |
| Confidence bands 90-100 ... 0-39 | `evidence-and-confidence.md` §7 | KEPT, only for rubric-produced numbers |
| Health bands (95-100 ... 0-39), Entropy bands (0-10 ... 76-100) | LOW/MEDIUM/HIGH bands | CHANGED, not reproducible numerically |

## C. v1.2 responsibilities to stages

| Responsibility | Stage / file |
|---|---|
| 1 Documentation discovery | Stage 2, `discovery.md` |
| 2 Documentation classification | Stage 2/4, `documentation-lifecycle.md` |
| 3 Protected AI configuration discovery | Stage 2, `discovery.md`, `security-and-protection.md` |
| 4 Repository reality analysis | Stage 3, `runtime-vs-repository.md` |
| 5 Duplicate detection | Stage 4, `documentation-lifecycle.md` |
| 6 Contradiction analysis | Stage 3/4, `runtime-vs-repository.md` |
| 7 Staleness detection | Stage 4, `documentation-lifecycle.md` |
| 8 Architecture reconstruction | Stage 6, `canonical-design.md` |
| 9 ADR recovery | Stage 4, `canonical-design.md` |
| 10 Canonical documentation design | Stage 6, `canonical-design.md` |
| 11 Canonical provenance tracking | Stage 6, `canonical-design.md` |
| 12 AI context risk assessment | Stage 5, `ai-context-governance.md` |
| 13 AI reading order design | Stage 5, `ai-context-governance.md` |
| 14 Context exclusion governance | Stage 5, `ai-context-governance.md` |
| 15 Section-level confidence | Stage 5, `evidence-and-confidence.md` |
| 16 Cleanup candidate assessment | Stage 7, `documentation-lifecycle.md` |
| 17 Lifecycle governance | Stage 7, `documentation-lifecycle.md` |
| 18 Governance reporting | Stage 8, `report-templates.md` |

## D. v1.2 report sections (Phase 17) to v1.3

| v1.2 section | v1.3 section in `report-templates.md` |
|---|---|
| 1 Executive Summary | 1 |
| 2 Audit Scope and Limitations | 2 |
| 3 Repository Reality Summary | 4 |
| 4 Documentation Inventory | 5 |
| 5 Protected AI Configuration Register | 6 |
| 6 Duplicate and Semantic Overlap | 7 |
| 7 Contradiction Analysis | 8 |
| 8 Staleness Analysis | 9 |
| 9 ADR Recovery Findings | 10 |
| 10 Canonical Documentation Proposal | 11 |
| 11 Canonical Provenance Matrix | 12 |
| 12 AI Context Risk Register | 13 |
| 13 Top 10 AI Context Sources | 14 |
| 14 Excluded and Prohibited Context | 15 |
| 15 Recommended AI Reading Order | 16 |
| 16 Section-Level Confidence | 17 |
| 17 Cleanup and Safe Deletion Candidates | 18 |
| 18 Documentation Lifecycle Assessment | 19 |
| 19 Documentation Health Score | 20 |
| 20 Documentation Entropy Score | 21 |
| 21 Prioritized Recommendations | 23 |
| 22 Approval Requests and Next Steps | 24 |
| (new) | 3 Security findings; 22 Traceability register |

## E. Items dropped by v1.2 but present in v1.0 or v1.1 (restored or decided)

| Earlier item | Decision |
|---|---|
| v1.1 "AI Agent Documentation Rules" (read `AI_CONTEXT.md` first; source priority list; never treat deprecated docs as authoritative; prefer updating canonical docs) | RESTORED in `ai-context-governance.md` §6 as source priority for project knowledge, explicitly subordinate to system/tool/user instructions |
| v1.1 "Context Budget Optimization" (5 to 10 documents; preferred entry points) | RESTORED in `ai-context-governance.md` §5 |
| v1.1 "Automatic Deprecation Rules" (confidence below 50, overlap above 80 percent) | CHANGED: kept as indicators in `documentation-lifecycle.md` §5.4; fixed thresholds removed (false precision, and "automatic" contradicts read-only) |
| v1.0 "Confidence Scoring" example scores (96, 18) | REMOVED: replaced by bands and the rubric |
| v1.0/v1.1 "Architecture Blueprint Generation" | MERGED into Phase 9 (already in v1.2) |
| v1.0 "Repository Protection Policy" objective list | MERGED into SKILL Purpose and Final rules |
| v1.0 "Canonical Documentation Structure" | MERGED into ownership model |

## F. New in v1.3 (no v1.2 equivalent)

Prompt-injection protection; secrets protection by name/path; no execution, Git read allowlist, no network; symlink scope rule; three-realities model with mandatory runtime status and deviation table; evidence class attribute on facts; optional traceability register; report levels QUICK/STANDARD/FULL; defined baseline observation (`BASELINE: NOT ESTABLISHED`); scoring rubrics; load map and size budget; evaluation framework with independent harness.

## G. Removed without replacement

None. Every removal above is replaced by a rule, band or restored item.
