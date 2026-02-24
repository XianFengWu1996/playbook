# ADR-004: Testing Strategy — Tests Alongside Features

**Date:** 2026-02-21
**Status:** Accepted

---

## Context

Testing in AI-assisted development is frequently deferred. The common pattern is to build features quickly and treat tests as a "later" task that rarely happens. We needed a clear, enforced stance on when and how to write tests.

## Options Considered

### Option 1: Tests after features (deferred)

**Pros:**

- Faster to get features working initially
- Common default in AI-assisted workflows

**Cons:**

- Tests rarely get written — "later" becomes never
- Bugs compound over time without a safety net
- Refactoring becomes risky without test coverage
- AI frequently suggests deferring tests, making the problem worse

### Option 2: Test-Driven Development (tests before code)

**Pros:**

- Forces precise thinking about behavior before implementation
- Tests define the spec, code fulfills it
- Strongest guarantee of coverage

**Cons:**

- Higher upfront investment
- Can be harder to maintain momentum on fast-moving projects
- Requires discipline to not skip the step when moving quickly

### Option 3: Tests alongside features (same task, same session)

**Pros:**

- Tests get written while the context is fresh
- Feature is not marked done until tests pass — enforces the habit
- Balances speed with reliability
- Works well with the one-task-per-session workflow

**Cons:**

- Slightly slower per feature than deferred testing
- Requires discipline to not split tests into a separate task

## Decision

Tests are written alongside features in the same session. A feature is not done until its tests are written and passing. This is enforced by the TASKS.md format — every task includes a "Tests:" sub-item that must be checked before the task is complete.

The `CLAUDE.md` explicitly instructs the AI: "Do not suggest deferring tests. Do not say we can add tests later."

**Testing stack:**

- **Vitest** — unit and integration tests (fast, native TypeScript support)
- **React Testing Library** — component tests (test behavior, not implementation)

**What gets tested:**

- Every utility function and helper
- Every custom hook
- Every service function
- Key user flows in components (interactions, error states)
- Every API endpoint (happy path + error cases)

## Consequences

- Tests live in the same folder as the file they test
- CI should run tests on every push (when CI is set up)
- AI is instructed to write tests as part of every feature task — not in a separate task
- The "tests deferred" pattern from previous projects is explicitly rejected

## Revisit When

- If TDD becomes a more natural fit as the workflow matures
- If a different testing framework offers a significant advantage over Vitest
