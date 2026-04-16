# 10 — Code ownership

## The question

If the engineer who wrote the core of this system quit tomorrow, how much damage would it do?

## What to look for

- `git log --format='%aN' | sort | uniq -c | sort -rn` — commit distribution per author. How concentrated?
- `git shortlog -sn --since='6 months ago'` — same for recent activity.
- For each major subsystem, run `git log` and identify the top author. How many subsystems have a bus-factor of 1?
- `CODEOWNERS` file: present? Used for review routing?
- PR review data: are PRs meaningfully reviewed, or rubber-stamped? Pair-programming in use?
- Slack channels or docs for "only person X knows" areas.

## Red flags

- One engineer is the top author on every subsystem.
- Bus-factor of 1 on security-critical code.
- PRs merged by the same person who wrote them, no review.
- "Ask Alex" as the answer to every question about subsystem Y.
- Long-gone engineers still appear as the last author on large files.

## Green flags

- Every subsystem has at least 2 recent contributors.
- `CODEOWNERS` routes reviews automatically.
- Pair-programming or mob-programming on critical features.
- Knowledge transfer sessions documented in the repo.
- PRs receive substantive reviews, not thumbs-up.

## Output

List the bus-factor-1 subsystems. One paragraph, score, justification.

## Rubric

- **0** — single contributor, no review process
- **2** — 2–3 engineers, informal review, heavy concentration
- **4** — active team, some subsystems bus-factor 1, CODEOWNERS missing
- **6** — CODEOWNERS in place, most subsystems have 2+ recent authors
- **8** — deliberate ownership rotation, knowledge transfer logged, reviews are substantive
- **10** — no single point of failure in any critical subsystem; documented knowledge-transfer is part of feature shipping
