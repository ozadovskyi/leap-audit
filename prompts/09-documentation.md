# 09 — Documentation

## The question

Can a new engineer clone the repo and ship a meaningful change in their first week using only what's in the repo?

## What to look for

- README quality: setup steps, run steps, test steps, architecture overview, deploy overview. All present? All current?
- `CONTRIBUTING.md`: how to propose changes, code style, PR etiquette.
- `docs/` directory: what's in it? When was it last modified?
- Inline documentation on non-obvious code: why, not what.
- Runbooks for production incidents: in the repo or in a wiki?
- Onboarding doc or checklist for new engineers.
- `CHANGELOG.md` or equivalent release notes.

## Red flags

- README starts with "TODO: write this."
- Setup steps fail on a clean machine.
- `docs/` full of 2-year-old design docs, nothing current.
- Production runbooks in Confluence / Notion outside the repo.
- New-hire ramp time is measured in months, not weeks, because "you have to learn the codebase."
- Every engineer has their own informal doc stash.

## Green flags

- `git clone && make setup && make test` works on a fresh machine.
- Architecture diagram or doc that matches the code.
- Runbooks live in the repo, updated after every incident.
- `CHANGELOG.md` updated on every release.
- New engineers ship their first PR in week one.

## Output

Try to follow the README setup as if you were new. Report where it fails. One paragraph, score, justification.

## Rubric

- **0** — no README or out-of-date README, no onboarding artifact
- **2** — README exists, setup steps partial or broken
- **4** — README covers setup + basic run, architecture undocumented
- **6** — good README, partial `docs/`, onboarding takes 2 weeks
- **8** — comprehensive docs, new engineer ships in week one, runbooks current
- **10** — docs are the first thing touched when behavior changes; new engineers onboard themselves; runbooks are the system's memory of incidents
