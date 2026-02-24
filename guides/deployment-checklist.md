# Environment & Deployment Checklist

> Run through this checklist before every production deployment. A task is not shipped until this list is complete.

---

## Environment Setup

### Local Development
- [ ] `.env.local` created with all variables from `.env.example`
- [ ] All required services running (database, auth provider)
- [ ] `npm run dev` starts without errors
- [ ] `tsc --noEmit` passes with no TypeScript errors
- [ ] All tests pass (`npm run test`)

### Environment Files
- [ ] `.env.example` is up to date with all variable names (no values)
- [ ] `.env` and `.env.local` are in `.gitignore`
- [ ] No secrets hardcoded anywhere in the codebase (`grep -r "sk-" .` etc.)
- [ ] All environment variables validated at startup via Zod schema

---

## Pre-Deployment Checklist

### Code Quality
- [ ] `tsc --noEmit` — no TypeScript errors
- [ ] `npm run lint` — no lint errors
- [ ] All tests passing — no skipped tests
- [ ] No `console.log` statements in committed code
- [ ] No commented-out code blocks left in
- [ ] No hardcoded URLs, IDs, or secrets

### Security
- [ ] All API routes are protected appropriately (auth checks in place)
- [ ] RLS enabled on all Supabase tables (if using Supabase)
- [ ] Environment variables set in hosting platform — not just locally
- [ ] `NEXT_PUBLIC_` variables reviewed — nothing sensitive exposed to browser
- [ ] CORS configured correctly for production domain
- [ ] No sensitive data logged

### Debugging Readiness (Pre-Deployment)
- [ ] API logs include requestId and route/action context
- [ ] 5xx responses include user-safe errorId
- [ ] Unhandled promise rejection logging verified

### Functionality
- [ ] All user flows from SPEC.md manually tested
- [ ] Error states tested — what happens when things fail?
- [ ] Empty states tested — what does the UI show with no data?
- [ ] Auth flow tested end-to-end (sign up, sign in, sign out, protected routes)
- [ ] Forms validated — required fields, error messages, edge cases
- [ ] Responsive layout checked on mobile, tablet, desktop

### Performance
- [ ] `next build` completes without warnings or errors
- [ ] No images missing `width`/`height` props (check build output)
- [ ] No missing `alt` attributes on images
- [ ] Heavy components are lazy loaded where appropriate

---

## Hosting Platform Setup (Vercel)

- [ ] Project connected to correct Git repository and branch
- [ ] All environment variables set in Vercel dashboard (Settings → Environment Variables)
- [ ] Variables scoped correctly: Production / Preview / Development
- [ ] Custom domain configured (if applicable)
- [ ] Build command confirmed: `next build`
- [ ] Output directory confirmed: `.next`

### Environment Variable Checklist for Vercel
> Approved auth providers: Supabase Auth, Clerk, NextAuth (see `guides/security.md`).

```
NEXT_PUBLIC_SUPABASE_URL          ← Production value
NEXT_PUBLIC_SUPABASE_ANON_KEY     ← Production value
SUPABASE_SERVICE_ROLE_KEY         ← Production value (server-only, no NEXT_PUBLIC_)
MONGODB_URI                       ← Production value (if using MongoDB)
CLERK_SECRET_KEY                  ← Production value (if using Clerk)
NEXTAUTH_SECRET                   ← Production value (if using NextAuth)
NEXTAUTH_URL                      ← Production domain URL
```

---

## Post-Deployment Smoke Test

Run these manually on the live URL immediately after deploying:

- [ ] Home page loads without errors
- [ ] Sign up flow works end-to-end
- [ ] Sign in flow works end-to-end
- [ ] Core feature (from SPEC.md) works as expected
- [ ] No browser console errors on key pages
- [ ] Network tab — no failed API requests on page load
- [ ] Check on mobile device or browser responsive mode

---

## Database

### Supabase Production Checklist
- [ ] RLS enabled on all tables
- [ ] RLS policies tested with a real user account (not service role)
- [ ] Database backups enabled in Supabase dashboard
- [ ] Service role key is NOT exposed in any client-side code
- [ ] Auth email templates customised (confirm email, reset password)

### MongoDB Production Checklist
- [ ] Production connection string uses a dedicated production cluster (not development)
- [ ] Database user has minimal required permissions (no DROP, no admin)
- [ ] IP allowlist configured in MongoDB Atlas (or set to Vercel's IP ranges)
- [ ] Indexes created for all queried fields
- [ ] Connection string stored in environment variable, never hardcoded

---

## Rollback Plan

Before every deploy, know how to roll back:

- **Vercel:** Deployments tab → select previous deployment → Promote to Production
- **Database migrations:** If you ran a migration, have a rollback script ready before deploying
- **Never run destructive database changes** (drop table, drop column) without a backup

---

## Ongoing Maintenance

Set a reminder to do these periodically:

- [ ] `npm audit` — check for security vulnerabilities (monthly)
- [ ] Update dependencies — especially security patches (monthly)
- [ ] Review Supabase / MongoDB usage and cost (monthly)
- [ ] Check error logs for recurring issues (weekly)
- [ ] Rotate secrets if any team member leaves or if a key is suspected compromised
