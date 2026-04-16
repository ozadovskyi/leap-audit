# 06 — Security posture

## The question

Could you ship this to a skeptical enterprise buyer's security review without a rewrite?

## What to look for

- Secrets handling: `.env` in the repo, hardcoded keys, secrets in Slack messages, secret manager (Doppler, AWS Secrets Manager, 1Password, Vault)?
- Auth: session management, password hashing, OAuth, 2FA, token rotation. Custom rolled or battle-tested library?
- Input validation: Zod, Valibot, Joi, Pydantic, manual? Present on every external boundary?
- Dependency health: `npm audit`, `pip-audit`, Dependabot, Snyk. Are known CVEs being patched?
- Access control: who has prod credentials? Engineer offboarding process? Shared accounts?
- Data handling: PII, PCI, HIPAA, GDPR touchpoints. Encryption at rest, in transit. Data retention.
- AI-specific: prompt injection defenses on user inputs that hit LLMs? API keys server-side only? Rate limiting on LLM-proxying endpoints?

## Red flags

- Any credential committed to the repo, past or present (check `git log -p | grep -i "password\|secret\|api_key"`).
- Passwords hashed with MD5 or SHA-1.
- No input validation on API endpoints.
- Dependencies pinned to "latest" with no update cadence.
- Prod database credentials shared via Slack DM.
- LLM API keys exposed client-side.
- No dependency-audit step in CI.

## Green flags

- `.env.example` committed, `.env` in `.gitignore`, real secrets in a manager.
- Auth uses a mature library (Auth0, Clerk, Supabase Auth, NextAuth, Django auth).
- Zod/Valibot/Pydantic schemas on every external boundary.
- Dependabot PRs merged weekly.
- Documented offboarding runbook.
- Data classification documented; PII fields marked in schema.

## Output

One paragraph, score, justification. **If you find credentials in the repo, stop the audit and flag this immediately — do not proceed until they're rotated.**

## Rubric

- **0** — credentials in repo, no input validation, no dependency audits, off the shelf
- **2** — secret manager used inconsistently, some validation, dependencies months out of date
- **4** — secrets managed, validation on public endpoints, occasional security updates
- **6** — dependency audits automated, auth via mature library, validation on all boundaries
- **8** — threat model documented, regular dependency updates, security reviews on new features
- **10** — SOC 2 / ISO 27001 operational or close to it; prompt-injection defenses on LLM paths; documented incident response
