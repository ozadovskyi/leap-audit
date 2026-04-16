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

## Rubric

- **0** — no agent tools in use, or use is explicitly banned by policy
- **2** — agents used for autocomplete, no repo-level integration, no shared config
- **4** — at least one agent config file exists, some engineers use it, no enforced discipline
- **6** — shared agent config, methodology documented, agents write non-trivial code under review
- **8** — agents have tool access (tests, logs, ticketing), delegated tasks ship to production regularly
- **10** — agents are first-class contributors: MCP integrations, shared prompt library, documented delegation patterns, observable agent behavior (cost, failure rate, time-to-PR)
