# Testing Guide

> Testing is required work, not optional cleanup. This guide consolidates the testing standards used across the playbook.

---

## Overview

We use three testing levels:

- **Unit tests** for pure logic and isolated business rules
- **Integration tests** for API handlers, auth boundaries, and database behavior
- **E2E tests** for real user flows in a browser

Use the lowest level that can confidently verify behavior, then add higher-level tests for critical paths.

---

## Unit Tests

- Scope: pure functions, utilities, and service-layer logic
- Tooling: **Vitest**
- Mock external dependencies (network, DB, third-party APIs)
- Keep tests deterministic and fast

---

## Integration Tests

- Scope: API route handlers, auth boundaries, and database interactions
- Validate real behavior over mocked behavior where practical
- Cover both happy path and failure cases for each endpoint/flow
- Ensure auth and authorization checks are enforced

---

## E2E Tests

- Tooling: **Playwright**
- Required coverage: auth flow (sign up, sign in, sign out) and the single most critical user flow for the project (defined in `SPEC.md`)
- Run E2E against an environment that mirrors production behavior

---

## Minimum Bar Per Task

- Minimum per task: **1 happy path test + 1 failure path test**
- A task is not done until both exist and pass

---

## Test File Naming

- React component tests: `[name].test.tsx`
- Everything else (utils, hooks, services, API routes): `[name].test.ts`

---

## PR/Commit Gate

Before marking a task done:

- All tests pass
- `tsc --noEmit` passes
- Lint passes

---

## What Not to Test

- Internal implementation details
- Private/internal state transitions that users never observe
- Third-party library internals
