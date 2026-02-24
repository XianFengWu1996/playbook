# API Design Conventions

> Consistent API design makes endpoints predictable, easier to use, and easier to maintain. These conventions apply to all Next.js API routes and Express services.

---

## Core Principles

- APIs are predictable — same patterns everywhere, no surprises.
- URLs describe resources, not actions.
- HTTP methods describe the action, not the URL.
- Responses are always typed and consistent in shape.
- Errors are informative enough to debug, not so detailed they expose internals.

---

## URL Structure

### Resource Naming
- Use **nouns**, not verbs — the HTTP method is the verb.
- Lowercase, hyphen-separated.
- Plural for collections, singular isn't needed for individual resources (use the ID).

```
// ✅ Good
GET  /api/posts
GET  /api/posts/:id
POST /api/posts
PUT  /api/posts/:id

// ❌ Bad — verbs in URLs
GET  /api/getPosts
POST /api/createPost
GET  /api/post/:id/fetch
```

### Nested Resources
Use nesting only one level deep for resources that belong to a parent.

```
// ✅ One level of nesting is fine
GET  /api/posts/:postId/comments
POST /api/posts/:postId/comments

// ❌ Too deep — becomes hard to read and maintain
GET  /api/users/:userId/posts/:postId/comments/:commentId/replies
```

### Versioning
Version your API from day one to allow breaking changes without breaking existing clients.

```
/api/v1/posts
/api/v1/users
```

In Next.js App Router:
```
app/
└── api/
    └── v1/
        ├── posts/
        │   └── route.ts
        └── users/
            └── route.ts
```

---

## HTTP Methods

Use the right method for the right action:

| Method | Use for | Success status |
|--------|---------|---------------|
| `GET` | Fetch a resource or list | 200 |
| `POST` | Create a new resource | 201 |
| `PUT` | Replace a resource entirely | 200 |
| `PATCH` | Update part of a resource | 200 |
| `DELETE` | Remove a resource | 200 or 204 |

- `GET` requests must never modify data
- `POST` to create, `PUT`/`PATCH` to update — don't use `POST` for everything
- `DELETE` returns 200 with confirmation or 204 with no body

---

## Response Shape

Always return the same response shape. Never deviate. See `guides/error-handling.md` for full details.

```ts
// Success — single resource
{ success: true, data: { id: '1', title: 'Post title' } }

// Success — collection
{ success: true, data: [...] }

// Success — paginated collection
{
  success: true,
  data: [...],
  pagination: {
    total: 100,
    page: 1,
    limit: 20,
    hasMore: true
  }
}

// Error
{ success: false, error: { message: 'Validation failed', code: 'VALIDATION_ERROR' } }
```

### Error Codes
Use machine-readable `code` strings alongside human-readable `message` for programmatic error handling:

| Code | When to use |
|------|------------|
| `VALIDATION_ERROR` | Zod or input validation failed |
| `NOT_FOUND` | Resource doesn't exist |
| `UNAUTHORIZED` | Not authenticated |
| `FORBIDDEN` | Authenticated but not authorized |
| `CONFLICT` | Duplicate resource (e.g. email already exists) |
| `INTERNAL_ERROR` | Unexpected server error |

---

## Pagination

All list endpoints that can return more than 20 items must support pagination. Use cursor-based pagination for large or frequently updated datasets, offset-based for simpler cases.

### Offset-Based Pagination (simpler)
```
GET /api/v1/posts?page=1&limit=20
```

```ts
// Response
{
  success: true,
  data: [...],
  pagination: {
    total: 100,   // total records matching the query
    page: 1,      // current page (1-indexed)
    limit: 20,    // items per page
    hasMore: true // convenience boolean
  }
}
```

### Cursor-Based Pagination (better for large datasets)
```
GET /api/v1/posts?cursor=eyJpZCI6IjEyMyJ9&limit=20
```

```ts
// Response
{
  success: true,
  data: [...],
  pagination: {
    nextCursor: 'eyJpZCI6IjE0MyJ9', // null if no more results
    hasMore: true,
    limit: 20
  }
}
```

