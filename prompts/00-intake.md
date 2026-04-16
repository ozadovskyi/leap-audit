# 00 — Intake

Calibrates the rest of the audit. Answer these before running any other prompt.

## Questions

1. **Team size** — how many engineers commit to this repo in a typical month?
2. **Stack** — primary language, framework, hosting target (e.g., "Node + Next.js on Vercel", "Python + FastAPI on AWS ECS").
3. **Stage** — pre-revenue prototype / paying customers / scaled production / post-product-market-fit / legacy maintenance.
4. **Last incident** — date + one-line summary of the most recent production outage or data issue. "None" is a valid answer.
5. **Agent tools in use** — Cursor, Windsurf, Claude Code, Copilot, ChatGPT, Devin, none, other. Which ones, by how many engineers?
6. **Deploy frequency** — daily / weekly / sprint-end / on-demand / whenever-QA-signs-off / I-don't-know.
7. **The one thing you'd fix if you had one week** — open-ended, one sentence.

## Output

Produce a filled-in block of the 7 answers. Keep it under 200 words total. This output is consumed by every subsequent prompt, so be specific but terse.

## Rubric

This prompt is not scored. It feeds context into the scored dimensions.
