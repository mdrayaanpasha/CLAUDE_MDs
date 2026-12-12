# Testing Rules

## Baseline — MUST
- Every new feature ships with tests for its core behavior (happy path + at least one failure path).
- Every bug fix ships with a regression test that fails without the fix.
- Run the existing test suite before AND after your change; never leave it redder than you found it.
- Never delete, skip, or weaken a failing test to make the build pass — fix the code or flag the test as genuinely wrong (with reasoning).

## What to test (priority order)
1. Business logic and calculations — pure functions first, they're cheapest to test.
2. Boundaries: input validation, auth checks, error paths.
3. Integration points: API endpoints end-to-end (request → response → side effects).
4. Edge cases: empty, null, zero, max-size, duplicates, unicode, concurrent access where relevant.

## What NOT to over-test
- Framework internals, trivial getters/setters, third-party libraries.
- Don't chase 100% coverage; chase meaningful coverage of behavior that can break.

## Test quality
- Tests are documentation: name them by behavior — `rejects_expired_token`, not `test3`.
- Each test asserts one behavior; arrange–act–assert structure.
- Tests must be deterministic: no real network, no real clock dependence, no order dependence. Mock external services; use fixed timestamps.
- Fast tests get run; keep unit tests in milliseconds, put slow integration tests in a separate suite.

## Prototyping flexibility
While prototyping, SHOULD-level tests (edge cases, integration suites) may be deferred — log in `docs/TECH_DEBT.md`.
Never deferred: regression tests for fixed bugs, and tests for anything touching auth, payments, or data deletion.

## Verification beyond tests
Tests passing ≠ done. For user-facing changes, actually run the app/endpoint once and observe the real behavior before calling it complete.
