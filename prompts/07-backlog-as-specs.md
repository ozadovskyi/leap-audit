# 07 — Backlog as specs

## The question

Does a ticket describe the **change** (what the user will see, what will be true after this ships) or the **implementation** (which file to edit, which method to add)?

## What to look for

- Pull 20 recent closed tickets from the backlog. Read them.
- Categorize each:
  - **Change-oriented** — "Users can export their data as CSV." Success criteria are observable.
  - **Implementation-oriented** — "Add `export_csv` method to `UserService`." Success criteria are "the method exists."
  - **Bug** — "Fix X"; these are fine in either style but should state the symptom.
- Check for: acceptance criteria, explicit done-criteria, linked spec sections, screenshots/mocks, rollout plan.
- Is there a template? Do people fill it in? Or is the title the entire ticket?

## Red flags

- Tickets are one-line titles with no body.
- "See figma" or "see Slack thread" with no captured context.
- Spec lives in the ticket and gets lost when the ticket closes.
- No distinction between epics and tasks; 30-day work items.
- Tickets reopened because "the real requirement was different."

## Green flags

- Every ticket has acceptance criteria that can be checked as done/not-done.
- Tickets reference spec sections or schemas.
- Bug tickets name the symptom, not the suspected cause.
- Templates for different ticket types (feature, bug, chore, spike).
- Large work is broken into shippable units (≤ 1 week each).

## Output

Of 20 recent tickets, how many were change-oriented vs implementation-oriented? Quote two examples. Score + justification.

## Rubric

- **0** — no backlog tool, or backlog is Slack messages
- **2** — backlog exists, tickets are one-liners without criteria
- **4** — tickets have descriptions, mixed change vs implementation framing
- **6** — most tickets are change-oriented with acceptance criteria
- **8** — tickets are treated as mini-specs, linked to product spec, include rollout plan
- **10** — tickets are disposable — the spec lives in the repo, tickets are pointers to it; every ticket is an observable change with acceptance criteria
