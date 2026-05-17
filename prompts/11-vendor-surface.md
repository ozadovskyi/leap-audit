# 11 — Vendor surface

## The question

If a third-party vendor triples their price or goes down for 48 hours, what's the blast radius?

## What to look for

- Read `package.json` / `requirements.txt` / `go.mod` / `Cargo.toml`. How many dependencies? How many are transitive?
- SaaS surface: auth provider, payment processor, email sender, storage, analytics, error monitor, feature flags, LLM providers, vector DBs, CDN. Map the list.
- For each paid vendor: what's the monthly spend? Is there a second source?
- Vendor lock-in: are you using proprietary APIs or standard ones? (e.g., S3-compatible vs S3-only).
- Exit cost: if you had to move off vendor X in 30 days, what would it take?
- Concentration risk: is 80% of your infra on one cloud, one vendor, one account?

## Red flags

- Single-source dependency on a critical-path vendor with no migration plan.
- Credentials tied to a personal account rather than an org account.
- Vendor spend growing faster than revenue with no cost visibility.
- Dependencies months behind; some abandoned upstream.
- Critical data only retrievable via a vendor's UI — no API export.
- One-person relationship at the vendor holding the account together.

## Green flags

- Vendor list documented with role, spend, second-source, exit plan.
- Abstraction layer between your code and vendor specifics (e.g., `EmailProvider` interface, not direct Mailgun calls).
- Regular vendor review (quarterly) to prune or renegotiate.
- Critical data exportable via API on a schedule to cold storage.
- Dependency updates reviewed monthly.

## Output

Produce the vendor map. One paragraph on concentration and exit risk, score, justification.

## Library variant

For OSS libraries, "vendor surface" maps to the dependency and distribution surface:

- runtime dependency count (`dependencies`, not `devDependencies`)
- transitive dependency depth
- registry distribution (single registry vs multi-registry)
- dependency-audit cadence (Dependabot, Renovate, manual)

Library rubric bands:

- **0** — many runtime deps (>20), no audit
- **2** — moderate deps (10–20), no audit
- **4** — moderate deps (5–10), dependency updates routine
- **6** — few runtime deps (<5), single registry
- **8** — zero runtime dependencies and multi-registry distribution
- **10** — band 8 plus provenance attestation and a dependency-audit gate in CI

## Rubric

- **0** — no inventory of vendors, dependencies never updated, single-source on critical path
- **2** — vague awareness of vendor list, spend not tracked
- **4** — vendor list exists, spend tracked, lock-in not assessed
- **6** — exit plans for top 3 vendors, dependency updates routine
- **8** — abstraction layers in place, vendor reviews quarterly, second-source identified for critical services
- **10** — every critical vendor has a tested migration plan; data egress is automatic; dependency health is continuously monitored
