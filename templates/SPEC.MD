# Project Spec

> Fill this out before writing any code. The more complete this is, the less back-and-forth you'll have with the AI. Delete sections that don't apply, but don't skip sections just because they're hard to answer — those are usually the most important ones.

---

## Overview

**Project name:**

<!-- What is this called? -->

**One-line description:**

<!-- Describe it in one sentence as if explaining to a stranger. -->

**Project type:**

<!-- Consumer web app / Internal tool / Marketing site / Other -->

**Stack:**

<!-- Confirm or override the global stack here. e.g. "Global stack applies" or "Using Supabase instead of MongoDB for this one because..." -->

---

## Problem & Purpose

**What problem does this solve?**

<!-- Be specific. What is frustrating or broken today that this fixes? -->

**Who is the user?**

<!-- Describe the primary user. If internal tool, who uses it and how often? -->

**Why are we building this instead of using an existing tool?**

<!-- Forces you to justify the project. Skip if obvious. -->

---

## Core Features

> List only what's in scope for v1. Be ruthless. Everything else goes in "Out of Scope."

| #   | Feature | Description | Priority     |
| --- | ------- | ----------- | ------------ |
| 1   |         |             | Must have    |
| 2   |         |             | Must have    |
| 3   |         |             | Nice to have |

---

## Out of Scope (v1)

<!-- Explicitly list things you are NOT building in v1. This prevents scope creep and stops the AI from gold-plating. -->

-
-
-

---

## User Flows

> Describe the key paths a user takes through the app. Be sequential. These become your acceptance criteria.

### Flow 1: [Name, e.g. "Sign Up"]

1. User lands on...
2. User does...
3. System does...
4. User sees...

### Flow 2: [Name]

1.
2.

<!-- Add as many flows as needed. Every major feature should have a flow. -->

---

## Data Models

> Define the shape of your data before writing any code. Use TypeScript types or plain English.

```ts
// Example — replace with your actual models

type User = {
  id: string;
  email: string;
  createdAt: Date;
};

type[ModelName] = {
  id: string,
  // ...
};
```

**Database:** <!-- MongoDB / Supabase — and why for this project -->

---

## API / Routes

> List the key pages and API endpoints this project needs.

### Pages

| Route        | Description | Auth required? |
| ------------ | ----------- | -------------- |
| `/`          |             |                |
| `/dashboard` |             | Yes            |

### API Endpoints (if applicable)

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET    | `/api/`  |             |
| POST   | `/api/`  |             |

---

## Caching & Revalidation Plan

| Data Surface | Read Path | Cache Mode | Revalidation Trigger | Owner |
| ------------ | --------- | ---------- | -------------------- | ----- |
|              |           |            |                      |       |

Rules:
- Every mutation must specify how affected reads are refreshed.
- Use one explicit strategy per flow (e.g. revalidatePath, revalidateTag, query invalidation).
- If no caching is intended, state that explicitly.

---

## Auth & Authorization

**Auth required?** Yes / No

**Provider:** <!-- Supabase Auth / Clerk / NextAuth — see guides/security.md for approved list -->

**Roles:**
<!-- List every role in this system e.g. admin, member, viewer, guest -->

**Role-Action Matrix:**
<!-- For each role, list what they can and cannot do. Be explicit. -->

| Action | Admin | Member | Viewer | Guest (unauthenticated) |
|--------|-------|--------|--------|------------------------|
| View dashboard | ✅ | ✅ | ✅ | ❌ |
| Create post | ✅ | ✅ | ❌ | ❌ |
| Delete any post | ✅ | ❌ | ❌ | ❌ |
| Delete own post | ✅ | ✅ | ❌ | ❌ |

**Authorization rules:**
<!-- Key rules derived from the matrix above that must be enforced in code -->
- 
- 

**Note:** Deny by default — if a role is not explicitly granted an action above, it is denied.

---

## UI & Design

**Style direction:**

<!-- e.g. "Clean, minimal, dashboard-style" or "Marketing site, professional, dark mode" -->

**Key UI components needed:**

<!-- List shadcn/ui components or custom components you know you'll need -->

**Responsive?** Yes / No

<!-- If yes, which breakpoints matter most? Mobile, tablet, desktop? -->

---

## Third-Party Services

| Service | Purpose | Notes |
| ------- | ------- | ----- |
|         |         |       |

---

## Environment Variables

> List all env vars this project will need. Never put values here — just names and what they're for.

```
NEXT_PUBLIC_SUPABASE_URL=        # Supabase project URL
NEXT_PUBLIC_SUPABASE_ANON_KEY=   # Supabase anon key
# Add more below...
```

---

## Seed & Fixture Strategy

**Seed command:**
**Reset command:**
**Minimum baseline data required for development/testing:**
- 

Rules:
- Use synthetic data only (no real user data/PII).
- Keep seed data deterministic enough for reproducible tests.
- Document any environment prerequisites.

---

## Non-Functional Requirements

**Performance:**

<!-- Any specific load time, response time, or scale requirements? If none, write "standard" -->

**Security:**

<!-- Any specific concerns? e.g. "Handles sensitive user data", "Admin panel must be IP-restricted" -->

**Accessibility:**

<!-- e.g. "WCAG AA compliance required" or "Basic accessibility only" -->

---

## Open Questions

> Things you haven't decided yet. Don't leave these blank — they're risks. Try to resolve them before starting.

- [ ]
- [ ]

---

## Decisions Log

> Record key decisions made during the project and why. This is invaluable when you come back to it later.

| Date | Decision | Why |
| ---- | -------- | --- |
|      |          |     |

---

## Acceptance Criteria

> The project is done when all of these are true. Write these as testable statements.

- [ ] User can...
- [ ] System does...
- [ ] Error states are handled for...
- [ ] All core flows have passing tests
- [ ] No TypeScript errors
- [ ] No console.logs in committed code
