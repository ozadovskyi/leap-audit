# 04 — Deploy cadence

## The question

How long does it take for a merged PR to reach production? How often does production get new code? And is that cadence a deliberate choice or an accident?

## What to look for

- Check deploy automation: GitHub Actions, GitLab CI, CircleCI, Vercel, Fly.io, Render, custom scripts in `deploy/`, etc.
- `git log --oneline --since='30 days ago' | wc -l` vs count of production deploys in the last 30 days. Ratio matters.
- Look for manual deploy gates ("deploy steps" in a wiki, Slack messages asking "who can deploy?", "wait for QA").
- Examine branching: trunk-based or long-lived release branches?
- Check rollback mechanism: blue/green, feature flags, canary, or "we redeploy the previous commit and hope."
- Look at feature-flag usage: LaunchDarkly, GrowthBook, Unleash, homegrown. Are flags cleaned up after rollout?

## Red flags

- Production hasn't been deployed in more than 2 weeks on a claimed-active project.
- Deploys require specific people ("only Alex can deploy").
- Rollbacks take more than 30 minutes and require engineering coordination.
- Deploy steps live in a Google Doc or someone's head.
- "We don't deploy on Fridays" as an unexamined policy rather than a calibrated risk decision.
- Feature flags never cleaned up; 50+ dead flags in the codebase.

## Green flags

- Every merge to `main`/`master` deploys to production automatically (or to staging → production on schedule).
- Time-to-prod under 30 minutes measured from merge.
- Rollback is a single command or a single click.
- Feature flags have owners and expiration dates.
- Deploy failures alert the right people without coordination overhead.

## Output

Measure: how many deploys in the last 30 days? Time from merge to prod for the median PR? One paragraph, score, justification.

## Rubric

- **0** — no automated deploy, production updated manually
- **2** — CI/CD exists but requires manual approval/kickoff, deploys once a week or less
- **4** — automated deploys on merge but long cycle (hours), unclear rollback
- **6** — merge-to-prod under 1 hour, documented rollback
- **8** — daily deploys, merge-to-prod under 30 minutes, feature flags used for de-risking
- **10** — continuous deployment, multiple daily deploys, sub-5-minute rollback, observable deploy health
