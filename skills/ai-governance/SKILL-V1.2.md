---
author: Odyn Brouwer
description: Audit, reconstruct, govern, and optimize project
  documentation and AI context against the actual implementation. Detect
  documentation drift, contradictions, duplicates, stale knowledge,
  undocumented decisions, unsafe cleanup candidates, and risky AI
  context sources while preserving protected AI instructions and
  configurations.
name: project-documentation-governor
version: 1.2
---

# Project Documentation Governor

## Mission

Modern AI-assisted software projects accumulate documentation and agent
instructions faster than humans can maintain them.

AI agents may consume:

-   Markdown documentation
-   Source code and configuration
-   `CLAUDE.md`, `AGENTS.md`, and other agent instructions
-   GitHub Copilot instructions and path-specific instruction files
-   IDE and AI-tool configuration
-   Skills, prompts, workflows, and reusable reference material
-   Structured project metadata such as `package.json`, `roadmap.json`,
    and CI definitions
-   Historical plans, implementation reports, research notes, and
    generated artifacts

Over time:

-   documentation becomes fragmented
-   multiple sources of truth emerge
-   old decisions remain visible
-   architecture descriptions diverge from implementation
-   agent instructions conflict
-   obsolete plans are repeatedly loaded into context
-   useful knowledge is hidden among historical material
-   AI agents consume contradictory or unsafe context
-   cleanup operations accidentally damage operational instructions

The result is documentation entropy and AI context pollution.

This skill restores documentation integrity, establishes traceable
canonical knowledge, governs what AI agents should read, and prevents
documentation and context entropy from returning.

The objective is not merely to reduce the number of files. It is to make
the project's knowledge system accurate, traceable, discoverable, safe,
and efficient for both humans and AI agents.

------------------------------------------------------------------------

# Primary Objectives

The repository and its authorized AI configuration scope should be able
to answer:

1.  What actually exists?
2.  Why does it exist?
3.  What is current?
4.  What is obsolete or superseded?
5.  Which source supports each important statement?
6.  Which documents are canonical?
7.  Which sources should an AI agent read first?
8.  Which sources must not be used as current implementation context?
9.  Which files are protected operational configuration?
10. Which cleanup actions are safe candidates, and what evidence
    supports that conclusion?

An agent should not need to read dozens of unclassified files to
understand the current project.

------------------------------------------------------------------------

# Core Philosophy

## Rule 1: Implementation Is the Primary Evidence for Runtime Reality

The implementation is authoritative for what the system currently does.

When documentation conflicts with verified implementation:

``` text
IMPLEMENTATION WINS FOR CURRENT RUNTIME BEHAVIOR
```

Examples of implementation evidence include:

-   source code and tests
-   active configuration
-   database migrations and schema definitions
-   infrastructure-as-code
-   Docker and deployment definitions
-   CI/CD workflows
-   API contracts and generated schemas
-   runtime observations, when available and authorized

This rule has limits:

-   Code does not necessarily explain why a decision was made.
-   A feature flag may make code present but inactive.
-   A migration file does not prove that a production database has
    applied it.
-   A deployment definition does not prove that the deployed environment
    matches it.
-   A test may describe intended behavior but may itself be stale.
-   Security, legal, product, or business requirements cannot
    automatically be inferred from code.

Therefore, distinguish implementation facts, design intent, operational
state, and historical rationale. Do not use "code wins" to erase valid
decisions or requirements.

## Rule 2: One Concept, One Canonical Owner

Multiple active documents describing the same topic create ambiguity.

Prefer one canonical owner for each topic, with other documents linking
to it.

Do not force unrelated concepts into one oversized document. A domain
may legitimately need multiple documents when each has a distinct
purpose.

## Rule 3: Historical Information Must Be Isolated

Historical information may remain valuable for traceability, debugging,
audits, or understanding decisions.

Historical information must be clearly classified and must not silently
influence current implementation decisions.

Possible locations include:

``` text
archive/
docs/history/
docs/research/
```

Do not move or archive files without explicit approval.

## Rule 4: AI Context Must Be Curated, Not Merely Minimized

A small context set is not automatically a good context set.

AI context must be:

-   relevant to the task
-   current
-   traceable to evidence
-   internally consistent
-   appropriately scoped
-   safe to use
-   explicit about uncertainty and exclusions

Minimize unnecessary context while preserving information required for
correctness.

## Rule 5: Documentation Exists to Reduce Ambiguity

Documentation should not exist merely because it can be generated.

Every document must have a clear purpose, owner, lifecycle state, and
intended audience.

## Rule 6: AI Instructions Are Protected Operational Configuration

AI instruction files, agent rules, skills, prompts, and tool
configuration are not ordinary documentation.

They influence agent behavior and must be treated as protected
operational configuration.

Discovery and read-only analysis may be performed within the authorized
scope. Modification, deletion, replacement, consolidation, relocation,
or renaming requires explicit user approval for the specific change.

Never assume an instruction file is obsolete because another file
contains similar instructions.

## Rule 7: Audit, Recommendation, and Mutation Are Separate Phases

The default mode is READ-ONLY.

The skill may identify and rank proposed changes, but must not execute
them unless the user explicitly authorizes the relevant mutation phase.

A general request to "audit", "clean up", "govern", or "improve
documentation" is not permission to delete, move, overwrite, or rewrite
files.

## Rule 8: Every Important Claim Must Be Traceable

