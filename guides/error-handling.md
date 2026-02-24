# Error Handling & Logging

> Errors are inevitable. How we handle them determines whether users have a good experience and whether we can debug problems. These rules apply everywhere — client, server, and database.

---

## Core Principles

- **Never silently swallow errors.** An empty `catch` block is always wrong.
- **Fail loudly in development, gracefully in production.** Show stack traces locally, generic messages to users.
- **Log enough to debug.** When something breaks, the log should tell you what was attempted, what failed, and relevant context.
- **Never expose internals to users.** Stack traces, database errors, and internal IDs stay server-side.

---

## Canonical Response Contracts

These are the two response contracts used in this codebase. Do not mix them.

**HTTP API responses** (Route Handlers in /app/api/):
{ success: true, data: T }
{ success: false, error: { message: string, code?: string, details?: unknown } }

**Server Action responses** (internal, /actions/):
{ data: T | null, error: string | null }

The distinction is intentional:
- HTTP responses use `success` because they cross a network boundary and need to be unambiguous
- Server Actions use the simpler Result type because they are called directly in server/client components

Use typed helpers to enforce this:

```ts
// lib/api-response.ts
export const successResponse = <T>(data: T, status = 200) =>
  NextResponse.json({ success: true, data }, { status })

export const errorResponse = (message: string, status = 500, code?: string) =>
  NextResponse.json({ success: false, error: { message, code } }, { status })
```

---

## Operational Diagnostics Minimum

- Every API request should have a `requestId` (generated if missing).
- Error logs must include: `requestId`, route/action name, userId (if available), and error code/class.
- Client-facing 5xx responses should include a user-safe `errorId` for support/debug handoff.
- Never include secrets, tokens, raw credentials, or full PII in logs.

---

## Server-Side Error Handling

Every async function that can fail must use try/catch. No exceptions.

```ts
// ✅ Good — handles error, returns typed response
export async function POST(request: NextRequest) {
  try {
    const body = await request.json()
    const data = schema.parse(body)
    const result = await userService.create(data)
    return successResponse(result, 201)
  } catch (error) {
    if (error instanceof z.ZodError) {
      return errorResponse('Validation failed', 400, 'VALIDATION_ERROR')
    }
    logger.error('POST /api/users failed', { error })
    return errorResponse('Something went wrong', 500)
  }
}
```

**Status code guide:**
| Status | When to use |
|--------|------------|
| 400 | Invalid input / validation failed |
| 401 | Not authenticated |
| 403 | Authenticated but not authorized |
| 404 | Resource not found |
| 409 | Conflict (e.g. duplicate email) |
| 422 | Valid input but business logic rejected it |
| 500 | Unexpected server error |

---

## Client-Side Error Handling

- Every data fetch must handle loading, success, and error states.
- Never leave an error state unhandled — always show the user something meaningful.
- Use `try/catch` around Server Actions and async operations in Client Components.
- Show toast notifications for user-triggered actions (create, update, delete).

```tsx
// ✅ Good — handles all states
const { data, error, isLoading } = useQuery(...)

if (isLoading) return <Skeleton />
if (error) return <ErrorMessage message="Failed to load data" />
return <DataView data={data} />
```

```tsx
// ✅ Good — toast feedback on mutation
const handleSubmit = async (data: FormData) => {
  try {
    await createPost(data)
    toast.success('Post created')
  } catch (error) {
    toast.error('Failed to create post')
  }
}
```

---

## Result Pattern for Server Actions

Use a Result type for Server Actions to avoid throwing across the server/client boundary:

```ts
type Result<T> = { data: T; error: null } | { data: null; error: string }

// In the action
export async function createPost(input: CreatePostInput): Promise<Result<Post>> {
  try {
    const post = await postService.create(input)
    return { data: post, error: null }
  } catch (error) {
    logger.error('createPost failed', { error, input })
    return { data: null, error: 'Failed to create post' }
  }
}

// In the component
const result = await createPost(data)
if (result.error) {
  toast.error(result.error)
  return
}
toast.success('Post created')
```

---

## Logging

### What to Log
- **Errors:** Always. Include what was attempted, what failed, and relevant context (IDs, input shape — never passwords or tokens).
- **Warnings:** Things that are unexpected but not breaking.
- **Info:** Key lifecycle events (server start, DB connection established).
- **Debug:** Verbose detail for local development only — never in production.

### What Never to Log
- Passwords, tokens, API keys, or secrets
- Full request bodies that may contain sensitive data
- PII (email, phone, address) unless explicitly required and scrubbed

### Log Format
Always include enough context to find the problem:

```ts
// ✅ Good — actionable context
logger.error('Failed to send welcome email', {
  userId: user.id,
  error: error.message,
  action: 'sendWelcomeEmail'
})

// ❌ Bad — useless without context
console.log('error', error)
```

### Logger Setup
- Development: `console.error` / `console.warn` is fine
- Production: use **pino** (fast, structured, JSON output)

```ts
// lib/logger.ts
import pino from 'pino'

export const logger = pino({
  level: process.env.NODE_ENV === 'production' ? 'info' : 'debug',
})
```

---

## Error Boundaries (React)

- Wrap major sections of the UI in Error Boundaries to prevent a single component failure from crashing the whole page.
- Use Next.js `error.tsx` files for route-level error boundaries.
- Always provide a recovery action (e.g. "Try again" button) in error states.

```tsx
// app/dashboard/error.tsx
'use client'

export default function DashboardError({ reset }: { reset: () => void }) {
  return (
    <div>
      <p>Something went wrong loading the dashboard.</p>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

---

## Never Do

- Empty catch blocks: `catch (e) {}`
- Catching errors just to re-throw without logging
- Exposing raw error messages or stack traces to the client
- Logging sensitive data
- Leaving `console.log` statements in committed code
- Unhandled promise rejections
