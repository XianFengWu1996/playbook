# ADR-001: Next.js as Primary Frontend Framework

**Date:** 2026-02-21
**Status:** Accepted

---

## Context

We needed a React-based framework for building consumer web apps, internal tools, and marketing sites. The framework needed to support server-side rendering, API routes, and TypeScript out of the box, while minimizing the number of separate tools needed per project.

## Options Considered

### Option 1: Next.js (App Router)

**Pros:**

- Unified framework for frontend and backend (API routes + Server Actions)
- Server Components reduce client-side JavaScript significantly
- Strong TypeScript support out of the box
- Built-in routing, image optimization, font optimization
- Large ecosystem and community
- Vercel deployment is seamless

**Cons:**

- App Router has a learning curve compared to Pages Router
- Server vs Client Component distinction adds mental overhead
- Can be overkill for simple marketing sites

### Option 2: Vite + React (SPA)

**Pros:**

- Simpler mental model — just a React SPA
- Faster development server
- No server/client component distinction to worry about

**Cons:**

- No built-in SSR or API routes — need separate backend for any server logic
- Worse SEO out of the box
- More configuration required to get to feature parity

### Option 3: Remix

**Pros:**

- Strong data loading model
- Good progressive enhancement story

**Cons:**

- Smaller ecosystem than Next.js
- Less community resources and examples to draw from

## Decision

Next.js with the App Router. The ability to handle both frontend and simple backend needs in a single repo is the primary driver — it avoids needing to set up and deploy a separate backend for most projects. Server Components and Server Actions are a meaningful performance and architecture improvement once understood.

## Consequences

- All projects default to Next.js App Router unless there's a specific reason not to
- We use Server Components by default, Client Components only when needed
- Simple backends (CRUD, auth) live in the same repo as the frontend via API routes and Server Actions
- Complex backends that need to scale independently still use Node/Express as a separate service

## Revisit When

- If a project requires a non-React frontend (e.g. Vue, Svelte)
- If real-time requirements make a different architecture more appropriate
- If Next.js makes a breaking change that significantly impacts our workflow