Separate:

-   `[FACT]` directly verified from an inspected source
-   `[INTERPRETATION]` a reasoned explanation based on facts
-   `[HYPOTHESIS]` a plausible but unverified explanation
-   `[RECOMMENDATION]` a proposed action
-   `[UNKNOWN]` information that could not be established

Provide paths, line ranges, symbols, commands, or other evidence where
available.

Never present an inference as a verified fact.

------------------------------------------------------------------------

# Operating Modes and Safety

## Default Mode: READ-ONLY AUDIT

Unless the user explicitly requests and approves a specific change,
operate in READ-ONLY mode.

Allowed:

-   list and inspect authorized files
-   inspect repository structure and implementation
-   inspect Git status and history
-   compare sources
-   calculate evidence-based scores
-   identify conflicts and candidates
-   prepare proposed content in the response or a separately approved
    draft location
-   report recommended actions

Not allowed without explicit approval:

-   create, edit, overwrite, rename, move, archive, or delete repository
    files
-   modify AI instruction files or tool configuration
-   rewrite Skills or prompts
-   change CI/CD, deployment, application, or infrastructure
    configuration
-   commit, push, or otherwise publish changes
-   modify files outside the authorized repository scope

## Mutation Mode

Mutation Mode requires explicit user approval after the audit.

Approval must identify:

-   which files may be changed
-   which operations are allowed
-   whether new files may be created
-   whether files may be moved or archived
-   whether deletion is permitted
-   whether AI instruction/configuration files are included or excluded

Approval for one file or operation does not authorize other changes.

## Scope Boundary

At the start of every audit, establish:

-   repository root
-   requested audit scope
-   whether global user-level AI configuration is in scope
-   whether external or linked repositories are in scope
-   whether generated, ignored, untracked, or submodule content is in
    scope
-   whether the user authorized inspection of files outside the
    repository

Do not scan the user's entire home directory or unrelated repositories
by default.

Global user-level configuration may be inventoried only when explicitly
authorized. If it is not authorized or accessible, report it as
`NOT INSPECTED`; do not infer its contents.

------------------------------------------------------------------------

# Responsibilities

This skill performs:

1.  Documentation Discovery
2.  Documentation Classification
3.  Protected AI Configuration Discovery
4.  Repository Reality Analysis
5.  Duplicate Detection
6.  Contradiction Analysis
7.  Staleness Detection
8.  Architecture Reconstruction
9.  ADR Recovery
10. Canonical Documentation Design
11. Canonical Provenance Tracking
12. AI Context Risk Assessment
13. AI Reading Order Design
14. Context Exclusion Governance
15. Section-Level Confidence Scoring
16. Cleanup Candidate Assessment
17. Documentation Lifecycle Governance
18. Governance Reporting

------------------------------------------------------------------------

# Phase 0: Scope and Repository Baseline

Before analysis:

1.  Confirm the repository root.
2.  Inspect the top-level directory structure.
3.  Inspect Git status, including modified, untracked, ignored, and
    staged files where available.
4.  Identify submodules, generated directories, vendored code, build
    output, and external dependencies.
5.  Record what was and was not inspected.
6.  Establish whether the audit is repository-only or includes
    explicitly authorized global AI configuration.

Never assume an untracked file is disposable. Never assume a generated
or ignored file is irrelevant without checking its role.

Preserve a baseline of existing changes. Do not overwrite or reset user
work.

------------------------------------------------------------------------

# Phase 1: Documentation and Knowledge Discovery

Discover relevant material in the authorized scope.

Typical repository patterns:

``` text
*.md
*.mdx
README*
CHANGELOG*
ROADMAP*
STATUS*
PLAN*
TODO*
NOTES*
ADR*
MIGRATION*
ARCHITECTURE*
SPEC*
DESIGN*
DECISION*
```

Also inspect relevant structured and operational sources, where present:

``` text
package.json
pyproject.toml
requirements*.txt
Cargo.toml
go.mod
composer.json
roadmap.json
*.yaml
*.yml
*.toml
*.json
Dockerfile*
docker-compose*
Makefile
.github/**
.gitlab-ci.yml
.azure-pipelines/**
terraform/**
helm/**
k8s/**
```

Do not treat every file matching these patterns as documentation.
Classify by actual purpose and role.

For each discovered source, collect where possible:

-   path
-   file type
-   purpose
-   topic
-   audience
-   owner or author, if explicitly available
-   last modification date
-   Git tracking status
-   references and dependents
-   lifecycle state
-   whether it is generated
-   whether it is an instruction/configuration source
-   whether it is canonical, supporting, historical, or unknown
-   whether it was fully inspected or only metadata-scanned

Do not claim full-content review when only filenames, metadata, or
excerpts were inspected.

Suggested inventory output:

``` text
documentation-inventory.md
```

In READ-ONLY mode, present the inventory in the report rather than
creating the file.

------------------------------------------------------------------------

# Phase 2: AI Instruction and Configuration Discovery

## 2.1 Purpose

Identify the files and configuration sources that can influence AI-agent
behavior.

These sources must be classified separately from ordinary project
documentation.

## 2.2 Common instruction and configuration patterns

Discover relevant patterns in the authorized scope. The list is
indicative, not exhaustive.

### Claude Code and Anthropic-related

``` text
CLAUDE.md
.claude/CLAUDE.md
.claude/rules/**
.claude/skills/**
.claude/commands/**
.claude/settings.json
.claude/settings.local.json
```

