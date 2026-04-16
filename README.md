# leap-audit

> A diagnostic prompt bundle + scorecard for assessing AI-delivery readiness across 12 engineering dimensions.
>
> **The same audit [Leap Agentic](https://leapagentic.io) runs for paying clients at $500. Open-sourced so you can run it yourself — with any agent — for free.**

## TL;DR

- 12 prompts covering spec coverage, test-as-contract, agent integration, deploy cadence, observability, security, backlog hygiene, CI/CD, documentation, ownership, vendor surface, AI-ops hygiene
- Works with **any agent** — Claude Code, Cursor, Windsurf, ChatGPT with repo access
- Ships a blank **scorecard template** (12 dimensions × 0–10 scale)
- Ships a blank **report template** (prioritized action plan)
- One fictional worked example in `examples/`

## Why this exists

The [MIT GenAI Divide report](https://www.anthropic.com/) says **95% of enterprise GenAI pilots never reach production.** The failure mode is rarely the model — it's the delivery flow around it: brittle specs, handoff-dependent tests, agents wired as assistants instead of as owned executors, no deploy cadence, no observability.

You don't need a $500K Deloitte engagement to diagnose this. You need a checklist that knows what to look for and a writeup format that's actionable.

That's `leap-audit`.

## How to run it

### Option 1 — DIY, any agent, any repo

```bash
git clone https://github.com/safitudo/leap-audit.git
cd leap-audit

# Point your agent at the prompts directory + your target repo.
# Example (Claude Code):
claude "Run the full audit in prompts/ against this repo. \
        Output filled scorecard.md + report.md using the templates/."
```

That's it. 12 prompts run, scorecard gets filled, report gets written. ~30 minutes on a real repo.

### Option 2 — Book the paid version

$500, 7-day turnaround, a human reads the repo and writes the report. Signed scorecard + 60-minute debrief. [leapagentic.io/audit](https://leapagentic.io#audit).

**Why pay when it's open source?** Because a human who has run this 50× spots the patterns the prompts miss. The prompts are the floor, not the ceiling.

## The 12 dimensions

| # | Dimension | What it measures |
|---|-----------|------------------|
| 01 | [Spec coverage](./prompts/01-spec-coverage.md) | Is there a written spec? Is it the source of truth? |
| 02 | [Test suite as contract](./prompts/02-test-suite-contract.md) | Do tests describe behavior, or mirror implementation? |
| 03 | [Agent integration](./prompts/03-agent-integration.md) | Is the AI a coworker or a glorified autocomplete? |
| 04 | [Deploy cadence](./prompts/04-deploy-cadence.md) | Time from PR to prod. Batch size. |
| 05 | [Observability](./prompts/05-observability.md) | Can you see what the system is doing in production? |
| 06 | [Security posture](./prompts/06-security-posture.md) | Secrets, auth, input validation, dependency health. |
| 07 | [Backlog as specs](./prompts/07-backlog-as-specs.md) | Does a ticket describe the change or the implementation? |
| 08 | [CI/CD pipeline](./prompts/08-ci-pipeline.md) | Build reliability, rollback speed, environment parity. |
| 09 | [Documentation](./prompts/09-documentation.md) | Is the README enough to onboard? When was it last edited? |
| 10 | [Code ownership](./prompts/10-code-ownership.md) | Bus-factor per subsystem. Who holds the keys? |
| 11 | [Vendor surface](./prompts/11-vendor-surface.md) | Third-party dependencies, SaaS lock-in, exit cost. |
| 12 | [AI ops hygiene](./prompts/12-ai-ops.md) | Prompt storage, model selection, cost observability, fallback paths. |

## Scoring

Each dimension scored 0–10 with a traffic-light band:

- **0–3** red — active risk, ship a fix this quarter
- **4–6** amber — functional but not durable, plan a fix this half
- **7–10** green — fit for purpose, revisit annually

Total is out of 120. Numbers are only useful with the report attached.

## What good looks like

A passing audit isn't 120/120. A passing audit is:

- every red dimension has a written remediation ticket in the backlog
- every amber dimension has a stated owner and a target review date
- the report is signed by the reviewing engineer and dated
- the scorecard and report live in the repo, not in a Google Doc

We've never seen a repo score above 95/120 on first audit. We've seen repos score above 95 after the second pass.

## License

[MIT](./LICENSE) — fork it, modify it, run it on client repos, charge for it, rebrand it. We don't care. The LEAP thesis is that the method is the moat, not the prompts.

## Part of the LEAP toolkit

- [safitudo/leap](https://github.com/safitudo/leap) — the framework hub
- [safitudo/leap-skill](https://github.com/safitudo/leap-skill) — Claude Code plugin
- [safitudo/leap-ops-stack](https://github.com/safitudo/leap-ops-stack) — ops setup kit
- [safitudo/semver-leap](https://github.com/safitudo/semver-leap) — flagship proof (5,632/5,632 tests)
- [safitudo/meeting-transcriber](https://github.com/safitudo/meeting-transcriber) — OBS + Deepgram pipeline
