# 05 — Observability

## The question

When something breaks in production, can you see what happened within 10 minutes — or do you ship a commit-and-pray fix and wait for customers to stop complaining?

## What to look for

- Error monitoring: Sentry, Rollbar, Honeybadger, Bugsnag, Datadog APM, New Relic. Present and integrated?
- Logging: structured logs (JSON), log aggregation (Datadog, Loki, CloudWatch, BetterStack), or `console.log` scattered through code?
- Metrics: RED (Rate, Errors, Duration) per service? Product metrics (conversion, activation)?
- Tracing: OpenTelemetry, Honeycomb, Tempo, Datadog APM — or only application logs?
- Alerts: PagerDuty, Opsgenie, Slack webhooks. Who gets paged? Are alerts actionable or noisy?
- Dashboards: Grafana, Datadog, CloudWatch. Are there dashboards for the golden signals?

## Red flags

- No error monitor at all, or one that was added a year ago and nobody watches.
- Production bugs discovered by customer reports before the team sees them.
- `console.log` statements committed to production code.
- Alert fatigue: "we turn those off, they go off all the time."
- No on-call rotation or escalation path.
- Logs are not queryable — you SSH into boxes to `grep` log files.

## Green flags

- Error rate visible on a team dashboard.
- Logs structured, aggregated, searchable within 30 seconds of an event.
- On-call rotation with clear escalation and runbooks.
- Alerts tied to user-impacting signals, not CPU/memory thresholds.
- Latency SLOs tracked and reviewed monthly.

## Output

One paragraph, score, justification.

## Rubric

- **0** — no observability beyond `console.log` and ad-hoc SSH
- **2** — error monitor installed but ignored, or logs written but not aggregated
- **4** — error monitoring + log aggregation in place, dashboards partial
- **6** — structured logs, error monitor with triage workflow, metrics for golden signals
- **8** — full RED metrics, tracing on hot paths, on-call rotation with runbooks
- **10** — SLO-driven, alert noise under control, observability is a first-class citizen of every feature shipped
