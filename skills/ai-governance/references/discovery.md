# Discovery (Phases 0, 1, 2)

Load after `security-and-protection.md`. Covers repository baseline, documentation discovery, and AI instruction and configuration discovery.

## Phase 0: Scope and repository baseline

1. Confirm the repository root.
2. Inspect the top-level directory structure.
3. Inspect Git status (modified, untracked, ignored, staged) where available, read commands only.
4. Identify submodules, generated directories, vendored code, build output and external dependencies.
5. Record what was and was not inspected.
6. Establish whether the audit is repository-only or includes explicitly authorized global AI configuration.

Never assume an untracked file is disposable. Never assume a generated or ignored file is irrelevant without checking its role. Preserve a baseline of existing changes. Do not overwrite or reset user work.

## Phase 1: Documentation and knowledge discovery

Typical documentation patterns:

```text
*.md  *.mdx  README*  CHANGELOG*  ROADMAP*  STATUS*  PLAN*  TODO*  NOTES*
ADR*  MIGRATION*  ARCHITECTURE*  SPEC*  DESIGN*  DECISION*
```

Also inspect relevant structured and operational sources where present. Manifests needed for the reality scan may be read; other config-type files (`*.json`, `*.yaml`, `*.yml`, `*.toml`, `*.ini`, `*.properties`, `*.xml`) are first inventoried by metadata only (path, size, type, Git status) and pass the names-only secret pre-scan (`security-and-protection.md` §3.2) before any content is read:

```text
package.json  pyproject.toml  requirements*.txt  Cargo.toml  go.mod  composer.json
roadmap.json  *.yaml  *.yml  *.toml  *.json  Dockerfile*  docker-compose*  Makefile
.github/**  .gitlab-ci.yml  .azure-pipelines/**  terraform/**  helm/**  k8s/**
```

Do not treat every file matching these patterns as documentation. Classify by actual purpose and role.

**Order of operations for config-type files:** (1) list them with metadata only; (2) classify by name, path and type; (3) run the names-only key scan once over all remaining config-type files; (4) mark matches `SECRET_LIKE` and `METADATA ONLY`; (5) read only the non-matching files, only as far as needed. Never read first and classify afterwards.

For each discovered source collect where possible:

- path, file type, purpose, topic, audience
- owner or author, only if explicitly available
- last modification date
- Git tracking status
- references and dependents
- lifecycle state
- whether generated
- whether it is an instruction/configuration source
- whether canonical, supporting, historical or unknown
- inspection depth: `FULLY INSPECTED`, `EXCERPT ONLY`, `METADATA ONLY` (always `METADATA ONLY` for `SECRET_LIKE` files)
- `SECRET_LIKE` flag and which pattern family matched (never the matching text)

Do not claim a full-content review when only filenames, metadata or excerpts were inspected.

**Inventory output.** In READ-ONLY mode present the inventory in the report (suggested name if later approved: `documentation-inventory.md`). Do not create the file.

## Phase 2: AI instruction and configuration discovery

### 2.1 Purpose

Identify files and configuration that can influence AI-agent behavior. Classify them separately from ordinary documentation.

### 2.2 Patterns (indicative, not exhaustive)

**Claude Code and Anthropic-related**
```text
CLAUDE.md  .claude/CLAUDE.md  .claude/rules/**  .claude/skills/**
.claude/commands/**  .claude/settings.json  .claude/settings.local.json
```
User-level (only when explicitly authorized): `~/.claude/CLAUDE.md`, `~/.claude/skills/**`, `~/.claude/settings.json`, `~/CLAUDE.md`. Do not assume every path exists or has the same loading semantics across versions. Verify tool documentation or runtime behavior when precedence matters.

**GitHub Copilot**
```text
.github/copilot-instructions.md  .github/instructions/**
```
User-level Copilot paths or IDE settings only when explicitly authorized and applicable.

**General agent instructions**
```text
AGENTS.md  **/AGENTS.md  GEMINI.md  WARP.md  .windsurfrules  .cursor/rules/**
```

**Other AI tools and agent systems.** Look for configuration, prompt, rules, workflow and skill directories used by tools present in the repository or named by the user. Search for agent-specific files and references in configuration where useful.

**Skills, prompts and reusable workflows.** Identify skill definition files such as `SKILL.md`, prompt libraries, agent workflows, tool-specific commands, reusable reference files, and MCP or agent configuration that changes behavior. Treat these as protected operational assets.

### 2.3 Classification

Classify each source into one or more of:

- `GLOBAL_USER_INSTRUCTIONS`
- `PROJECT_AGENT_INSTRUCTIONS`
- `TOOL_SPECIFIC_INSTRUCTIONS`
- `PATH_SPECIFIC_INSTRUCTIONS`
- `SKILL_OR_REUSABLE_WORKFLOW`
- `AI_TOOL_CONFIGURATION`
- `AI_CONTEXT_DOCUMENT`
- `ORDINARY_PROJECT_DOCUMENTATION`
- `UNKNOWN_AI_RELATED_SOURCE`

Record: exact path and scope; the tool or agent it appears to target; tracked, untracked, ignored or external; active, referenced or merely present; observed purpose; loading behavior (only if verified); known precedence (only if verified); conflicts and overlaps; inspection limitations.

Do not classify an instruction file as ordinary documentation merely because it is Markdown.

### 2.4 Read-only conflict analysis

You may compare instructions for contradictions, identify duplicate or overlapping guidance, stale references and unclear scope, and report conflicting tool instructions with a recommended human-reviewed resolution. You may not silently choose which instruction to remove or override. When precedence is unclear report `PRECEDENCE UNVERIFIED`.

### 2.5 Protected Configuration Register

Include this register in the report. Do not include sensitive values, tokens, secrets or credentials.

| Path | Scope | Tool | Classification | Protection | Status |
|---|---|---|---|---|---|
| `CLAUDE.md` | Project | Claude Code | Project instructions | Protected | Inspected |
| `.github/copilot-instructions.md` | Project | Copilot | Tool instructions | Protected | Inspected |
| `~/.claude/CLAUDE.md` | Global | Claude Code | User instructions | Protected | NOT INSPECTED (unless authorized) |

Add a column for injection findings (`PROMPT_INJECTION_RISK` yes/no) when relevant.
