# Running the audit

A full audit is a 30–60 minute exercise on a real repo. It produces two artifacts:

1. **A scorecard** — 12 dimensions, 0–10 each, total out of 120.
2. **A report** — prioritized action plan, one red ticket per failing dimension.

Both go in the repo, not a Google Doc.

## Prerequisites

- The target repo cloned and reachable by your agent.
- An agent with file-read tools (Claude Code, Cursor, Windsurf, ChatGPT with connectors — anything with repo access).
- ~1 hour uninterrupted. The agent does the reading; you do the judgment.

## The flow

1. **Intake** — answer `prompts/00-intake.md` first. 7 questions, 5 minutes. This calibrates the rest of the audit (team size, stack, stage, recent incidents).
2. **Run each dimension** — feed `prompts/01` through `prompts/12` in order. Each prompt ends with a scoring rubric.
3. **Fill the scorecard** — `templates/scorecard.md`, one row per dimension, with the score and a one-line justification.
4. **Write the report** — `templates/report.md`. For every dimension scoring 6 or below, write a ticket: current state, proposed fix, estimated effort.
5. **Sign it** — the report is signed by the reviewing engineer and dated. No anonymous audits.

## Typical run with Claude Code

```bash
cd /path/to/target-repo

# Option A — sequential (one dimension at a time, highest fidelity)
for i in 00 01 02 03 04 05 06 07 08 09 10 11 12; do
  claude "Run prompts/$i-*.md from ~/code/leap-audit against this repo. \
          Produce the output block only; no commentary."
done

# Option B — batch (faster, shallower)
claude "Run every prompt in ~/code/leap-audit/prompts/ against this repo. \
        Fill in ~/code/leap-audit/templates/scorecard.md and report.md. \
        Save them to ./AUDIT-<today>.md and ./SCORECARD-<today>.md."
```

## Scoring consistency

The rubric at the bottom of each prompt is load-bearing. Do not score from vibes. If the rubric says "2 points: a CI pipeline exists and runs on every PR," and the repo has a CI pipeline that runs on every PR, that's 2 points. Not 1, not 3.

If a dimension doesn't apply (e.g., no frontend → drop frontend-specific questions in `prompts/09-documentation.md`), score it `N/A` and subtract 10 from the max. A 110/110 is still a full audit.

## Red flags (fail fast)

If any of the following are true, stop the audit and write the report early:

- No version control (exits the audit — this is not an AI-delivery problem)
- No tests at all (every dimension below 08 is automatically `0`)
- Credentials committed to the repo (security is `0`; fix now, not in the report)
- Last commit older than 6 months on a claimed-active project (scope problem)

## What this audit does NOT cover

- Product-market fit
- Team dynamics, hiring, culture
- Business model, pricing, GTM
- Infrastructure cost optimization beyond a sanity check
- Compliance (SOC 2, HIPAA, PCI) — separate engagement
- Data quality / data engineering — separate engagement

An engineering-delivery audit is one slice. Treating it as the whole assessment is a mistake.

## After the audit

The report is a plan, not a verdict. Three outcomes we see:

1. **Score ≥ 80 / 120** — the team runs it themselves. Maybe book a 60-minute debrief for the amber items.
2. **Score 50–79 / 120** — one to two fixable dimensions gate the rest. Typical Transformation-path entry.
3. **Score < 50 / 120** — the delivery flow needs a rebuild, not a refactor. Typical Factory-path or full replatform conversation.

If you want the human version, [leapagentic.io/audit](https://leapagentic.io#audit).