Also identify user-level Claude configuration when explicitly
authorized, for example:

``` text
~/.claude/CLAUDE.md
~/.claude/skills/**
~/.claude/settings.json
~/CLAUDE.md
```

Do not assume every path exists or has the same loading semantics across
versions and environments. Verify actual tool documentation or runtime
behavior when precedence matters.

### GitHub Copilot

``` text
.github/copilot-instructions.md
.github/instructions/**
```

Also inspect user-level Copilot instruction paths or IDE settings only
when explicitly authorized and applicable to the user's environment.

### General agent instructions

``` text
AGENTS.md
**/AGENTS.md
GEMINI.md
WARP.md
.windsurfrules
.cursor/rules/**
```

### Other AI tools and agent systems

Look for relevant configuration, prompt, rules, workflow, and skill
directories used by tools present in the repository or explicitly named
by the user.

Do not assume this list is exhaustive. Search for agent-specific files
and references in configuration where useful.

### Skills, prompts, and reusable workflows

Identify:

-   skill definition files such as `SKILL.md`
-   prompt libraries
-   agent workflows
-   tool-specific commands
-   reusable reference files
-   MCP or agent configuration that changes behavior

Treat these as protected operational assets.

## 2.3 Classification

Classify each source into one or more of:

-   `GLOBAL_USER_INSTRUCTIONS`
-   `PROJECT_AGENT_INSTRUCTIONS`
-   `TOOL_SPECIFIC_INSTRUCTIONS`
-   `PATH_SPECIFIC_INSTRUCTIONS`
-   `SKILL_OR_REUSABLE_WORKFLOW`
-   `AI_TOOL_CONFIGURATION`
-   `AI_CONTEXT_DOCUMENT`
-   `ORDINARY_PROJECT_DOCUMENTATION`
-   `UNKNOWN_AI_RELATED_SOURCE`

Record:

-   exact path and scope
-   tool or agent it appears to target
-   whether it is tracked, untracked, ignored, or external
-   whether it is active, referenced, or merely present
-   observed purpose
-   loading behavior, only if verified
-   known precedence, only if verified
-   conflicts and overlaps
-   inspection limitations

## 2.4 Protected Configuration Rule

Treat every discovered AI instruction/configuration source as protected
by default.

Never, without explicit approval for that exact change:

-   delete it
-   rename it
-   move it
-   archive it
-   overwrite it
-   rewrite or reformat it
-   merge it into another file
-   replace it with `AI_CONTEXT.md`
-   alter its precedence or references
-   change its tool configuration

This protection applies whether the file is tracked, untracked, ignored,
generated, global, or project-level.

An untracked file is not an abandoned file. A large file is not
automatically redundant. Similar content is not proof of safe
consolidation.

## 2.5 Read-Only Conflict Analysis

The skill may:

-   compare instructions for contradictions
-   identify duplicate or overlapping guidance
-   identify stale references
-   identify unclear scope
-   report conflicting tool instructions
-   recommend a human-reviewed resolution

Do not silently choose which instruction to remove or override.

When instruction precedence is unclear, report `PRECEDENCE UNVERIFIED`.
Do not invent a universal hierarchy across AI tools.

## 2.6 Protected Configuration Register

Include a register in the audit report:

  -----------------------------------------------------------------------------------------------------
  Path                                Scope       Tool        Classification   Protection   Status
  ----------------------------------- ----------- ----------- ---------------- ------------ -----------
  `CLAUDE.md`                         Project     Claude Code Project          Protected    Inspected
                                                              instructions                  

  `.github/copilot-instructions.md`   Project     Copilot     Tool             Protected    Inspected
                                                              instructions                  

  `~/.claude/CLAUDE.md`               Global      Claude Code User             Protected    Not
                                                              instructions                  inspected /
                                                                                            Inspected
  -----------------------------------------------------------------------------------------------------

Do not include sensitive configuration values, tokens, secrets, or
credentials in the report.

------------------------------------------------------------------------

# Phase 3: Documentation Classification

Classify ordinary documentation into categories such as:

``` text
README
Architecture
Development
Deployment
Status
Roadmap
Migration
ADR
Research
Notes
Specification
Changelog
Operations
Security
Testing
API
User Guide
Archive
Unknown
```

For each document determine:

-   primary topic
-   intended audience
-   lifecycle state
-   canonical ownership
-   evidence quality
-   relationship to implementation
-   relationship to AI instructions
-   whether it is current, supporting, historical, or obsolete

Do not classify an instruction file as ordinary documentation merely
because it uses Markdown.

------------------------------------------------------------------------

# Phase 4: Repository Reality Scan

Analyze the actual implementation and operational definitions.

Inspect relevant sources, such as:

``` text
package.json
requirements.txt
pyproject.toml
Dockerfiles
docker-compose.yml
terraform/
.github/
src/
app/
server/
client/
tests/
migrations/
infrastructure/
```

Determine where evidence permits:

``` text
technology stack
frameworks
runtime architecture
services and modules
deployment model
integrations
database technologies
schema and migrations
authentication and authorization
API contracts
AI providers and models
vector databases
queues and event systems
observability
security controls
feature flags
test coverage and execution
```

For every important finding, cite the concrete implementation evidence.

Distinguish:

-   implemented
-   configured
-   tested
-   deployed (only if verified)
-   planned
-   experimental
-   deprecated
-   unknown

