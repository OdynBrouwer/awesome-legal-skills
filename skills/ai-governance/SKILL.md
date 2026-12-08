---
name: project-documentation-governor
description: Audit, govern, consolidate, and maintain project documentation by comparing Markdown files against the actual codebase, identifying contradictions, duplicates, stale information, missing architecture decisions, and generating a canonical documentation structure optimized for AI-assisted development.
version: 1.0
author: Karin Bromér
---

# Project Documentation Governor

## Purpose

This skill prevents documentation drift in software projects where AI agents, developers, and automation continuously create Markdown files.

Over time, repositories accumulate:

- duplicate documentation
- outdated implementation notes
- abandoned plans
- conflicting architecture descriptions
- obsolete roadmaps
- multiple competing sources of truth

These issues reduce the effectiveness of AI-assisted development because agents consume conflicting context and make decisions based on outdated information.

The purpose of this skill is to continuously restore documentation integrity.

The codebase is considered the primary source of truth.

Documentation must conform to the implementation, not the other way around.

---

# Core Principles

## Principle 1: Code Is Truth

Whenever documentation conflicts with implementation:

```text
CODE WINS
```

Example:

Document:

```md
Embeddings are generated using OpenAI.
```

Code:

```ts
provider = "ollama"
```

Result:

```text
Documentation is incorrect.
Documentation must be updated.
```

---

## Principle 2: One Concept, One Document

Multiple documents describing the same topic must be merged.

Avoid:

```text
STATUS.md
CURRENT_STATUS.md
PROJECT_STATUS.md
IMPLEMENTATION_STATUS.md
```

Prefer:

```text
docs/status.md
```

---

## Principle 3: Historical Information Must Be Isolated

Historical discussions remain valuable.

However they must not appear as current project guidance.

Move legacy information into:

```text
archive/
```

or

```text
docs/history/
```

---

## Principle 4: Reduce AI Context Pollution

The repository should expose a small set of canonical documents.

AI agents should not need to read:

```text
27 markdown files
```

to understand a project.

Target:

```text
README.md
docs/architecture.md
docs/development.md
docs/deployment.md
docs/status.md
docs/roadmap.md
docs/adr/
AI_CONTEXT.md
```

---

# Responsibilities

This skill performs:

1. Documentation Discovery
2. Documentation Classification
3. Duplicate Detection
4. Contradiction Analysis
5. Staleness Detection
6. Architecture Reconstruction
7. ADR Extraction
8. Documentation Consolidation
9. AI Context Optimization
10. Governance Reporting

---

# Workflow

## Phase 1: Documentation Inventory

Scan repository for:

```text
*.md
docs/**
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
```

For every file determine:

| Property | Description |
|-----------|-------------|
| Purpose | What the file describes |
| Scope | Feature, architecture, deployment, roadmap |
| Age | Recent or historical |
| Quality | Documentation quality |
| Confidence | Alignment with current implementation |

Create:

```text
documentation-inventory.md
```

---

## Phase 2: Documentation Classification

Classify each document into:

```text
README
Architecture
Status
Development
Deployment
Roadmap
Migration
ADR
Changelog
Research
Notes
Archive
Unknown
```

Example:

```text
ARCHITECTURE.md
=> Architecture
```

```text
NOTES-FROM-APRIL.md
=> Research
```

---

## Phase 3: Repository Reality Scan

Inspect actual implementation.

Analyze:

```text
package.json
requirements.txt
Dockerfile
docker-compose.yml
terraform/
.github/

src/
app/
server/
client/
```

Determine:

```text
languages
frameworks
database
deployment model
authentication
vector databases
LLM providers
external services
runtime architecture
```

Generate:

```text
as-built-analysis.md
```

---

## Phase 4: Contradiction Detection

Find disagreements between:

```text
documentation
vs
implementation
```

Examples:

### Example A

Document:

```text
PostgreSQL
```

Implementation:

```text
Supabase
```

Flag:

```text
HIGH CONFLICT
```

---

### Example B

Document:

```text
OAuth planned
```

Implementation:

```text
OAuth implemented
```

Flag:

```text
STALE DOCUMENTATION
```

---

Generate:

```text
documentation-conflicts.md
```

---

## Phase 5: Duplicate Detection

Identify overlapping content.

Example:

```text
STATUS.md
CURRENT_STATUS.md
IMPLEMENTATION_STATUS.md
```

Detect:

```text
Overlap percentage
```

Example output:

```text
STATUS.md
CURRENT_STATUS.md

Similarity: 91%

Recommendation:
Merge
```

Generate:

```text
duplicate-analysis.md
```

---

## Phase 6: Staleness Detection

