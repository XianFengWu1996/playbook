# Dev Standards Playbook

This repository is a reusable development standards playbook for solo projects. It provides conventions, decision records, and templates so AI-assisted work stays consistent across consumer web apps, internal tools, and marketing sites. Core standards live in `CLAUDE.md`, `AGENTS.md`, `stack/`, `guides/`, and `decisions/`.

## 10-Minute Quickstart

1. Choose a project type: consumer web app, internal tool, or marketing site.
2. Copy templates into your project:
   - `templates/SPEC.MD`
   - `templates/TASKS.md`
   - `templates/CLAUDE.md`
   - `templates/AGENTS.md`
3. Complete critical `SPEC` fields first:
   - project type
   - stack override decision
   - auth/authorization matrix
   - caching/revalidation plan
   - seed/fixture strategy
   - acceptance criteria
4. Complete `TASKS`:
   - select Project Profile
   - fill Setup tasks
   - fill Task Scope Contract for first task
5. Start execution workflow:
   - read project `AGENTS.md`
   - read project `SPEC.md` and `TASKS.md`
   - execute one task per session
6. Run done checks:
   - tests
   - typecheck
   - lint/build as applicable

## What Changes by Project Type

| Area | Consumer app default | Internal tool default | Marketing site default |
| --- | --- | --- | --- |
| Auth | Usually required with role-based authorization | Optional; add only if needed for sensitive workflows | Usually none unless gated content/admin is required |
| Database | Supabase by default; MongoDB when schema flexibility is central | Supabase or MongoDB based on workflow/data shape | Usually no app database; CMS/static content first |
| API surface | Moderate-to-large; authenticated app routes and mutations | Focused operational APIs and admin workflows | Minimal APIs; mostly content and form endpoints |
| SEO | Important on public pages and landing flows | Lower priority unless public docs/landing exists | High priority; metadata, sitemap, structured data |
| Testing emphasis | User flows, auth boundaries, critical mutations | Data correctness, permissions, operational error states | Rendering, performance, SEO/accessibility regressions |
| Deployment checks | Auth, DB, migrations, error handling, smoke tests | Permissions, data integrity, rollback readiness | Core Web Vitals, metadata, redirects, broken links |

Detailed adaptation rules are in `guides/project-application.md`.

## Common Adjustments

- Remove auth sections from `TASKS` when auth is truly not required.
- Keep or skip DB setup sections based on whether the project actually persists application data.
- Prioritize SEO and accessibility over API complexity for marketing-heavy projects.
- Keep Next.js-only backend by default; introduce Express only when independent scaling or backend complexity justifies it.

## Canonical References

- `CLAUDE.md`
- `AGENTS.md`
- `guides/project-application.md`
- `guides/testing.md`
- `guides/data-migrations.md`
- `guides/debugging.md`