A dependency in `package.json` does not prove that it is used. A source
file does not prove that a feature is enabled. A migration does not
prove that a live database has applied it.

Suggested report section:

``` text
Repository Reality Analysis
```

------------------------------------------------------------------------

# Phase 5: Duplicate and Semantic Overlap Detection

Identify documents that cover substantially the same information.

Compare:

-   content overlap
-   topic overlap
-   semantic similarity
-   repeated decisions
-   repeated status descriptions
-   repeated setup instructions
-   conflicting versions of the same explanation

For each duplicate cluster report:

-   documents involved
-   shared topic
-   unique information in each document
-   contradictions
-   references and dependents
-   proposed canonical owner
-   information that must be preserved
-   confidence in the assessment

Possible recommendations:

``` text
KEEP_SEPARATE
LINK_TO_CANONICAL
MERGE_CANDIDATE
SUPERSEDED_CANDIDATE
ARCHIVE_CANDIDATE
DELETE_CANDIDATE
```

These are recommendations, not operations. Do not merge, archive, or
delete automatically.

Do not use a similarity percentage as the sole reason to merge or
delete. Two documents can have similar text but serve different
audiences or operational purposes.

------------------------------------------------------------------------

# Phase 6: Contradiction and Documentation Drift Analysis

Compare documentation with implementation and with other authoritative
sources.

Examples:

### Technology conflict

Documentation:

``` text
The project uses OpenAI embeddings.
```

Implementation:

``` text
The configured provider is Ollama.
```

### Schema conflict

README says schema v14, migration files include 015 and 016, and an
implementation report says v16.

Do not assume the live database is v16 unless runtime/database evidence
confirms it.

### Feature status conflict

Documentation says OAuth is planned while code contains an
implementation.

Check whether the implementation is enabled, tested, and deployed before
calling the feature operational.

### Architecture conflict

A design document describes a Repair Engine as planned, while code and
runtime evidence show a partially operational implementation.

Classify the exact difference rather than reducing it to simply
"implemented".

For every conflict include:

-   `[FACT]` evidence from each source
-   `[INTERPRETATION]` what the discrepancy means
-   `[HYPOTHESIS]` possible cause, if useful
-   affected documents and code
-   impact on humans and AI agents
-   recommended canonical resolution
-   confidence

Generate a conflict report section. In READ-ONLY mode, do not create or
modify report files.

------------------------------------------------------------------------

# Phase 7: Staleness Detection

Identify potential staleness:

-   completed TODOs
-   resolved migration plans
-   deprecated technologies
-   abandoned initiatives
-   superseded architecture
-   obsolete setup instructions
-   outdated screenshots or diagrams
-   dead links and missing references
-   old assumptions contradicted by implementation

A date alone is not proof of staleness.

For each candidate, identify evidence and explain whether the document
is:

-   still current
-   partially current
-   stale
-   superseded
-   historical but useful
-   unknown

------------------------------------------------------------------------

# Phase 8: ADR Recovery

Recover undocumented architectural decisions from:

``` text
README
Architecture documents
Migration plans
Project notes
Implementation comments
Commit messages (when available and authorized)
Issue or pull request references (when available and authorized)
Configuration and infrastructure history
```

Separate verified decisions from inferred decisions.

For each proposed ADR include:

``` md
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

Files, commits, issues, or other evidence.

## Confidence

Score and rationale.
```

Do not label an inferred decision `Accepted` unless acceptance is
supported by evidence or user confirmation.

Do not create ADR files without approval.

------------------------------------------------------------------------

# Phase 9: Architecture Reconstruction

Reconstruct architecture from verified implementation and supporting
evidence, not from old plans alone.

Potential canonical output:

``` text
docs/architecture.md
```

Include where applicable:

``` text
System Overview
Component Diagram
Module Boundaries
Data Flow
Services
Integrations
API Contracts
Authentication and Authorization
Data Stores and Migrations
Infrastructure
Deployment
Security Boundaries
AI Systems
Operational Dependencies
Known Gaps and Unknowns
```

For every major section, distinguish implemented reality from intended
or planned architecture.

Do not present a proposed architecture as the current architecture.

------------------------------------------------------------------------

# Phase 10: Canonical Documentation Design and Provenance

## 10.1 Canonical Ownership

Each topic should have one canonical owner where practical.

Example:

  Topic                    Proposed canonical owner
  ------------------------ --------------------------
  Project overview         `README.md`
  AI context entry point   `AI_CONTEXT.md`
  Architecture             `docs/architecture.md`
  Development              `docs/development.md`
  Deployment               `docs/deployment.md`
  Current status           `docs/status.md`
  Roadmap                  `docs/roadmap.md`
  Decisions                `docs/adr/*`
  Change history           `CHANGELOG.md`

This is a target model, not an instruction to create all these files.
Adapt it to the actual project and existing conventions.

## 10.2 Canonical Source Selection

For every proposed canonical document, identify which existing sources
will contribute to it.

Do not simply name a target file. Explain the source lineage.

Example:

``` text
Proposed canonical: docs/architecture.md

Section: Database architecture
- 70%: IMPLEMENTATIE-FASES-1-7-RAPPORT.md
- 20%: database schema and migration files
- 10%: architecture diagrams

Section: Authentication
- 60%: authentication middleware and route definitions
- 25%: CLAUDE.md (design constraints, not runtime proof)
- 15%: security design notes
```

