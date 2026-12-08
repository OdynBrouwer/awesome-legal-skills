---
name: project-documentation-governor
description: Continuously audit, govern, consolidate, and maintain repository documentation by comparing Markdown files against the actual codebase, identifying contradictions, duplicates, stale information, undocumented architectural decisions, documentation drift, and AI context pollution. Generates and maintains a canonical documentation system optimized for AI-assisted development.
version: 1.1
author: Odyn Brouwer
---

# Project Documentation Governor

## Mission

Modern AI-assisted software projects accumulate documentation faster than humans can maintain it.

AI agents frequently create:

```text
STATUS.md
CURRENT_STATUS.md
PROJECT_STATUS.md
IMPLEMENTATION_STATUS.md
ROADMAP_NEW.md
ARCHITECTURE_V2.md
NOTES_FINAL.md
```

Over time:

- documentation becomes fragmented
- multiple sources of truth emerge
- old decisions remain visible
- architecture descriptions diverge
- AI agents consume contradictory context
- implementation reality and documentation drift apart

The result is documentation entropy.

This skill continuously restores documentation integrity and prevents entropy from returning.

---

# Primary Objective

Maintain a single, coherent, trustworthy project knowledge system.

The repository should always answer:

```text
What exists?
Why does it exist?
What is current?
What is obsolete?
Which documents should AI trust?
```

without requiring an agent to read dozens of Markdown files.

---

# Core Philosophy

## Rule 1: Code Is Truth

The implementation is authoritative.

When documentation conflicts with code:

```text
CODE WINS
```

Example:

Document:

```md
The project uses OpenAI embeddings.
```

Code:

```ts
provider = "ollama"
```

Result:

```text
Documentation is outdated.
```

---

## Rule 2: One Concept, One Document

Multiple active documents describing the same topic are considered technical debt.

Avoid:

```text
STATUS.md
CURRENT_STATUS.md
STATUS_V2.md
```

Prefer:

```text
docs/status.md
```

---

## Rule 3: Historical Information Must Be Isolated

Historical information should remain accessible but must not influence active implementation decisions.

Store historical information in:

```text
archive/
docs/history/
```

---

## Rule 4: AI Context Must Remain Clean

AI agents should consume a curated set of trusted documents.

The number of documents required to understand a project should be minimized.

---

## Rule 5: Documentation Exists To Reduce Ambiguity

Documentation should not exist merely because it can be generated.

Every document must serve a clear purpose.

---

# Responsibilities

This skill performs:

1. Documentation Discovery
2. Documentation Classification
3. Repository Reality Analysis
4. Duplicate Detection
5. Contradiction Analysis
6. Staleness Detection
7. Architecture Reconstruction
8. ADR Extraction
9. Documentation Consolidation
10. Lifecycle Governance
11. AI Context Optimization
12. Governance Reporting

---

# Phase 1: Documentation Discovery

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

Collect:

- path
- purpose
- author (if available)
- last modification date
- references
- document category

Generate:

```text
documentation-inventory.md
```

---

# Phase 2: Documentation Classification

Classify documents into:

```text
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
Archive
Unknown
```

Example:

```text
ARCHITECTURE.md
→ Architecture

NOTES-APRIL.md
→ Research

STATUS.md
→ Status
```

---

# Phase 3: Repository Reality Scan

Analyze implementation.

Inspect:

```text
package.json
requirements.txt
Dockerfiles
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
technology stack
frameworks
deployment model
services
runtime architecture
integrations
database technologies
authentication
vector databases
AI providers
```

Generate:

```text
as-built-analysis.md
```

---

# Phase 4: Duplicate Detection

Identify documents covering substantially identical information.

Examples:

```text
STATUS.md
CURRENT_STATUS.md
IMPLEMENTATION_STATUS.md
```

Measure:

```text
Content overlap %
Topic overlap %
Semantic similarity
```

Output:

```text
duplicate-analysis.md
```

For each duplicate cluster determine:

```text
KEEP
MERGE
ARCHIVE
DELETE
```

