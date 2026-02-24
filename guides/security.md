# Security Guidelines

> Security is not an afterthought. These rules apply to every project. The AI must follow these by default — they do not need to be requested.

---

## Authentication

## Approved Authentication Providers
- Approved: Supabase Auth, Clerk, NextAuth
- Never implement credential or session auth logic from scratch
- The project SPEC.md must name one provider and explain why
- All stack and guide files reference this same approved list

- Never implement auth from scratch. Use one of the approved providers.
- Always verify sessions **server-side** — never trust client-supplied user IDs or tokens.
- Protect routes in `middleware.ts` — not with ad-hoc checks inside individual route handlers.
- Always use HTTPS — never send credentials over HTTP.
- Set secure, HttpOnly cookies for session tokens — never store tokens in localStorage.
- Implement session expiry — do not create indefinite sessions.

```ts
// ✅ Always verify server-side
const { data: { user } } = await supabase.auth.getUser()
if (!user) redirect('/login')

// ❌ Never trust client-supplied identity
const userId = req.body.userId // anyone can send anything here
```

---

## Authorization

- Never assume that being authenticated means being authorized.
- Check permissions for every action, not just on page load.
- Use Supabase RLS policies to enforce data access at the database level — not just in application code.
- Never expose admin or privileged endpoints without explicit role checks.
- Follow least privilege — users should only access what they explicitly need.

```ts
// ✅ Check authorization, not just authentication
if (post.userId !== user.id) {
  return NextResponse.json({ success: false, error: { message: 'Forbidden' } }, { status: 403 })
}
```

---

## Input Validation

- Validate **all** incoming data with Zod before it touches business logic or the database.
- Never trust request bodies, query params, URL params, or headers.
- Sanitize any user input that will be rendered as HTML to prevent XSS.
- Validate on the server — client-side validation is UX only, never a security boundary.

```ts
// ✅ Always validate with Zod first
const result = schema.safeParse(req.body)
if (!result.success) {
  return NextResponse.json({ success: false, error: { message: 'Invalid input' } }, { status: 400 })
}
```

---

## Secrets & Environment Variables

- Never hardcode secrets, API keys, or credentials in code.
- Never commit `.env` or `.env.local` — always in `.gitignore`.
- Always maintain a `.env.example` with all variable names but no values.
- Use `NEXT_PUBLIC_` prefix only for values safe to expose to the browser — everything else is server-only.
- Validate required env vars at startup and fail fast if any are missing.
- Rotate secrets immediately if they are ever accidentally committed.

```ts
// lib/env.ts — validate at startup
const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  SUPABASE_SERVICE_ROLE_KEY: z.string().min(1),
})
export const env = envSchema.parse(process.env)
```

---

## API Protection

- Rate limit all public-facing API routes to prevent abuse.
- Return generic error messages to clients — never expose stack traces, database errors, or internal details.
- Use consistent HTTP status codes: 400 (bad input), 401 (not authenticated), 403 (not authorized), 404 (not found), 500 (server error).
- Never return sensitive fields (passwords, tokens, internal IDs) in API responses.
- CORS: restrict allowed origins in production — never use `*` for authenticated APIs.

```ts
// ✅ Generic error to client, real error logged server-side
try {
  // ...
} catch (error) {
  console.error('[API /users POST]', error)
  return NextResponse.json(
    { success: false, error: { message: 'Something went wrong' } },
    { status: 500 }
  )
}
```

---

## Database Security

- Enable RLS on every Supabase table — no exceptions.
- Never use the Supabase `service_role` key client-side.
- Never construct database queries using raw string interpolation — use parameterized queries or ORM methods.
- Never expose MongoDB connection strings or Supabase service keys to the frontend.
- Restrict database user permissions — the app should not have DROP or schema-change permissions in production.

---

## Dependencies

- Do not install packages without checking they are actively maintained.
- Run `npm audit` periodically and address high/critical vulnerabilities.
- Avoid packages with few downloads or no recent updates for security-sensitive functionality.
- Pin major versions in `package.json` — avoid floating `*` versions.

---

## What to Never Do

- Never store passwords in plain text or with reversible encryption — use an approved provider, or bcrypt for validated credential-hashing flows.
- Never log passwords, tokens, or sensitive user data.
- Never expose internal error details, stack traces, or database errors to the client.
- Never trust the client to enforce access control.
- Never skip input validation because "it's an internal tool."
- Never commit secrets, even in a private repo.
