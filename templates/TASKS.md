# Tasks

> Break work into small, focused tasks. Each task should be completable in a single AI session. If a task feels too big, split it. A task is not done until its tests are written and passing.

---

## How to Use This File

1. **Before starting a task**, paste the relevant section of `SPEC.md` into your prompt along with the task description
2. **One task per session** — don't ask the AI to do multiple tasks at once
3. **A task is done when:** the feature works, tests are written, no TypeScript errors, no broken existing functionality
4. **If a task is blocked**, move it to Blocked with a note — don't skip it silently
5. **Update this file as you go** — it's your source of truth for project progress

---

## Project Profile (Choose one)

- [ ] Consumer web app
- [ ] Internal tool
- [ ] Marketing site

Profile rules:
- Consumer web app: keep Auth, Feature Areas, Testing, Deployment sections.
- Internal tool: auth optional; prioritize data workflows and operational reliability.
- Marketing site: remove auth/database sections unless explicitly required; prioritize SEO, accessibility, performance, analytics.

---

## Status Legend

| Symbol | Meaning     |
| ------ | ----------- |
| `[ ]`  | Not started |
| `[~]`  | In progress |
| `[x]`  | Done        |
| `[!]`  | Blocked     |

---

## 🏗️ Setup & Infrastructure

> Do these first. Everything else depends on them.

- [ ] **Project scaffolding** — Init Next.js app with TypeScript, Tailwind, shadcn/ui
- [ ] **Folder structure** — Set up `/components`, `/lib`, `/hooks`, `/store`, `/services`, `/types` per global standards
- [ ] **Environment variables** — Create `.env.local` with all vars from SPEC.md, add `.env.example`
- [ ] **Database setup** — Initialize MongoDB / Supabase client and confirm connection
- [ ] **Auth setup** — Configure auth provider, protect routes, test sign in / sign out
- [ ] **Seed and reset workflow** — Add repeatable seed/reset commands and validate they work on a clean environment
- [ ] **Testing setup** — Install and configure Vitest + React Testing Library, write one smoke test to confirm it works

---

## Task Scope Contract (Required per task)

For each task, define this before coding:

- Scope files: exact files/folders allowed to change
- Required companion updates: tests, types, docs
- Out-of-scope files: explicit no-touch list
- Done evidence: test names and manual verification steps

---

## 🔐 Auth & Users

- [ ] **Sign up flow** — Form, validation, error states, success redirect
  - Tests: valid signup, duplicate email, missing fields, network error
- [ ] **Sign in flow** — Form, validation, error states, success redirect
  - Tests: valid login, wrong password, unregistered email
- [ ] **Sign out** — Button, session cleared, redirect to home
- [ ] **Protected routes** — Redirect unauthenticated users, preserve intended destination
- [ ] **Auth state in Zustand** — Store user session, expose throughout app

---

## 📋 [Feature Area 1]

> Replace with your first major feature from SPEC.md

- [ ] **[Task name]** — [done looks like...]
  - Scope files:
  - Required companion updates:
  - Out-of-scope:
  - Tests:
  - Done evidence:
- [ ] **[Task name]** —
  - Tests:
- [ ] **[Task name]** —
  - Tests:

---

## 📋 [Feature Area 2]

> Replace with your second major feature from SPEC.md

- [ ] **[Task name]** —
  - Tests:
- [ ] **[Task name]** —
  - Tests:

---

## 🎨 UI & Polish

> Do these after core functionality is working, not before.

- [ ] **Responsive layout** — Test and fix mobile, tablet, desktop breakpoints
- [ ] **Loading states** — Skeletons or spinners for all async operations
- [ ] **Empty states** — UI for when there's no data to show
- [ ] **Error states** — User-facing messages for all failure scenarios
- [ ] **Toast notifications** — Confirm actions, surface errors
- [ ] **Accessibility pass** — Keyboard navigation, aria labels, focus management

---

## 🧪 Testing & QA

- [ ] **Full test run** — All tests passing, no skipped tests
- [ ] **TypeScript check** — `tsc --noEmit` passes with no errors
- [ ] **Manual walkthrough** — Go through every user flow in SPEC.md manually
- [ ] **Error scenario testing** — Test what happens when things go wrong (network off, bad data, etc.)
- [ ] **Console check** — No console.logs, no warnings in browser console

---

## 🚀 Deployment

- [ ] **Environment variables** — All vars set in hosting platform
- [ ] **Build check** — `next build` passes with no errors
- [ ] **Deploy to staging** — Verify everything works in production environment
- [ ] **Deploy to production**
- [ ] **Smoke test live** — Walk through core flows on the live URL

---

## 🔁 Backlog

> Ideas and nice-to-haves that didn't make v1. Move here instead of expanding scope mid-project.

-
-

---

## 🚧 Blocked

> Tasks that can't proceed. Always include why and what's needed to unblock.

| Task | Blocked by | Since |
| ---- | ---------- | ----- |
|      |            |       |

---

## ✅ Done

> Move completed tasks here to keep the active list clean.

- [x]