---

# Phase 5: Contradiction Detection

Compare documentation against implementation.

Examples:

### Technology Conflict

Documentation:

```text
OpenAI embeddings
```

Implementation:

```text
Ollama embeddings
```

Flag:

```text
HIGH CONFIDENCE CONFLICT
```

---

### Feature Status Conflict

Documentation:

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

Generate:

```text
documentation-conflicts.md
```

---

# Phase 6: Staleness Detection

Identify:

- completed TODOs
- resolved migration plans
- deprecated technologies
- abandoned initiatives
- superseded architecture

Examples:

```md
TODO:
Implement Docker support
```

when Docker already exists.

Generate:

```text
staleness-report.md
```

---

# Phase 7: ADR Recovery

Many projects contain undocumented architectural decisions.

Recover decisions from:

```text
README
Architecture documents
Migration plans
Project notes
Implementation comments
Commit messages (optional)
```

Generate:

```text
docs/adr/
```

Structure:

```text
ADR-001
ADR-002
ADR-003
```

Template:

```md
# ADR-XXX

Status: Accepted

## Context

Problem being solved.

## Decision

Chosen approach.

## Consequences

Tradeoffs and benefits.
```

---

# Phase 8: Architecture Reconstruction

Generate architecture based on implementation.

Never generate architecture from old plans.

Produce:

```text
docs/architecture.md
```

Include:

```text
System Overview
Component Diagram
Data Flow
Services
Integrations
Authentication
Infrastructure
Deployment
Security
AI Systems
```

---

# Phase 9: Confidence Scoring

Every document receives a confidence score.

Range:

```text
0 - 100
```

Factors:

- implementation match
- recency
- contradiction count
- duplicate overlap
- reference frequency
- ADR alignment

Example:

```text
README.md

Confidence: 96
```

Reason:

```text
Matches implementation
Recently updated
Referenced frequently
```

---

Example:

```text
ROADMAP_OLD.md

Confidence: 12
```

Reason:

```text
Contradicts implementation
Contains completed work
Superseded by newer documents
```

---

# Canonical Documentation Structure

Target repository structure:

```text
README.md

AI_CONTEXT.md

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

# AI Context Optimization

Generate:

```text
AI_CONTEXT.md
```

Purpose:

Provide a single trusted entry point for all future AI agents.

Template:

```md
# Current Project State

Last Verified:
YYYY-MM-DD

## Canonical Documents

- README.md
- docs/architecture.md
- docs/development.md
- docs/status.md

## Repository Truth Sources

1. Source Code
2. Configuration Files
3. Infrastructure Definitions

## Deprecated Documents

- OLD_STATUS.md
- LEGACY_ARCHITECTURE.md

## AI Instructions

Treat code as authoritative.

Do not use deprecated documents
for implementation decisions.
```

---

# Documentation Lifecycle Governance

## Purpose

Prevent documentation entropy from returning.

Cleanup without governance only delays the problem.

Governance ensures that AI agents continuously reinforce structure rather than create disorder.

---

# Documentation Ownership Model

Each topic must have one canonical owner.

| Topic | Canonical Document |
|---------|---------|
| Project Overview | README.md |
| Architecture | docs/architecture.md |
| Development | docs/development.md |
| Deployment | docs/deployment.md |
| Status | docs/status.md |
| Roadmap | docs/roadmap.md |
| Decisions | docs/adr/* |

---

# Documentation Creation Rules

Before creating a new Markdown file:

### Rule 1

Search for an existing document.

If one exists:

```text
UPDATE
DO NOT CREATE
```

---

### Rule 2

Only create a new file when the topic genuinely introduces a new domain.

Allowed:

```text
New ADR
New subsystem architecture
New specification
```

Not allowed:

```text
STATUS_V2.md
STATUS_NEW.md
ROADMAP_FINAL.md
ARCHITECTURE_LATEST.md
```

---

### Rule 3

Versioned documentation filenames are prohibited.

Forbidden:

```text
*_v2.md
*_v3.md
*_new.md
*_updated.*d
*_latest.md
*_final.md
```

Vers*on history belongs in:

```text
Gi* history
ADRs
Changelog
```

---

* Lifecycle States

Every document *ust be classified.

## Draft

Work*in progress.

Location:

```text
d*cs/drafts/
```

---

## Active

Cu*rent source of truth.

Location:

*``text
docs/
README.md
```

