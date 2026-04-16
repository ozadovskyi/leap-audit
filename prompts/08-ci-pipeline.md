# 08 — CI/CD pipeline

## The question

Does CI tell you the truth about production-readiness in under 10 minutes — or is it a 40-minute coin flip that engineers route around?

## What to look for

- Identify the CI provider (GitHub Actions, GitLab CI, CircleCI, Buildkite, self-hosted).
- Pipeline duration: median + p95. Fetch recent runs.
- What runs: lint, typecheck, unit tests, integration tests, end-to-end tests, build artifact, container image build, vulnerability scan, deploy?
- Environment parity: does CI run on the same image as production?
- Flaky-test tracking: is there a system for it, or silent retries?
- Merge gates: which checks are required? Any "allow admins to bypass" options in use?
- Secrets in CI: how are they injected? Scoped per environment?

## Red flags

- Pipeline takes more than 20 minutes.
- Engineers regularly merge with red CI because "it's flaky."
- `[skip ci]` used frequently.
- No environment parity — CI runs on Ubuntu, prod runs on Alpine, and bugs ship.
- No deploy artifact — CI runs tests but deploy rebuilds from scratch without the same guarantees.
- CI is green but production breaks on the same code — trust is broken.

## Green flags

- Pipeline under 10 minutes for the default branch.
- Every check is required; overrides are logged and rare.
- Flaky tests are quarantined and fixed within a week.
- Deploy uses the same artifact CI built — no rebuild-and-pray.
- CI running on container images that match production.

## Output

Fetch recent pipeline runs. Report median + p95 duration + pass rate. One paragraph, score, justification.

## Rubric

- **0** — no CI, or CI exists but is not required to pass for merge
- **2** — CI runs but is slow, flaky, frequently skipped
- **4** — CI runs reliably, covers lint + tests, not connected to deploy
- **6** — CI runs under 15 min, deploy uses CI artifact
- **8** — CI under 10 min, flaky tests triaged, required checks enforced
- **10** — CI is a trusted contract: green CI means production-deployable, sub-5-minute feedback on common errors, environment parity end-to-end