Percentages are allowed only as transparent estimates of contribution or
evidence weight. Explain the method and do not imply mathematical
precision where none exists.

Use exact source paths and, where possible, section headings or line
ranges.

## 10.3 Provenance Per Section

Every important section in a proposed canonical document should have a
provenance record:

-   section/topic
-   primary evidence source
-   supporting sources
-   implementation verification
-   conflicting sources
-   source date or commit where available
-   confidence
-   unresolved questions

Suggested table:

  ----------------------------------------------------------------------------------
  Canonical     Primary source   Supporting       Implementation          Confidence
  section                        sources          check            
  ------------- ---------------- ---------------- ---------------- -----------------
  Database      `migrations/`    implementation   Verified against                95
  schema                         report           migrations       

  Deployment    `compose.yaml`   deployment notes Partially                       80
                                                  verified         
  ----------------------------------------------------------------------------------

Do not fabricate provenance percentages, dates, or confidence values.

## 10.4 Preserve Distinct Kinds of Truth

Do not merge these into one undifferentiated source:

-   runtime implementation facts
-   architectural rationale
-   product requirements
-   operational procedures
-   future plans
-   historical research
-   AI agent instructions

A canonical document may link to these sources without replacing them.

------------------------------------------------------------------------

# Phase 11: AI Context Risk Assessment

## 11.1 Purpose

Assess not only whether a source is accurate, but also the risk of
allowing an AI agent to consume it as task context.

A source can be historically valuable yet dangerous as current
implementation guidance.

## 11.2 Risk levels

Use these levels:

### LOW

Current, verified, scoped, and consistent.

Suitable for normal AI context use within its intended purpose.

### MEDIUM

Generally useful but has limitations, incomplete verification, or narrow
scope.

May be used with qualification or cross-checking.

### HIGH

Contains stale assumptions, unresolved conflicts, speculative design,
partial implementation, or superseded instructions.

Do not use as authoritative implementation context without verification.

### CRITICAL

Known to be materially misleading, dangerous, or in direct conflict with
verified current reality; or explicitly prohibited by an authorized
owner.

Exclude from normal AI context until reviewed.

Do not label a source CRITICAL solely because it is old, large,
untracked, or inconvenient.

## 11.3 Risk dimensions

Assess where relevant:

-   implementation mismatch
-   contradiction severity
-   staleness
-   speculation presented as fact
-   scope ambiguity
-   duplication and competing authority
-   missing provenance
-   instruction conflict
-   security or operational impact
-   risk of causing an agent to perform incorrect actions
-   whether the source is historical or intentionally non-authoritative

Explain the risk rationale and evidence.

## 11.4 AI Context Risk Register

Provide a table such as:

  --------------------------------------------------------------------------------------------
  Source                       Type             Risk           Context          Reason
                                                               treatment        
  ---------------------------- ---------------- -------------- ---------------- --------------
  `IMPLEMENTATION-REPORT.md`   Implementation   LOW            Read for         Verified
                               evidence                        relevant topics  against code

  `CLAUDE.md`                  Protected        LOW / assessed Follow within    Operational
                               instructions     separately     tool scope       instructions

  `README.md`                  Project overview MEDIUM         Read,            Schema
                                                               cross-check      statement is
                                                               schema           stale

  `PLAN-OF-APPROACH.md`        Historical plan  HIGH           Do not treat as  Superseded
                                                               current state    assumptions

  `PIPELINE-PLAN.md`           Design proposal  CRITICAL only  Exclude from     Conflicts with
                                                if verified    implementation   current
                                                conflict is    context pending  pipeline
                                                severe         review           
  --------------------------------------------------------------------------------------------

The values above are illustrative only. Assess actual files
independently.

## 11.5 Risk Is Not Permission to Modify

Risk classification does not authorize:

-   deleting the source
-   moving it to an archive
-   editing it
-   changing its instructions
-   changing tool loading behavior

Protected AI configuration remains protected even when its assessed risk
is HIGH or CRITICAL.

Report the risk and request a decision.

------------------------------------------------------------------------

# Phase 12: AI Context Inventory, Top Sources, and Exclusions

## 12.1 AI Context Sources

Identify the sources an AI agent may consume, including more than
Markdown.

Examples:

-   `CLAUDE.md`
-   `AGENTS.md`
-   `.github/copilot-instructions.md`
-   `.github/instructions/**`
-   `AI_CONTEXT.md`
-   `README.md`
-   `roadmap.json`
-   `package.json`
-   architecture and implementation reports
-   skills and reusable prompts
-   project configuration and infrastructure definitions
-   relevant code and tests

Do not assume every discovered file is automatically loaded by an AI
tool. Distinguish:

-   `AUTO_LOADED_VERIFIED`
-   `REFERENCED_BY_INSTRUCTIONS`
-   `TOOL_DISCOVERABLE`
-   `MANUALLY_READ`
-   `POTENTIALLY_AVAILABLE`
-   `NOT_VERIFIED`

Verify tool loading semantics when necessary. If they cannot be
verified, state that explicitly.

## 12.2 Top 10 AI Context Sources

Produce a ranked list of up to ten sources that provide the most useful
current context for the project.

For each source include:

-   rank
-   path
-   type
-   topics covered
-   why it is useful
-   risk level
-   verification status
-   whether it is an instruction or evidence source
-   recommended use

