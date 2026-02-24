# Project Application Guide

## A) Goal of This Guide

This guide maps playbook standards to practical project setup decisions so you can apply the standards quickly and consistently. It does not replace detailed policy guides for security, testing, API design, performance, accessibility, or deployment.

## B) Project-Type Decision Matrix

| Decision Area | Consumer web app | Internal tool | Marketing site |
| --- | --- | --- | --- |
| Auth requirement | Usually required (roles and route protection) | Optional; required for sensitive operations | Usually not required |
| Database default | Supabase default; MongoDB when flexible schema is central | Supabase or MongoDB based on workflow/data shape | Usually no app DB; optional CMS/content source |
| API needs | Authenticated CRUD and workflow mutations | Operational and admin-focused endpoints | Minimal endpoints (forms/content integrations) |
| SEO requirements | Important for public routes | Low to moderate | High priority |
| Accessibility depth | Full keyboard/focus/semantic coverage | Strong baseline for usability | Strong baseline plus public-content rigor |
| Testing minimum | Unit + integration + required E2E critical flows | Unit + integration + required E2E for critical workflow | Unit + integration + required E2E for key conversion flow |
| Deployment risk focus | Auth/session correctness, DB integrity, rollback | Data integrity, permissions, rollback | SEO regressions, page performance, metadata correctness |
| Typical exclusions in v1 | Advanced analytics/reporting and deep admin tooling | Non-essential polish and broad integrations | Complex auth/data features unless explicitly required |

## C) What to Edit in SPEC (by project type)

### Consumer web app

- Emphasize `Auth & Authorization` with a complete role-action matrix.
- Define detailed `User Flows` for sign-up/sign-in and primary product loop.
- Complete `Caching & Revalidation Plan` for all mutation paths.
- Complete `Seed & Fixture Strategy` for reproducible local and test setup.

### Internal tool

- State whether auth is required and why in `Auth & Authorization`.
- Emphasize `Data Models` and operational flows in `User Flows`.
- Add strong failure behavior in `Non-Functional Requirements` (security/reliability).
- Include migration and rollback expectations in `Open Questions`/`Decisions Log`.

### Marketing site

- Emphasize content-centric routes and conversion flows in `User Flows`.
- Keep `Auth & Authorization` minimal or mark as not required.
- Prioritize `Non-Functional Requirements` for SEO, accessibility, and performance.
- Use `Caching & Revalidation Plan` for content freshness strategy.

## D) What to Edit in TASKS (by project type)

Reference `Project Profile` and `Task Scope Contract` in `templates/TASKS.md` when tailoring tasks.

### Consumer web app

- Keep: Setup, Auth & Users, Feature Areas, Testing & QA, Deployment.
- Prune: only non-applicable optional polish tasks.
- First 3 high-impact tasks:
  - Auth setup and protected routes
  - First core feature flow end-to-end
  - Error handling and test coverage for critical paths

### Internal tool

- Keep: Setup, Feature Areas, Testing & QA, Deployment.
- Prune: Auth & Users if the tool is local/single-user and auth is out of scope.
- First 3 high-impact tasks:
  - Data model + access workflow setup
  - Primary operator workflow end-to-end
  - Operational error states and rollback-safe data changes

### Marketing site

- Keep: Setup, UI & Polish, Testing & QA, Deployment.
- Prune: Auth & Users and DB sections unless explicitly required.
- First 3 high-impact tasks:
  - Core page templates and content routes
  - SEO metadata, sitemap, and robots configuration
  - Performance/accessibility validation on key pages

## E) Override Rules (Project-Level CLAUDE/AGENTS)

Use project-level overrides when:

- an additional approved library is needed for a known gap
- specific folders/files must be off-limits
- the project has known gotchas that can cause regressions
- the codebase needs project-specific naming/layout conventions

Keep global rules by default. Override only when there is a clear project need, and document the reason in the project-level file.

## F) Escalation Triggers

Escalate and explicitly document decisions when:

- backend complexity or independent scaling needs justify introducing a separate Express service
- migration risk includes destructive operations and requires decisions-log sign-off
- auth/authorization model changes require refreshing both `SPEC.md` and `TASKS.md`

## G) Anti-Patterns to Avoid

- Starting coding before `SPEC.md` and `TASKS.md` are decision-complete.
- Running a task without a filled `Task Scope Contract`.
- Adding infrastructure unrelated to the current task.
- Skipping seed/reset reproducibility for local debugging and test confidence.