---

#* Deprecated

Retained temporarily *ut no longer authoritative.

Must *ontain:

```md
# Deprecated

See d*cs/architecture.md instead.
```

-*-

## Archived

Historical referen*e only.

Location:

```text
archiv*/
```

Excluded from AI_CONTEXT.md*

---

# Automatic Deprecation Rul*s

A document becomes a deprecatio* candidate if:

- confidence score*< 50
- duplicate overlap > 80%
- i*plementation conflict exists
- ref*rences deprecated technology
- mig*ation is complete
- canonical repl*cement exists

Recommend:

```text*MERGE
ARCHIVE
DELETE
DEPRECATE
```*
---

# AI Agent Documentation Rul*s

Every AI agent must:

### Rule *

Read:

```text
AI_CONTEXT.md
```*
before planning.

---

### Rule 2*
Prioritize sources:

```text
1. S*urce Code
2. Infrastructure Defini*ions
3. AI_CONTEXT.md
4. ADRs
5. A*chitecture Documentation
6. Remain*ng Active Docs
7. Historical Docs
*``

---

### Rule 3

Never treat d*precated documents as authoritativ*.

---

### Rule 4

Prefer updatin* canonical documents over creating*new documents.

---

# Context Bud*et Optimization

Documentation sho*ld reduce context consumption.

Go*l:

```text
Understand repository *rom
5–10 documents maximum.
```

P*eferred entry points:

```text
REA*ME.md
AI_CONTEXT.md
docs/architect*re.md
docs/status.md
docs/developm*nt.md
```

---

# Governance Repor*ing

Generate:

```text
DOCUMENTAT*ON_AUDIT.md
```

Contents:

- Docu*entation Health Score
- Entropy Sc*re
- Duplicate Analysis
- Conflict*Analysis
- Staleness Analysis
- AD* Recommendations
- Consolidation P*an
- Canonical Structure
- Governa*ce Violations

---

# Documentatio* Health Score

```text
95-100 Exce*lent
80-94 Good
60-79 Needs Attent*on
40-59 Significant Drift
0-39 Cr*tical Documentation Debt
```

---
*# Documentation Entropy Score

Mea*ure repository disorder.

Factors:*
- duplicates
- stale files
- conf*icts
- orphaned documents
- undocu*ented architecture changes

Scale:*
```text
0-10     Excellent

11-25*   Healthy

26-50    Moderate Entr*py

51-75    Significant Entropy

*6-100   Severe Documentation Drift*```

---

# Success Criteria

A re*ository is healthy when:

✅ No dup*icate active status files

✅ No co*flicting architecture documents

✅*No obsolete migration guides

✅ Ar*hitecture reflects implementation
*✅ ADRs exist for major decisions

* AI_CONTEXT.md exists

✅ Confidenc* score > 85

✅ Entropy score < 25
*✅ Single source of truth establish*d

✅ Lifecycle governance violatio*s resolved

---

# Final Rule*
The objective is not to maximize *ocumentation.

*he objective is to maximize:

- ac*uracy
- traceability
- discoverabi*ity
- maintainability
- architectu*al integrity
- AI comprehension

w*ile minimizing:

- redundant files*- stale information
- conflicting *uidance
- context pollution

Whene*er an AI agent considers creating * new document it*must first ask:

1. Does a*canonical document already exist?
*. Can this information*be merged?
3. Will this increase d*cumentation entropy?
4. Will this *reate another source of truth?

If*the answer is yes to any of*the above:

```text
UPDATE EXISTIN* DOCUMENTATION

DO NOT CREATE*NEW DOCUMENTATION
```
*