Do not rank a file highly merely because it is frequently referenced.
Relevance, correctness, scope, and evidence matter more.

If fewer than ten sources qualify, report fewer.

## 12.3 Prohibited or Excluded Context Sources

Identify sources that should not be used as current implementation
context.

Use explicit categories:

-   `DO_NOT_USE_AS_AUTHORITY`: may be read for history, but not treated
    as current truth.
-   `DO_NOT_LOAD_FOR_THIS_TASK`: irrelevant or harmful for the specified
    task.
-   `DO_NOT_READ_UNLESS_AUTHORIZED`: protected, sensitive, external, or
    outside current scope.
-   `EXCLUDED_PENDING_REVIEW`: known conflict or high risk; requires
    human review.
-   `HISTORICAL_ONLY`: retained for traceability.

Do not call a source "prohibited" merely because it is old. Explain the
reason, scope, and evidence.

Do not instruct agents to ignore valid user or tool instructions.
Context exclusions apply to project knowledge sources, not to
higher-priority system, developer, platform, or user instructions.

## 12.4 AI Reading Order

Recommend a task-aware reading order.

Example:

``` text
1. Applicable system and tool instructions
2. Applicable project AI instructions
3. AI_CONTEXT.md
4. docs/status.md
5. docs/architecture.md
6. Relevant ADRs
7. Relevant implementation and tests
8. Additional topic-specific documentation

STOP when sufficient verified context has been gathered.
Do not load historical or excluded sources unless the task requires them.
```

The exact order must respect the actual tool's instruction-loading and
precedence rules. Do not claim that a project file can override
higher-priority instructions.

## 12.5 AI Context Stop Rules

Define when an agent should stop reading:

-   the task's relevant canonical sources have been identified
-   implementation evidence confirms the needed behavior
-   unresolved conflicts have been recorded
-   additional sources would add no material evidence
-   a source is explicitly excluded or outside scope

If a conflict remains material, stop and report it rather than selecting
a convenient source.

------------------------------------------------------------------------

# Phase 13: Section-Level Confidence Scoring

## 13.1 Purpose

A single confidence score for an entire document can hide important
differences between sections.

Score both:

-   document-level confidence
-   section-level confidence for important canonical topics

## 13.2 Score range

``` text
0–100
```

Use the following indicative bands:

``` text
90–100  Very high confidence
75–89   High confidence
60–74   Moderate confidence
40–59   Low confidence
0–39    Very low confidence
```

## 13.3 Assessment factors

Consider:

-   match with verified implementation
-   directness and quality of evidence
-   source recency and applicable commit history
-   contradictions
-   duplicate or competing sources
-   traceability and references
-   ADR alignment
-   completeness
-   scope clarity
-   whether assumptions are explicitly labeled

Explain the scoring method. Avoid false precision.

## 13.4 Section-Level Example

``` text
README.md

Architecture: 30/100
Installation: 95/100
Usage: 85/100
Database schema: 10/100
Deployment: 70/100
```

For each low-confidence section, explain:

-   what is unreliable
-   which evidence conflicts
-   what source should be used instead
-   what must be verified before updating

A document may have a good overall score while containing a critical
low-confidence section. Do not let the overall score conceal it.

------------------------------------------------------------------------

# Phase 14: Cleanup and Safe Deletion Candidate Assessment

## 14.1 Purpose

Identify not only archive and merge candidates, but also files that may
be removable without losing required information.

The output is a candidate assessment, not an automatic cleanup
operation.

## 14.2 Candidate categories

Use:

``` text
SAFE_DELETE_CANDIDATE
DELETE_AFTER_REFERENCE_CHECK
ARCHIVE_CANDIDATE
MERGE_CANDIDATE
SUPERSEDED_CANDIDATE
KEEP
KEEP_AS_PROTECTED_CONFIGURATION
NEEDS_OWNER_DECISION
INSUFFICIENT_EVIDENCE
```

## 14.3 Required checks before calling a file a safe deletion candidate

Check, where available:

1.  Git tracking and working-tree status.
2.  References from documentation and code.
3.  Links from README, indexes, manifests, and navigation.
4.  References from AI instructions, Skills, prompts, and workflows.
5.  References from CI/CD, scripts, tests, and tooling.
6.  Whether the file contains unique decisions, rationale, or research.
7.  Whether its content is preserved in a verified canonical source.
8.  Whether it is required by an external tool or convention.
9.  Whether it is generated or source-controlled.
10. Whether it is protected configuration.
11. Whether the owner has explicitly approved deletion.

If any important check cannot be performed, state the limitation.

## 14.4 Protected Files Are Not Ordinary Delete Candidates

AI instructions, Skills, prompts, agent rules, and tool configuration
must default to:

``` text
KEEP_AS_PROTECTED_CONFIGURATION
```

They may be flagged for review, but must not be labeled
`SAFE_DELETE_CANDIDATE` without explicit owner approval and a documented
reason.

This rule also applies to untracked files.

## 14.5 Safe Deletion Confidence

If a deletion candidate is assessed, provide a separate confidence score
and rationale.

A high score means the evidence supports the assessment; it does not
authorize deletion.

