# 02 — Test suite as contract

## The question

Do the tests describe the system's behavior from the outside, or mirror the implementation from the inside? If you rewrote the entire codebase tomorrow, would the tests still make sense?

## What to look for

- Count tests: `find . -name "*.test.*" -o -name "*_test.*" -o -name "test_*" | wc -l`
- Read 10 random test files. For each: does the test assert **behavior** (input → output) or **structure** (internal methods called, implementation details)?
- Check for integration tests that exercise the system end-to-end versus mostly-mock unit tests.
- Inspect coverage reports if present. Look for patterns: is coverage concentrated in trivial getters, or in the actual business logic?
- Check CI — do tests run on every PR, and is a failing test a hard block?
- Look for tests that would survive a full rewrite: contract tests, golden-file tests, property-based tests, API integration tests.

## Red flags

- Tests pass 100% but production has recurring bugs in tested areas.
- Test code is longer than production code and full of mocks of internal classes.
- Test files are named after implementation files (`user-service.test.ts` tests the internals of `user-service.ts`) with no integration-level coverage.
- Snapshot tests as the primary assertion mechanism.
- CI tolerates flaky tests with retries instead of fixing them.
- "Skip this test, it's flaky" commits in recent history.

## Green flags

- Tests describe scenarios in plain language: `it('returns 409 when email already exists')`, not `it('calls findOneByEmail before insert')`.
- A dedicated `tests/integration/` or `tests/contracts/` directory with meaningful coverage.
- Tests survive architecture refactors (check git history for large refactor PRs — did the test files change a lot?).
- Failing tests block merge without exceptions.
- Property-based or fuzz testing on critical paths.

## Output

One paragraph on current state, score, justification.

## Rubric

- **0** — no tests, or tests exist but never run
- **2** — tests exist and run, but are mostly mock-heavy unit tests asserting internals
- **4** — mix of unit and integration tests, coverage is incidental
- **6** — behavior-focused tests with meaningful integration coverage on critical paths
- **8** — tests are treated as a contract, they survive refactors, flaky tests are fixed not skipped
- **10** — tests are the primary specification of behavior; new engineers can understand what the system does by reading them; they would remain valid after a full rewrite
