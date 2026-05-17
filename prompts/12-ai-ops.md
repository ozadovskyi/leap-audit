# 12 — AI ops hygiene

## The question

If your product uses LLMs, agents, or any AI in the production path — is that part of the system observable, cost-controlled, and safe to change?

## What to look for

- Where are prompts stored? In code? In a prompt management tool (Helicone, Langfuse, PromptLayer, custom)? In comments?
- Model selection: hardcoded to one model, or configurable per feature?
- Versioning: are prompts versioned with the code, or are they edited in production UI with no git trail?
- Cost tracking: per-endpoint, per-feature, per-user? Any cost alarms?
- Eval suite: is there a regression test for LLM behavior? Golden responses, scoring functions?
- Fallback paths: what happens when the LLM provider is down, rate-limited, or returns garbage?
- Prompt injection defenses on user inputs reaching LLMs.
- Latency: P50/P99 on LLM calls? Caching for repeated queries?

If the product does NOT use LLMs in production, score this **N/A** and subtract 10 from the max.

## Red flags

- Prompts in production edited via a UI with no audit trail.
- One hardcoded model (`gpt-5`, `claude-opus-4-6`) with no abstraction.
- No cost tracking; spend discovered via a surprise bill.
- No evals — prompt changes ship untested.
- No fallback when LLM provider returns 5xx or rate-limits.
- LLM outputs concatenated into shell commands, SQL queries, or HTML without escaping.
- API keys shipped to client (mobile app, browser).

## Green flags

- Prompts live in the repo, versioned with code, reviewed in PRs.
- Model is a config value; feature flags allow A/B between providers.
- Cost dashboards per feature, alerts on overruns.
- Eval suite runs in CI.
- Graceful degradation: cache → older model → rule-based fallback → error.
- Output validation before using LLM output as code, SQL, shell, etc.
- Structured outputs (JSON schema, tool calls) preferred over free-form text.

## Output

Produce a list of LLM integration points. For each: prompt location, model, cost visibility, eval coverage, fallback. One paragraph, score, justification. Use N/A if no LLM in production.

## AI-native product variant

If the target ships LLMs as part of its product (not just uses LLMs in development), keep the dim 03 / dim 12 boundary explicit:

- dim 03 — how the team's engineers use AI to build the product
- dim 12 — how the product's own AI features run in production

A team can score high on one and low on the other: a product can ship LLMs to users yet not use AI in its own development at all. Score both dimensions independently; do not let strong product AI inflate dim 03.

## Rubric

- **0** — LLM in production, no prompt versioning, no cost tracking, no fallbacks
- **2** — prompts in code but no evals, no cost visibility
- **4** — prompts versioned, some cost tracking, no evals
- **6** — evals exist for critical flows, cost tracked, partial fallback
- **8** — prompts + evals + cost + fallback all in place, regression tests on prompt changes
- **10** — AI is observable like any other system: traced, evaluated, cost-attributed, A/B testable, with documented failure modes and degradation paths
