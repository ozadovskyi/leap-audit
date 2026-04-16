# Leap Audit — Sample Report (fictional)

**Repo:** `acme-saas/platform`
**Auditor:** Jane Doe
**Date:** 2026-04-02

*This is a fictional worked example of a real report. Numbers and findings are illustrative.*

---

## Executive summary

Acme's platform scores **58 / 120** — functional for current scale but structurally unprepared for the next growth stage. The primary failure mode is that AI features were added as bolt-ons to a code-first team that never transitioned to spec-driven delivery; this shows up as low scores on spec coverage, agent integration, and AI ops hygiene simultaneously. Three quarters of remediation work is organizational (delivery flow), not technical.

## Scorecard

See [`scorecard.md`](./scorecard.md). Total: **58 / 120**.

| Dimension | Score | Band |
|-----------|------:|:----:|
| 01 Spec coverage | 2 | 🔴 |
| 02 Test suite as contract | 6 | 🟡 |
| 03 Agent integration | 3 | 🔴 |
| 04 Deploy cadence | 7 | 🟢 |
| 05 Observability | 6 | 🟡 |
| 06 Security posture | 7 | 🟢 |
| 07 Backlog as specs | 4 | 🟡 |
| 08 CI/CD pipeline | 6 | 🟡 |
| 09 Documentation | 5 | 🟡 |
| 10 Code ownership | 3 | 🔴 |
| 11 Vendor surface | 5 | 🟡 |
| 12 AI ops hygiene | 4 | 🟡 |

## Dimension-by-dimension (selected)

### 01 — Spec coverage · 2 / 10

**Current state.** There is no spec file in the repo. Architectural decisions live in a Notion workspace last meaningfully updated in September 2025. Three engineers interviewed described the core billing flow differently; the actual behavior was determined by reading `src/billing/compute.ts`.

**Impact if unfixed.** Every new hire costs a senior engineer a week to onboard to the billing flow. Every AI-generated PR in that area gets rejected because the agent has no ground truth to work from. The billing flow is the fastest-changing area of the product; drift between Notion and code widens weekly.

**Recommended action.** Move billing spec into the repo as `docs/specs/billing.md`, in LEAP's spec format. Single senior owner (Alex), 2 days of writing, one week of review. Acceptance: the three engineers interviewed can all describe the billing flow identically after reading it.

### 03 — Agent integration · 3 / 10

**Current state.** Cursor is used by 4 of 9 engineers. No shared config. No `CLAUDE.md`, `.cursor/rules`, or equivalent. Two PRs out of the last 50 were "substantially AI-authored"; both were merged without meaningful review. One engineer explicitly opts out of agent tooling and says they find the review burden from AI-written code "exhausting."

**Impact if unfixed.** AI leverage is concentrated in the fastest engineers who were already fast. The bottom-half of the team is falling further behind, not catching up. The one AI-skeptic engineer is right to be frustrated — current agent usage creates review debt without adding review capacity.

**Recommended action.** Adopt `safitudo/leap-skill` as the shared rules file. Pair-program one session per engineer with a senior guiding agent usage. Establish a "AI-authored PRs have 2 reviewers, one of whom runs the tests locally" policy for the next month. Review in 30 days.

### 10 — Code ownership · 3 / 10

**Current state.** Alex Chen has authored 71% of commits in the billing subsystem over the last 12 months and is the only approver on `CODEOWNERS` for that path. Payment processor integration has one author since 2023. Alex is currently on parental leave returning in 6 weeks.

**Impact if unfixed.** Billing cannot ship meaningful changes until Alex returns. An urgent fix during leave would require escalation that hasn't been rehearsed.

**Recommended action.** During the next 6 weeks: rotate two mid-level engineers through paired-review on existing billing PRs with Alex before leave ends. Document three historical decisions ("why we don't batch on Stripe day-of-month", "why we reconcile twice", "why refunds require manual approval") in the new `docs/specs/billing.md`. Acceptance: post-leave, any of three engineers can lead a billing PR review without Alex.

---

*(dimensions 02, 04, 05, 06, 07, 08, 09, 11, 12 would continue in the same format)*

---

## 30 / 60 / 90 plan

**Next 30 days (reds only):**

1. Write `docs/specs/billing.md` — owner: Alex pre-leave → reviewed by Mia / Raj
2. Adopt leap-skill, retire ad-hoc Cursor usage — owner: VP Eng
3. Rotate billing review ownership — owner: CTO

**Next 60 days (high-leverage ambers):**

4. Ticket template with acceptance criteria — owner: PM lead
5. Docs: fix setup steps + write runbook for billing reconciliation failures — owner: Raj

**Next 90 days (remaining ambers):**

6. Vendor map document — owner: CFO + VP Eng
7. AI ops evals for billing-related LLM flows — owner: Alex post-leave

## Fit with Leap Agentic engagement

Score 58 / 120 places this in the **Transformation** band. The primary intervention is organizational (spec discipline, agent enablement, ownership rotation) — exactly what the Transformation path delivers. Estimated scoped engagement: 3 months, $40k/mo, focused on billing + ownership rotation + agent enablement. Secondary intervention (AI ops eval framework) is a good 60-day follow-on.

## Signed

Jane Doe, 2026-04-02

---

*Audit methodology: [github.com/safitudo/leap-audit](https://github.com/safitudo/leap-audit).
Paid audits with human review: [leapagentic.io#audit](https://leapagentic.io#audit).*
