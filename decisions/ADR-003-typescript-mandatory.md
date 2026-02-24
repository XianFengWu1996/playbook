# ADR-003: TypeScript as Mandatory Language

**Date:** 2026-02-21
**Status:** Accepted

---

## Context

We needed to decide whether to use TypeScript consistently across all projects or allow JavaScript where it seemed simpler. The decision affects every file we write and every AI-generated code block we accept.

## Options Considered

### Option 1: Always TypeScript

**Pros:**

- Catches errors at compile time, not runtime
- AI-generated code is significantly more reliable with types — the type system constrains what the AI can produce
- Easier to understand and modify code weeks or months later
- Refactoring is safer with type checking
- Better IDE support and autocomplete

**Cons:**

- More upfront setup
- Some third-party libraries have incomplete type definitions
- Can feel like overhead for small scripts or prototypes

### Option 2: JavaScript with JSDoc types

**Pros:**

- No compilation step
- Familiar to more developers

**Cons:**

- JSDoc types are verbose and less ergonomic than TypeScript
- Not enforced — easy to skip
- Less tooling support compared to TypeScript

### Option 3: JavaScript for small projects, TypeScript for large ones

**Pros:**

- Less overhead for quick projects

**Cons:**

- Projects grow — "small projects" become large ones
- Creates inconsistency across the codebase
- Harder to enforce as a team standard

## Decision

All application source code must be TypeScript (`.ts` / `.tsx`) — no exceptions. JS/MJS/CJS config files are allowed when required by the tooling ecosystem (e.g. `next.config.mjs`, `tailwind.config.js`). The benefits compound — type safety, better AI code generation, and easier maintenance — and the cost of enforcing it is low since Next.js supports TypeScript out of the box.

The `CLAUDE.md` rule "no `any` types without a comment explaining why" reinforces this — TypeScript only provides value if you actually use the types.

## Consequences

- All application source code is `.ts` or `.tsx`
- JS/MJS/CJS config files are allowed when required by tooling ecosystem (e.g. `next.config.mjs`, `tailwind.config.js`)
- `tsconfig.json` is always strict mode
- `any` types are a code smell and must be justified in a comment
- AI-generated code that uses `any` as a shortcut is rejected
- Shared types live in `/types` and are imported — never duplicated

## Revisit When

- If a specific project has a strong reason to use JavaScript (unlikely)
- If TypeScript tooling regresses significantly in quality