### Pagination Defaults
- Default `limit`: 20
- Maximum `limit`: 100 — reject requests above this
- Always return `hasMore` to make it easy to implement infinite scroll

---

## Filtering & Sorting

Use query parameters for filtering and sorting. Keep naming consistent across all endpoints.

```
// Filtering
GET /api/v1/posts?status=published&authorId=123

// Sorting
GET /api/v1/posts?sortBy=createdAt&sortOrder=desc

// Combined
GET /api/v1/posts?status=published&sortBy=createdAt&sortOrder=desc&page=1&limit=20
```

### Sorting Conventions
- `sortBy` — field name to sort by
- `sortOrder` — `asc` or `desc` (default: `desc` for date fields)

---

## Input Validation

All incoming data is validated with Zod before processing. Define schemas close to the route.

```ts
// Reusable query param schema for pagination
const paginationSchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  limit: z.coerce.number().int().positive().max(100).default(20),
})

// Route-specific body schema
const createPostSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.string().min(1),
  status: z.enum(['draft', 'published']).default('draft'),
})
```

---

## Route Handler Structure

Keep route handlers consistent across all endpoints:

```ts
// app/api/v1/posts/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { z } from 'zod'
import { postService } from '@/services/post-service'
import { successResponse, errorResponse } from '@/lib/api-response'
import { requireAuth } from '@/lib/auth'

const createPostSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.string().min(1),
})

export async function GET(request: NextRequest) {
  try {
    const user = await requireAuth(request)
    const { searchParams } = new URL(request.url)
    const { page, limit } = paginationSchema.parse(Object.fromEntries(searchParams))

    const result = await postService.findAll({ userId: user.id, page, limit })
    return successResponse(result)
  } catch (error) {
    return handleApiError(error)
  }
}

export async function POST(request: NextRequest) {
  try {
    const user = await requireAuth(request)
    const body = await request.json()
    const data = createPostSchema.parse(body)

    const post = await postService.create({ ...data, userId: user.id })
    return successResponse(post, 201)
  } catch (error) {
    return handleApiError(error)
  }
}
```

### Centralised Error Handler
```ts
// lib/api-response.ts
export function handleApiError(error: unknown): NextResponse {
  if (error instanceof z.ZodError) {
    return errorResponse('Validation failed', 400, 'VALIDATION_ERROR')
  }
  if (error instanceof AuthError) {
    return errorResponse('Unauthorized', 401, 'UNAUTHORIZED')
  }
  if (error instanceof NotFoundError) {
    return errorResponse('Not found', 404, 'NOT_FOUND')
  }
  logger.error('Unhandled API error', { error })
  return errorResponse('Something went wrong', 500, 'INTERNAL_ERROR')
}
```

---

## Rate Limiting

Apply rate limiting to all public-facing API routes to prevent abuse.

```ts
// Simple rate limiting with Upstash Ratelimit (recommended for Vercel)
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '10 s'), // 10 requests per 10 seconds
})

export async function POST(request: NextRequest) {
  const ip = request.ip ?? '127.0.0.1'
  const { success } = await ratelimit.limit(ip)

  if (!success) {
    return errorResponse('Too many requests', 429, 'RATE_LIMITED')
  }
  // ...
}
```

---

## API Checklist

Before shipping any API endpoint:

- [ ] URL uses nouns, not verbs
- [ ] Correct HTTP method used
- [ ] Input validated with Zod
- [ ] Auth checked where required
- [ ] Consistent response shape returned
- [ ] All error cases handled with correct status codes
- [ ] List endpoints support pagination
- [ ] No sensitive data returned in responses
- [ ] Rate limiting applied to public endpoints
- [ ] Tests written for happy path and error cases

---

## What Never to Do

- Verbs in URLs (`/api/getUser`, `/api/deletePost`)
- Using `POST` for everything regardless of action
- Inconsistent response shapes between endpoints
- Returning raw database errors or stack traces to the client
- List endpoints with no pagination
- Skipping input validation
- Hardcoded limits with no maximum cap
