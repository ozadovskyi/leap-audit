# 03 — Agent integration

## The question

Is the AI a coworker with real access to the codebase, tests, and deploys — or is it a glorified autocomplete sidebar?

## What to look for

- Look for agent-specific config files: `.cursor/`, `.windsurf/`, `CLAUDE.md`, `.claude/`, `.aider/`, `.github/copilot-instructions.md`.
- Is there a **methodology file** (LEAP, spec-driven, test-first) the agent is instructed to follow? Or does each engineer prompt differently each time?
- Check for MCP servers configured: `.mcp.json`, `claude_desktop_config.json`, vault/DB/ticketing connections.
- Review recent PRs. How many were substantially written by an agent? How much human oversight vs rubber-stamping?
- Does the agent have access to tests? To logs? To production error monitoring? Or only to source code?

## Red flags

- No agent config files in the repo. Each engineer's setup is ad-hoc.
- Agent is used only for autocomplete / tab-completion. No task-delegation, no code review, no test generation.
- "We use Cursor" is the extent of the AI strategy.
- Agents can write code but can't run tests or check CI.
- No shared prompts or skill files — every engineer reinvents the prompt daily.
- Rejected AI-generated code that was merged anyway because "it passed tests" — with no review of whether the tests were sufficient.

## Green flags

- `CLAUDE.md` or equivalent at repo root, maintained, referenced by engineers.
- Shared prompt library or skill plugin (e.g., `safitudo/leap-skill`).
- Agent has read access to tests, production logs (via MCP or API keys scoped for read-only).
- Agent PRs go through the same review process as human PRs; reviewers comment as if the author was human.
- A documented "when to delegate to the agent" decision tree.

## Output

One paragraph, score, justification.

## AI-native product variant

If the target ships LLMs as part of its product (not just uses LLMs in development), keep the dim 03 / dim 12 boundary explicit:

- dim 03 — how the team's engineers use AI to build the product
- dim 12 — how the product's own AI features run in production

A team can score high on one and low on the other: a product can ship LLMs to users yet not use AI in its own development at all. When auditing an AI-native product, score both dimensions independently, and do not count "ships AI" as evidence for dim 03.

## Rubric

Dimension 03 sums 5 sub-scores of 0–2 each, total 0–10. Sub-divided so that partial adoption earns partial credit instead of collapsing to a single band.

### 03a — Agent guidance file

- **0** — no `CLAUDE.md` / `AGENTS.md` / `.github/copilot-instructions.md`
- **1** — file exists but minimal (commands only, no rules or methodology)
- **2** — file exists, maintained, with explicit code style and delegation guidance

### 03b — Editor/IDE agent configuration

- **0** — no `.cursor` / `.windsurf` / `.continue` / equivalent
- **1** — config exists but minimal
- **2** — config exists with custom rules or context files

### 03c — MCP or agent-tool integration

- **0** — no `.mcp.json` / `.vscode/mcp.json` / `.claude/settings.json`
- **1** — MCP config with one server
- **2** — multiple MCP servers configured

### 03d — Agent-driven CI workflow

- **0** — no agent-named workflows in `.github/workflows/`
- **1** — one agent workflow exists
- **2** — multiple agent workflows, or a methodology-enforcement workflow

### 03e — Delegation patterns and bot commits

- **0** — no bot commits, no documented delegation
- **1** — bot commits in the last 90 days, or documented delegation (not both)
- **2** — bot commits in the last 90 days and documented delegation guidance
