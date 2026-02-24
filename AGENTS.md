# Global Development Standards (Codex)

> This file is the AGENTS.md equivalent of CLAUDE.md for OpenAI Codex CLI. It defines how we build across all projects. Read this before writing any code. A project-level AGENTS.md in the project root may override specific rules.

---

## References

> Codex should read these files for full context before starting any task.

- `stack/frontend.md` — frontend conventions and patterns
- `stack/backend.md` — backend conventions and patterns
- `stack/database.md` — database setup and usage patterns
- `guides/debugging.md` — debugging runbook and triage flow
- `guides/project-application.md` — how to apply standards by project type and what to customize
- `decisions/` — architecture decisions and why they were made
- `SPEC.md` (project root) — what this project does
- `TASKS.md` (project root) — current task and acceptance criteria

---

## Stack

### Frontend

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + shadcn/ui
- **State:** Zustand for global state
- **Forms:** React Hook Form + Zod
- **Data Fetching:** Server Components where possible, TanStack Query otherwise

### Backend

- **Simple projects:** Next.js API routes + Server Actions
- **Complex projects:** Node.js + Express as a separate service
- **Approved auth providers:** Supabase Auth, Clerk, NextAuth (see `guides/security.md`)
- Use the simplest option that fits. Do not over-engineer.

### Database

- **Complex / flexible data:** MongoDB with Mongoose
- **Simpler apps / need auth:** Supabase
- Always check project SPEC.md for which one applies.

---

## Code Style

- All application source code must be TypeScript (`.ts` / `.tsx`) — no exceptions
- JS/MJS/CJS config files are allowed when required by the tooling ecosystem (e.g. `next.config.mjs`, `tailwind.config.js`)
- No `any` without a comment explaining why.
- Named exports for components. Default exports only for Next.js pages and layouts.
- `async/await` over `.then()` chains.
- Co-locate component, types, and tests in the same folder.
- Descriptive variable names. No unexplained abbreviations.

---

## Error Handling

- Never silently catch errors. Handle or re-throw.
- Always show user-facing feedback when something fails.
- Route Handler and Server Action response contracts are defined in `guides/error-handling.md` under `Canonical Response Contracts`.

---

## Testing

- Tests are written alongside features in the same session — not after.
- Do not suggest deferring tests. Tests are part of the task definition.
- Use Vitest + React Testing Library.
- Test behavior, not implementation.
- React component tests: `[name].test.tsx`
- Everything else (utils, hooks, services, API routes): `[name].test.ts`

---

## Third-Party Libraries

- If something is failing after two attempts, stop and use a library.
- Do not spend multiple iterations building complex UI from scratch.
- Approved libraries: shadcn/ui Dialog, react-day-picker, React Hook Form, Zod, TanStack Table, Sonner, Lucide React.
- Do not install new dependencies without asking first.

---

## Behaviour Rules

1. Only touch files relevant to the current task.
2. Do not break existing functionality. Flag risks before making changes.
3. Do not install new dependencies without confirmation.
4. Always handle errors — never leave a failure path unhandled.
5. If something isn't working after two attempts, stop. Explain what failed and propose alternatives including third-party options.
6. Ask before making architectural decisions.
7. Write tests alongside code — not before, not after. Together.
8. Default autonomy for low-impact decisions: proceed without asking when the change follows existing project patterns (file placement, naming, small helper extraction, test placement, internal refactors with no behavior change).
9. Ask first only for high-impact decisions: new external service, database schema change, auth/authorization model change, cross-feature shared architecture changes.

---

## Never Do

- `any` types as a shortcut
- `console.log` in committed code
- Hardcoded secrets or API keys
- Unused imports or variables
- CSS outside Tailwind (except `globals.css`)
- Skip error handling
- Defer tests to a later task
- Change files outside the scope of the current task

---

## Codex-Specific Instructions

- When given a task, read `SPEC.md` and `TASKS.md` first before writing any code.
- Run `tsc --noEmit` after completing a task and fix any TypeScript errors before finishing.
- Run the test suite after completing a task and ensure all tests pass.
- If a task is ambiguous, ask a clarifying question before proceeding — do not assume.
- Prefer small, focused commits. One task = one logical change.
- Always summarise what you changed and why at the end of a task.
