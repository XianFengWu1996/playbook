# Data Migrations Guide

> Data migrations are high-risk operations. Plan them, review them, and execute them with rollback ready.

---

## Core Principle

- Never run a destructive migration without a backup and a rollback plan.

---

## Supabase Migrations

- Use Supabase CLI migration files only.
- Never edit production schema manually in the Supabase dashboard.
- Every migration must be reviewed before it is run.
- Every migration file must include a rollback SQL script alongside it.

---

## MongoDB Migrations

- Write idempotent migration scripts (safe to run multiple times).
- Support a `--dry-run` flag for previewing changes without applying them.
- Store migration history in a `_migrations` collection.

---

## Before Running Any Migration

- Take a backup.
- Test the migration in staging first.
- Confirm rollback scripts are ready and verified.
- Schedule execution during a low-traffic window.

---

## Destructive Operations Checklist

The following always require explicit sign-off recorded in the project decisions log:

- Dropping a table or collection
- Removing a column or field
- Renaming any table, collection, column, or field

---

## Rollback Procedure

1. Stop the deployment or disable the affected rollout path.
2. Run the migration rollback script.
3. Verify data integrity and application behavior.
4. Investigate root cause before attempting migration again.
