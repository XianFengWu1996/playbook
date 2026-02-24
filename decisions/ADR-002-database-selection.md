# ADR-002: MongoDB vs Supabase — Database Selection Criteria

**Date:** 2026-02-21
**Status:** Accepted

---

## Context

We work across different project types — some with complex, flexible data structures, others with simple relational data and a need for built-in auth. Rather than defaulting to one database for everything, we established criteria for choosing between MongoDB and Supabase on a per-project basis.

## Options Considered

### Option 1: MongoDB (via Mongoose) for everything

**Pros:**

- Flexible schema handles any data shape
- Familiar across all project types
- No need to think about which DB to use

**Cons:**

- No built-in auth — need to implement separately every time
- Relational data becomes awkward (manual joins, denormalization)
- More setup overhead for simple projects

### Option 2: Supabase (Postgres) for everything

**Pros:**

- Built-in auth saves significant setup time
- RLS provides security at the database level
- SQL is powerful for relational data
- Good dashboard and tooling

**Cons:**

- Rigid schema doesn't suit complex, evolving data models
- Migrations required for schema changes
- Can be constraining for projects with highly varied data shapes

### Option 3: Choose per project based on defined criteria

**Pros:**

- Right tool for the right job
- Both databases suit specific scenarios well

**Cons:**

- Adds a decision to make at project start
- Team needs to be comfortable with both

## Decision

Choose per project based on these criteria:

**Use MongoDB when:**

- Data structure is complex, nested, or varies between records
- Schema needs to evolve rapidly in early development
- High write throughput or time-series data
- The project is API-first with no need for built-in auth

**Use Supabase when:**

- Data is relational and predictable
- Auth is required (saves significant setup time)
- Row Level Security is a good fit for the access model
- The project is a simpler app where Postgres is a natural fit

**Default to Supabase** for new projects unless there's a clear reason for MongoDB.

## Consequences

- Every project's SPEC.md must explicitly state which database is used and why
- Both MongoDB (Mongoose) and Supabase setups are documented in `/stack/database.md`
- Switching databases mid-project is considered an architectural change and requires updating the relevant ADR

## Revisit When

- If a third database option (e.g. PlanetScale, Neon, DynamoDB) becomes compelling
- If one database consistently causes problems across multiple projects
- If project types change significantly (e.g. we start building real-time apps)