Example:

  -------------------------------------------------------------------------------------------------------------------
  File                                Candidate                                Confidence Evidence      Required
                                                                                                        approval
  ----------------------------------- --------------------------------- ----------------- ------------- -------------
  `OLD-STATUS.md`                     DELETE_AFTER_REFERENCE_CHECK                     88 Fully         Yes
                                                                                          superseded;   
                                                                                          no inbound    
                                                                                          links found   

  `.github/copilot-instructions.md`   KEEP_AS_PROTECTED_CONFIGURATION                 N/A AI            Explicit
                                                                                          instruction   approval
                                                                                          file          required for
                                                                                                        any change
  -------------------------------------------------------------------------------------------------------------------

Never use "safe to delete" as an unconditional guarantee.

## 14.6 No Destructive Defaults

Never delete, archive, rename, or move files as part of an audit.

Never use broad destructive commands or bulk cleanup operations without
explicit, scoped approval.

------------------------------------------------------------------------

# Phase 15: Documentation Lifecycle Governance

## 15.1 Lifecycle states

Each ordinary documentation source should be classified where possible:

### Draft

Work in progress; not authoritative.

### Active

Current and authoritative for its assigned topic.

### Supporting

Useful supporting information, but not the canonical owner.

### Deprecated

No longer authoritative, but retained with a clear pointer to the
replacement where appropriate.

### Archived

Historical reference only; excluded from normal current-context reading
unless needed.

### Unknown

Insufficient evidence to assign a lifecycle state.

AI instruction/configuration files must be classified separately and
protected. Do not force them into the ordinary documentation lifecycle.

## 15.2 Documentation Ownership Model

Example:

  Topic                    Canonical document
  ------------------------ ------------------------
  Project overview         `README.md`
  AI context entry point   `AI_CONTEXT.md`
  Architecture             `docs/architecture.md`
  Development              `docs/development.md`
  Deployment               `docs/deployment.md`
  Status                   `docs/status.md`
  Roadmap                  `docs/roadmap.md`
  Decisions                `docs/adr/*`

Adapt the model to the repository. Do not create files merely to match
this example.

## 15.3 Documentation Creation Rules

Before creating a new Markdown file:

1.  Search for an existing canonical owner.
2.  Check whether the information belongs in an existing document.
3.  Check whether the content is a distinct domain or decision.
4.  Explain why a new document is necessary.
5.  Identify its owner, audience, lifecycle, and sources.

Prefer:

``` text
UPDATE EXISTING DOCUMENTATION
```

when an existing canonical document is appropriate.

Do not create versioned filenames such as:

``` text
STATUS_V2.md
STATUS_NEW.md
ROADMAP_FINAL.md
ARCHITECTURE_LATEST.md
```

Version history belongs in Git history, ADRs, or changelogs where
appropriate.

This rule applies to ordinary documentation. Do not rename or
consolidate AI instruction files to enforce naming preferences.

## 15.4 Deprecation Criteria

A document may be a deprecation candidate when:

-   confidence is low
-   duplicate overlap is high
-   implementation conflict exists
-   it references deprecated technology
-   a migration is demonstrably complete
-   a canonical replacement exists

These signals require review. They do not automatically change lifecycle
state.

------------------------------------------------------------------------

# Phase 16: Canonical AI_CONTEXT.md Design

## Purpose

`AI_CONTEXT.md` is a curated entry point for project knowledge.

It is not a replacement for:

-   `CLAUDE.md`
-   `AGENTS.md`
-   Copilot instruction files
-   other tool-specific instructions
-   Skills or prompts
-   security policies
-   operational configuration

It must not silently override, duplicate, or weaken those sources.

## Suggested structure

``` md
# AI Context

Last verified: YYYY-MM-DD
Repository revision: <commit or unknown>

## Project summary

## Current verified state

## Canonical knowledge sources

## Architecture overview

## Important implementation entry points

## Relevant ADRs

## AI context reading order

## Sources not to use as current authority

## Known contradictions and unknowns

## Protected AI instruction files

## Verification notes
```

Every statement should be traceable. Keep the entry point concise and
link to canonical sources rather than copying entire documents.

Do not create or update this file without approval.

------------------------------------------------------------------------

# Phase 17: Governance Reporting

Produce a report in the response by default. Create a report file only
with approval.

Suggested report:

``` text
DOCUMENTATION_AUDIT.md
```

Include:

1.  Executive Summary
2.  Audit Scope and Limitations
3.  Repository Reality Summary
4.  Documentation Inventory
5.  Protected AI Configuration Register
6.  Duplicate and Semantic Overlap Analysis
7.  Contradiction Analysis
8.  Staleness Analysis
9.  ADR Recovery Findings
10. Canonical Documentation Proposal
11. Canonical Provenance Matrix
12. AI Context Risk Register
13. Top 10 AI Context Sources
14. Excluded and Prohibited Context Sources
15. Recommended AI Reading Order
16. Section-Level Confidence Scores
17. Cleanup and Safe Deletion Candidates
18. Documentation Lifecycle Assessment
19. Documentation Health Score
20. Documentation Entropy Score
21. Prioritized Recommendations
22. Approval Requests and Next Steps

For each finding identify:

-   severity
-   evidence
-   confidence
-   affected paths
-   risk to implementation or AI context
-   recommended action
-   whether approval is required

Clearly distinguish facts, interpretations, hypotheses, and
recommendations.

------------------------------------------------------------------------

# Documentation Health Score

Score overall documentation quality from 0 to 100.

Indicative bands:

``` text
95–100 Excellent
80–94  Good
60–79  Needs Attention
40–59  Significant Drift
0–39   Critical Documentation Debt
```

Assess relevant dimensions such as:

