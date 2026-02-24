# Debugging Runbook

> Use this when behavior is wrong and root cause is unclear.

## 1) Reproduce First
- Do not patch before reproducing the bug.
- Record: expected behavior, actual behavior, exact steps, environment, and affected route/action.

## 2) Define Failure Boundary
- Identify whether failure is: UI, API route, server action, DB query, auth/authorization, or external service.
- Change only one boundary at a time while debugging.

## 3) Capture Evidence
- Add temporary, structured diagnostic logs (no secrets).
- Keep a short hypothesis log:
  - Hypothesis
  - Test performed
  - Result
  - Next hypothesis

## 4) Isolate With a Minimal Repro
- Reduce to the smallest failing case (single component/function/route).
- Prefer a failing test that proves the bug before fixing.

## 5) Fix + Guard
- Implement the smallest fix.
- Add/extend tests for:
  - one happy path
  - one failure path that matches the bug

## 6) Clean Up
- Remove temporary debug code.
- Document root cause and prevention note in TASKS.md under Done or Blocked history.
