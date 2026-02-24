# Project-Level Agent Guidelines (Codex)

> This file extends the global AGENTS.md for this specific project. Rules here take precedence over the global file. Keep this short — only add what's different or additional for this project.

---

## Project Context

**Project name:**
**Project type:** <!-- Consumer web app / Internal tool / Marketing site -->
**Database:** <!-- MongoDB / Supabase — and why -->
**Auth provider:** <!-- Supabase Auth / Clerk / NextAuth / None -->

---

## Files to Read Before Starting

> Codex should read these files first, in order.

1. `AGENTS.md` (global, in dev-standards repo)
2. `SPEC.md` (this project)
3. `TASKS.md` (this project)

---

## Stack Overrides

> Only fill in what differs from the global AGENTS.md. Delete if global stack applies.

- Using `___` instead of `___` because...
- Additional approved library: `___` for `___`

---

## Project-Specific Conventions

-
-

---

## Off-Limits

> Files or folders Codex must never modify.

- Do not touch anything inside `/src/legacy`
- Do not change the schema of `___` without asking first
-

---

## Known Gotchas

> Quirks or context Codex needs to avoid breaking things.

-
-

---

## Task Completion Checklist

> Codex must confirm all of these before marking a task done.

- [ ] Feature works as described in TASKS.md
- [ ] Tests written and passing
- [ ] `tsc --noEmit` passes with no errors
- [ ] No files outside task scope were modified
- [ ] No new dependencies installed without approval
- [ ] Summary of changes provided