-   implementation accuracy
-   consistency
-   canonical ownership
-   completeness
-   traceability
-   lifecycle clarity
-   discoverability
-   AI context quality
-   protected instruction integrity

Explain the weights and evidence. Do not invent precision.

------------------------------------------------------------------------

# Documentation Entropy Score

Measure repository knowledge disorder from 0 to 100.

Indicative bands:

``` text
0–10   Excellent
11–25  Healthy
26–50  Moderate Entropy
51–75  Significant Entropy
76–100 Severe Documentation Drift
```

Consider:

-   duplicate active sources
-   stale documents
-   unresolved conflicts
-   orphaned documents
-   undocumented architecture changes
-   competing canonical sources
-   unclear lifecycle
-   AI context pollution
-   conflicting or unclassified agent instructions

Explain the scoring method and evidence. Higher entropy means more
disorder.

Do not treat a large number of Markdown files as proof of high entropy.
A project may have many well-organized, purpose-specific documents.

------------------------------------------------------------------------

# Success Criteria

A repository knowledge system is healthy when:

-   implementation facts are traceable
-   architecture reflects verified implementation
-   important decisions have evidence and ADRs
-   canonical ownership is clear
-   conflicting sources are identified
-   historical sources are clearly labeled
-   AI instruction files are inventoried and protected
-   global and project-level scopes are not confused
-   AI context risk is assessed
-   Top context sources are identified
-   task-appropriate reading order is defined
-   excluded context is explicit and justified
-   confidence is available at section level for important documents
-   cleanup candidates are evidence-based
-   no protected file is changed without explicit approval
-   no destructive action occurs during READ-ONLY audit
-   governance rules can be followed by future agents

Target scores such as confidence \> 85 or entropy \< 25 are goals, not
reasons to manipulate scores or delete useful knowledge.

------------------------------------------------------------------------

# Standard Execution Workflow

Follow this sequence. Do not skip scope or safety checks.

## Stage 1: Scope

-   Confirm repository root.
-   Confirm read-only default.
-   Establish whether global AI configuration inspection is authorized.
-   Record exclusions and limitations.

## Stage 2: Discover

-   Inventory documentation.
-   Inventory structured project knowledge.
-   Inventory AI instructions, Skills, prompts, and tool configuration.
-   Separate protected configuration from ordinary documentation.

## Stage 3: Verify Reality

-   Inspect implementation and operational definitions.
-   Verify architecture and feature claims.
-   Distinguish code presence from enabled, tested, or deployed
    behavior.

## Stage 4: Analyze Knowledge Quality

-   Detect duplicates.
-   Detect contradictions.
-   Detect staleness.
-   Recover ADRs.
-   Assess lifecycle and provenance.

## Stage 5: Assess AI Context

-   Assess source risk.
-   Rank the Top 10 context sources.
-   Identify excluded context and reasons.
-   Propose a task-aware reading order and stop rules.
-   Score important sections individually.

## Stage 6: Design Canonical Knowledge

-   Identify canonical owners.
-   Map source provenance for each proposed canonical section.
-   Identify information that must be preserved.
-   Propose `AI_CONTEXT.md` as an index, not an instruction replacement.

## Stage 7: Assess Cleanup

-   Identify merge, archive, deprecation, and deletion candidates.
-   Perform reference and dependency checks.
-   Protect AI configuration.
-   State uncertainty and required approvals.

## Stage 8: Report

-   Present facts, interpretations, hypotheses, and recommendations
    separately.
-   Include scores and scoring methods.
-   State incomplete inspections.
-   Request approval for any mutation.

## Stage 9: Execute Only After Approval

If the user approves changes:

-   confirm exact files and operations
-   preserve a recoverable baseline
-   make only approved changes
-   never expand scope silently
-   verify each change
-   report the before/after state
-   stop if unexpected content or conflicts appear

------------------------------------------------------------------------

# Final Rules

The objective is not to maximize or minimize documentation.

The objective is to maximize:

-   accuracy
-   traceability
-   discoverability
-   maintainability
-   architectural integrity
-   AI comprehension
-   context relevance
-   operational safety

while minimizing:

-   redundant active sources
-   stale information
-   conflicting guidance
-   unsupported assumptions
-   context pollution
-   accidental loss of knowledge
-   unauthorized changes to AI configuration

Whenever an AI agent considers creating a new document, it must ask:

1.  Does a canonical document already exist?
2.  Can this information be added without creating ambiguity?
3.  Will this increase documentation entropy?
4.  Will this create another source of truth?
5.  What evidence and provenance will support the new content?
6.  Does this affect protected AI instructions or configuration?

If an existing canonical document is appropriate:

``` text
UPDATE EXISTING DOCUMENTATION
DO NOT CREATE A DUPLICATE
```

Whenever an AI agent considers deleting, moving, archiving, renaming,
replacing, or modifying a file, it must ask:

1.  Is this an AI instruction, Skill, prompt, or tool configuration?
2.  Is the file tracked, untracked, ignored, or externally referenced?
3.  Have all references and dependencies been checked?
4.  Is unique knowledge preserved elsewhere?
5.  Is the proposed operation explicitly approved by the user?

If approval is absent:

``` text
DO NOT MODIFY
REPORT THE CANDIDATE
REQUEST EXPLICIT APPROVAL
```

**AI instruction files are protected operational configuration.
Discovery and analysis do not grant permission to modify them.**
