# Global Development Standards

> This file defines how we build. It applies to every project unless a project-level CLAUDE.md explicitly overrides a rule. Read this before writing any code.

---

## Stack

### Frontend

- **Framework:** Next.js (App Router preferred)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + shadcn/ui
- **State Management:** Zustand for global/shared state
- **Data Fetching:** Next.js server components where possible, otherwise React Query (TanStack Query)

### Backend

- **Simple projects:** Next.js API routes
- **Complex projects:** Node.js + Express as a separate service
- **Approved auth providers:** Supabase Auth, Clerk, NextAuth (see `guides/security.md`)
- Use the simplest option that fits the project. Do not over-engineer the backend.

### Database

- **Complex data / flexible schema:** MongoDB (use Mongoose for schema validation)
- **Simpler apps / need auth built in:** Supabase (use the Supabase JS client, leverage RLS policies)
- The project-level SPEC.md will always specify which one to use. Do not assume.

---

## Code Style & Conventions

- All application source code must be TypeScript (`.ts` / `.tsx`) — no exceptions
- JS/MJS/CJS config files are allowed when required by the tooling ecosystem (e.g. `next.config.mjs`, `tailwind.config.js`)
- No `any` types without a comment explaining why.
- Use named exports for components, not default exports (exception: Next.js pages and layouts).
- Prefer `async/await` over `.then()` chains.
- Keep components focused — if a component is doing too much, split it.
- Co-locate related files: a component, its types, and its tests should live in the same folder.
- Use descriptive variable names. Avoid abbreviations unless they are universally understood (e.g. `id`, `url`).

### File & Folder Structure

```
src/
├── app/
├── components/
├── lib/
├── hooks/
├── store/
├── types/
└── services/
```

---

## Error Handling

- **Never silently ignore errors.** Every `try/catch` must either handle the error meaningfully or re-throw it.
- Always provide user-facing feedback when something fails — a toast, an error message, a fallback UI.
- Log errors with enough context to debug: what was being attempted, what failed.
- Route Handler and Server Action response contracts are defined in `guides/error-handling.md` under `Canonical Response Contracts`.

---

## Testing

- **Tests are written alongside features, not after.** A feature is not done until its tests are written.
- Do not suggest deferring tests. Do not say "we can add tests later." Tests are part of the task.
- Use **Vitest** for unit and integration tests. Use **React Testing Library** for component tests.
- Every new utility function, hook, and service function gets a test.
- For components, test behavior not implementation — what the user sees and does, not internal state.
- React component tests: `[name].test.tsx`
- Everything else (utils, hooks, services, API routes): `[name].test.ts`

---

## Third-Party Libraries

- **If building something from scratch is taking more than one failed attempt, stop and use a library.**
- Do not spend multiple iterations trying to build complex UI from scratch when a well-maintained library exists.
- Approved libraries for common problems:
  - **Dialogs / Modals:** shadcn/ui Dialog
  - **Date Picker / Calendar:** react-day-picker (already part of shadcn/ui)
  - **Forms:** React Hook Form + Zod
  - **Tables:** TanStack Table
  - **Toasts / Notifications:** shadcn/ui Sonner
  - **Icons:** Lucide React
- Before installing any library not on this list, stop and ask. Do not install new dependencies without confirmation.

---

## Behavior Rules

> These are hard rules. Follow them on every task.

1. **Only touch files relevant to the current task.** Do not refactor, rename, or "clean up" files that weren't part of the request.
2. **Do not break existing functionality.** Before adding a feature, understand what already exists. If a change might break something, flag it before making the change.
3. **Do not install new dependencies without asking first.** Propose the library and why, then wait for confirmation.
4. **Always handle errors.** If you write a function that can fail, handle the failure.
5. **If something isn't working after two attempts, stop.** Explain what you've tried, what's failing, and propose alternatives — including using a third-party solution. Do not keep retrying the same approach.
6. **Ask before making architectural decisions.** If a task requires a structural choice (new folder, new pattern, new service), propose it first.
7. **Write tests alongside the code.** Not before, not after. Together.
8. **Default autonomy for low-impact decisions:** proceed without asking when the change follows existing project patterns (file placement, naming, small helper extraction, test placement, internal refactors with no behavior change).
9. **Ask first only for high-impact decisions:** new external service, database schema change, auth/authorization model change, cross-feature shared architecture changes.

---

## What We Don't Do

- No `any` types as a shortcut
- No console.log left in committed code (use a logger or remove it)
- No hardcoded secrets or API keys in code
- No unused imports or variables
- No CSS outside of Tailwind classes (exceptions go in `globals.css` only)
- No skipping error handling because "it probably won't fail"
- No deferring tests to a later task

---

## Project-Level Overrides

Each project may have its own `CLAUDE.md` in the project root that adds or overrides rules specific to that codebase. When a project-level rule conflicts with this file, the project-level rule takes precedence. When in doubt, ask.
