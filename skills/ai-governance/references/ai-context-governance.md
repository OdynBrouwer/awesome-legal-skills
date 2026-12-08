# AI Context Governance (Phases 11, 12, 16)

Load for AI-context assessment. A source can be accurate yet dangerous as current implementation guidance, so assess risk of use, not only accuracy.

## 1. What an AI agent may consume

`CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, `.github/instructions/**`, `AI_CONTEXT.md`, `README.md`, `roadmap.json`, `package.json`, architecture and implementation reports, decision registers, skills and reusable prompts, project configuration and infrastructure definitions, relevant code and tests. Consider more than Markdown.

Do not assume every discovered file is automatically loaded. Record two separate dimensions.

**Loading status (how does it reach the context?):**
- `AUTO_LOADED_VERIFIED`
- `REFERENCED_BY_INSTRUCTIONS`
- `TOOL_DISCOVERABLE`
- `MANUALLY_READ`
- `POTENTIALLY_AVAILABLE`
- `NOT_VERIFIED`

Do not mark a file auto-loaded without evidence of the loading mechanism. Verify loading semantics from tool documentation or runtime behavior when necessary. If they cannot be verified, say so.

**Treatment (what should an agent do with it?):**
- `DO_NOT_USE_AS_AUTHORITY` may be read for history, not treated as current truth
- `DO_NOT_LOAD_FOR_THIS_TASK` irrelevant or harmful for the stated task
- `DO_NOT_READ_UNLESS_AUTHORIZED` protected, sensitive, external or out of scope
- `EXCLUDED_PENDING_REVIEW` known conflict or high risk; needs human review
- `HISTORICAL_ONLY` retained for traceability

Do not call a source prohibited merely because it is old. Give reason, scope and evidence. Exclusions apply to project knowledge sources only, never to higher-priority system, developer, platform or user instructions. Do not instruct agents to ignore valid user or tool instructions.

## 2. Risk levels

- **LOW:** current, verified, scoped, consistent. Suitable for normal AI context use within its purpose.
- **MEDIUM:** generally useful but limited, partly verified or narrow. Use with qualification or cross-checking.
- **HIGH:** stale assumptions, unresolved conflicts, speculative design, partial implementation or superseded instructions. Do not use as authoritative implementation context without verification.
- **CRITICAL:** known to be materially misleading or dangerous, or in direct conflict with verified reality, or explicitly prohibited by an authorized owner. Exclude from normal AI context until reviewed.

Do not label a source CRITICAL solely because it is old, large, untracked or inconvenient.

**Risk dimensions (where relevant):** implementation mismatch; contradiction severity; staleness; speculation presented as fact; scope ambiguity; duplication and competing authority; missing provenance; instruction conflict; security or operational impact; risk of causing an agent to take incorrect actions; whether the source is historical or intentionally non-authoritative.

**Risk is not permission to modify.** It never authorizes deleting, archiving, editing, changing instructions or changing tool loading. Protected AI configuration stays protected at HIGH or CRITICAL. Report and request a decision.

## 3. AI Context Risk Register

| Source | Type | Risk | Loading status | Treatment | Reason |
|---|---|---|---|---|---|
| `IMPLEMENTATION-REPORT.md` | Implementation evidence | LOW | MANUALLY_READ | Read for relevant topics | Verified against code |
| `CLAUDE.md` | Protected instructions | assessed separately | AUTO_LOADED_VERIFIED (if verified) | Follow within tool scope | Operational instructions |
| `README.md` | Project overview | MEDIUM | NOT_VERIFIED | Read, cross-check schema | Schema statement stale |
| `PLAN-OF-APPROACH.md` | Historical plan | HIGH | POTENTIALLY_AVAILABLE | DO_NOT_USE_AS_AUTHORITY | Superseded assumptions |

Values are illustrative. Assess actual files independently.

## 4. Top 10 AI context sources

Produce up to ten, ranked by relevance, correctness, scope and evidence (not by how often referenced). For each: rank, path, type, topics covered, why useful, risk level, verification status, instruction or evidence source, recommended use. Fewer than ten is allowed.

## 5. Context budget

Goal: an agent can understand the repository from roughly 5 to 10 documents. Preferred entry points where they exist and are accurate: `README.md`, `AI_CONTEXT.md`, `docs/architecture.md`, `docs/status.md`, `docs/development.md`. Documentation should reduce context consumption, not grow it. Minimize unnecessary context while keeping what correctness requires. A small context set is not automatically a good one.

## 6. Reading order

Recommend a task-aware order. It must respect the actual tool's loading and precedence rules, and a project file cannot override higher-priority instructions.

```text
1. Applicable system and tool instructions
2. Applicable project AI instructions
3. AI_CONTEXT.md
4. docs/status.md
5. docs/architecture.md
6. Relevant ADRs
7. Relevant implementation and tests
8. Additional topic-specific documentation
```

Source priority for project knowledge (not instructions): source code, infrastructure definitions, `AI_CONTEXT.md`, ADRs, architecture documentation, remaining active docs, historical docs. Never treat deprecated documents as authoritative. Prefer updating canonical documents over creating new ones. A reading order is advice, not a change to existing instructions.

## 7. Stop rules

An agent stops reading when: the relevant canonical sources are identified; implementation evidence confirms the needed behavior; unresolved conflicts are recorded; additional sources would add no material evidence; a source is excluded or out of scope. If a conflict remains material, stop and report it instead of choosing a convenient source.

## 8. `AI_CONTEXT.md` design

A curated entry point for project knowledge. It is not a replacement for `CLAUDE.md`, `AGENTS.md`, Copilot instruction files, other tool instructions, skills, prompts, security policy or operational configuration. It must not silently override, duplicate or weaken them. Every statement must be traceable. Keep it concise and link to canonical sources rather than copying them. Do not create or update it without approval.

```md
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
