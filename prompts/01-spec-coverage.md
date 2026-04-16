# 01 — Spec coverage

## The question

Is there a written specification that describes what the system is supposed to do — and is it the source of truth when engineers disagree?

## What to look for

- Look for `SPEC.md`, `ARCHITECTURE.md`, `CONTRACTS.md`, or similar at the repo root or under `docs/`.
- Search commit history for "update spec", "spec", "schema": recency matters. A spec last touched in 2023 for a 2026 product is a negative signal.
- Inspect code for inline reference to the spec ("see spec §4.2", "per the contract in...").
- Look for schemas (OpenAPI, JSON Schema, Protobuf, GraphQL SDL, TypeScript types exported as the API surface). Presence of a versioned schema is a strong positive.
- Compare the README's described behavior to a spot-check of actual code behavior. Drift = negative signal.

## Red flags

- Spec exists but is a wiki link, Confluence page, or Google Doc outside the repo.
- Spec exists but is last-touched more than 6 months ago on a claimed-active project.
- Two engineers describe "what the system does" differently when asked.
- Behavior is defined by reading the tests or the implementation.

## Green flags

- Spec is a Markdown file in the repo.
- Spec is referenced by pull requests ("updates spec §3 to allow X").
- Schemas are code-generated into client/server boundaries (API, DB, messaging).
- The README links to the spec within the first screen.

## Output

Write one paragraph describing the current state, followed by a score and a one-line justification.

## Rubric

- **0** — no written spec of any kind, behavior is oral tradition
- **2** — scattered docs in various tools (wiki, Notion, Drive), not versioned with code
- **4** — spec file exists in repo but out of date or incomplete
- **6** — spec file exists, current within a quarter, not referenced by PRs
- **8** — spec file exists, current, referenced by PRs, but not a strict source of truth on disagreements
- **10** — spec is the authoritative contract, schemas are generated from it, PRs that break the spec are rejected