Identify files that no longer represent reality.

Indicators:

- completed TODOs
- resolved migrations
- abandoned plans
- deprecated architecture
- obsolete deployment steps

Example:

```md
TODO:
Implement Docker support
```

Docker already exists.

Flag:

```text
STALE
```

---

Generate:

```text
staleness-report.md
```

---

# ADR Recovery

## Purpose

Many projects make decisions but never formally record them.

This skill recovers those decisions.

Extract decisions from:

```text
README.md
Issues
Notes
Architecture documents
Migration plans
Comments
```

Generate ADRs:

```text
docs/adr/
```

Example:

```text
ADR-001-use-supabase.md
ADR-002-provider-abstraction.md
ADR-003-ollama-support.md
ADR-004-vector-search-strategy.md
```

Template:

```md
# ADR-XXX

Status: Accepted

## Context

Problem being solved.

## Decision

Chosen solution.

## Consequences

Benefits and tradeoffs.
```

---

# Architecture Blueprint Generation

Generate:

```text
docs/architecture.md
```

based primarily on:

```text
actual implementation
```

Never generate architecture from old plans.

Architecture sections:

```text
System Overview
Data Flow
Services
Dependencies
Deployment
Integrations
Security Model
AI Components
```

---

# Confidence Scoring

Every document receives a confidence score.

## Formula

Factors:

- implementation match
- recency
- references from other documents
- contradiction count
- duplicate count

Example:

```text
README.md

Confidence: 96
```

Reason:

```text
Matches implementation
Recently updated
Referenced by multiple files
```

---

Example:

```text
ROADMAP_OLD.md

Confidence: 18
```

Reason:

```text
Conflicts with implementation
Contains completed tasks
Rarely referenced
```

---

# Canonical Documentation Structure

Target structure:

```text
README.md

docs/
├── architecture.md
├── development.md
├── deployment.md
├── status.md
├── roadmap.md
├── changelog.md
├── adr/
│   ├── ADR-001.md
│   ├── ADR-002.md
│   └── ADR-003.md

archive/
```

---

# AI Context Generation

Generate:

```text
AI_CONTEXT.md
```

Purpose:

Provide a single entry point for all future AI agents.

Structure:

```md
# Current Project State

Last Verified:
YYYY-MM-DD

## Primary Documentation

- README.md
- docs/architecture.md
- docs/status.md
- docs/development.md

## Deprecated Documentation

- OLD_STATUS.md
- LEGACY_ARCHITECTURE.md
- ROADMAP_2025.md

## Repository Truth Sources

- Source Code
- Configuration Files
- Infrastructure Definitions

## AI Instructions

Treat Source Code as authoritative.

Do not use deprecated documentation
for implementation decisions.
```

---

# Governance Outputs

Every execution should generate:

```text
DOCUMENTATION_AUDIT.md
```

containing:

- Inventory Summary
- Documentation Health Score
- Duplicate Analysis
- Conflict Analysis
- Staleness Analysis
- ADR Recommendations
- Consolidation Plan
- Canonical Structure Proposal

---

# Health Score

Report a repository-wide score.

```text
Documentation Health Score

95-100 Excellent
80-94 Good
60-79 Needs Attention
40-59 Significant Drift
0-39 Critical Documentation Debt
```

---

# Success Criteria

A repository is considered healthy when:

✅ No conflicting architecture documents

✅ No duplicate status files

✅ No obsolete migration guides

✅ Architecture matches implementation

✅ ADRs exist for major decisions

✅ AI_CONTEXT.md exists

✅ Confidence score above 85

✅ Single source of truth established

---

# Final Rule

Never create additional documentation unless it reduces ambiguity.

The objective is not to maximize documentation.

The objective is to maximize clarity, accuracy, maintainability, and AI comprehension while minimizing documentation entropy.

# Documentation Lifecycle Governance

## Purpose

Prevent documentation entropy from returning after cleanup.

Most documentation problems are not caused by missing documents.

They are caused by uncontrolled document creation.

Without governance, AI agents and developers gradually create:

```text
STATUS_V2.md
CURRENT_STATUS.md
NEW_ARCHITECTURE.md
NOTES_NEW.md
IMPLEMENTATION_PLAN_2.md
ROADMAP_UPDATED.md
```

which eventually become competing sources of truth.

The purpose of lifecycle governance is to ensure documentation remains maintainable as the repository evolves.

---

# Documentation Ownership Model

Each documentation category must have exactly one canonical owner.

Example:

| Topic | Canonical Document |
|---------|---------|
| Architecture | docs/architecture.md |
| Development | docs/development.md |
| Deployment | docs/deployment.md |
| Status | docs/status.md |
| Roadmap | docs/roadmap.md |
| Decisions | docs/adr/* |
| Project Overview | README.md |

Agents should update canonical documents rather than create new documents.

---

# Documentation Creation Rules

Before creating a new Markdown file:

## Rule 1

Search for an existing document covering the topic.

If one exists:

```text
UPDATE
DO NOT CREATE
```

---

## Rule 2

Only create a new file if the topic cannot logically belong to an existing document.

Acceptable examples:

```text
New ADR
New feature specification
New deployment procedure
New subsystem architecture
```

Unacceptable examples:

```text
STATUS_V2.md
ARCHITECTURE_NEW.md
ROADMAP_LATEST.md
NOTES_FINAL.md
```

---

## Rule 3

Never create versioned documentation filenames.

Forbidden patterns:

```text
*_*2.md
*_v*.md
*_updated.md
*_latest.md**_new.md
*_final.md
``*

Version history belongs in*

```text
Git
Changelog
AD*s
```

not filenames*

---

# Documentation Lifecycle S*ates

Every*document should exist in one lifec*cle state.

## Draft

Work*in progress.

```text
Status* Draft
```

Location*

```text
docs/d*afts/
```

---

## Active

Current*authoritative*documentation.

```text
Status: Ac*ive
```

Location:

```text
README*md
docs/
```

---

## Deprecated*
No longer authoritative.

```text*Status: Deprecated
```

Must conta*n:

*``md
# Deprecated

This document i* retained for historical purposes.*
See*

docs/architecture.md
*``

---

## Archived

Retained onl* for historical reference.

Locati*n:

```text*archive/
```

Excluded*from AI context.

*--

# Automatic Dep*ecation Rules

A document becomes **deprecation candidate if:

-*conflicts with implementation
- co*fidence*score below 50
- duplicate*overlap exceeds 80%
-*superseded by canonical document
* describes completed migrations*- references*removed technologies

Generate rec*mmendation*

```text
Deprecate
Merge
*rchive
Delete
```

---

#*AI Agent*Documentation Rules

AI agents ope*ating*in the repository must follow thes* rules.

## Rule 1

*ead:

```text
AI*CONTEXT.md
```

before any plannin**activity.

---

## Rule *

Prefer canonical documents.

*riority:

```text
1. Source Code
*. AI_CONTEXT.md
*. ADRs
4. Architecture*Documentation
5. Development Docum*ntation*6. Historical Documentation
```

-*-

## Rule 3

Never use deprecated*documentation as implementation gu*dance.

---

## Rule 4

When*updating project understanding:

`*`text
Update existing documents.
*o not create competing documents.
*``

---

# Context Budget*Optimization

Large repositories o*ten exceed*AI context limits.

The governor*should continuously reduce documen*ation footprint.

Target:

```text*Maximum 5–10 documents*required
to*understand the project.
```

*referred entry*points:

```text
README*md
AI_CONTEXT.md
docs/architecture*md*docs/status.md
docs/development.md*```

Everything*else should be supplemental.

---
*#*Governance Audit

Every execution *roduces:

```text
GOVERNANCE_REPOR*.md*```

containing:

- Canon*cal Documents
- Duplicate Document*
- Deprecated Documents
- Archive *andidates
- Or*haned Documents
- Missing Document*tion
- Lifecycle Viol*tions
- AI Context Quality Score*
---

# Documentation Ent*opy Score

Measure documentation d*sorder.

Formula*considers:

- duplicate files
* stale files
- conflicting files*- orphaned files
- undocumented*architecture changes

Scale:

```t*xt
0-10*     Excellent

11-25*    Healthy

26-50*    Moderate Entropy

51-75*    Significant Entropy

76-100   *Severe Documentation Drift
```

--*

# Repository*Protection Policy

The objective i* not to maximize*documentation volume.

The objecti*e is to maximize:

- accuracy
- di*cover*bility
- maintainability
- AI comp*ehension
- architectural trace*bility

while minimizing:

- redun*ant files
-*stale information
- conflicting gu*dance
- unnecessary context consum*tion

*ocumentation should evolve toward*a single coherent knowledge*system rather than a growing colle*tion of*disconnected Markdown*files.

---

# Final Governance Ru*e

Whenever*an AI agent considers creating a*new Markdown*file, it must first answer:

1. Do*s a canonical document*already exist?
2. Can this informa*ion be merged into an existing doc*ment?
*. Will this increase*documentation entropy?
4. Will*this create another source of trut*?

If any*answer indicates duplication* update*an existing document instead.

*efault action:

```*ext
UPDATE EXISTING DOCUMENTATION
**OT

CREATE NEW DOCUMENTATION
```
`*
