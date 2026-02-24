# Backend Stack

> Reference for how we build the backend. Applies to both Next.js API routes and Node/Express setups. Read alongside global CLAUDE.md.

---

## When to Use What

| Scenario                                                             | Backend Choice                        |
| -------------------------------------------------------------------- | ------------------------------------- |
| Simple app, few endpoints, same repo as frontend                     | Next.js API Routes / Server Actions   |
| Complex business logic, many endpoints, needs to scale independently | Node.js + Express as separate service |
| Real-time features (websockets, live updates)                        | Node.js + Express                     |
| Just needs CRUD + auth                                               | Next.js API Routes                    |

The project-level SPEC.md will always specify which approach to use. Do not default to Express unless the project justifies the complexity.

---

## Next.js API Routes & Server Actions

### Route Handlers

- Lives in `/src/app/api/v1/[endpoint]/route.ts`
- Export named functions: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
- Always return a typed `NextResponse`
- Always validate incoming data with Zod before processing

```ts
// All API routes use /api/v1/ — see guides/api-design.md for versioning policy
// src/app/api/v1/users/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';

const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
});

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const data = createUserSchema.parse(body);

    // business logic here

    return NextResponse.json({ success: true, data }, { status: 201 });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        {
          success: false,
          error: { message: 'Validation failed', details: error.errors },
        },
        { status: 400 },
      );
    }
    return NextResponse.json(
      { success: false, error: { message: 'Internal server error' } },
      { status: 500 },
    );
  }
}
```

### Server Actions

- Use for form submissions and mutations triggered from Server or Client Components
- Always validate with Zod
- Return the Server Action contract from `guides/error-handling.md` under `Canonical Response Contracts`
- Never expose sensitive data in return values

```ts
// actions/createUser.ts
'use server';

export async function createUser(formData: FormData) {
  try {
    // validate and create the user
    const user = await userService.create(formData);
    return { data: user, error: null };
  } catch (error) {
    return { data: null, error: 'Failed to create user' };
  }
}
```

---

## Node.js + Express (Separate Service)

### Project Structure

```
server/
├── src/
│   ├── routes/           ← Route definitions, thin — just calls controllers
│   ├── controllers/      ← Request handling, validation, response shaping
│   ├── services/         ← Business logic — no Express types in here
│   ├── middleware/       ← Auth, error handling, logging
│   ├── models/           ← DB models (Mongoose schemas)
│   ├── types/            ← Shared TypeScript types
│   ├── lib/              ← DB connection, third-party clients
│   └── index.ts          ← Entry point
├── tests/
└── .env.example
```

### Key Principles

- Keep business logic in **services**, not controllers
- Controllers only: validate input, call service, shape response
- Services only: business logic — no `req`/`res` objects, no Express-specific code
- This makes services easy to test independently

```ts
// ✅ Good separation
// controller
export const createUser = async (req: Request, res: Response) => {
  const data = createUserSchema.parse(req.body);
  const user = await userService.create(data);
  res.status(201).json({ success: true, data: user });
};

// service (no Express types)
export const create = async (data: CreateUserInput): Promise<User> => {
  // business logic
};
```

### Middleware

Always register these in order:

1. `express.json()` — parse request bodies
2. CORS middleware
3. Auth middleware (on protected routes)
4. Route handlers
5. 404 handler
6. Global error handler (always last)

### Global Error Handler

Always have one. It catches anything that falls through:

```ts
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  console.error(err);
  res.status(500).json({
    success: false,
    error: { message: err.message || 'Internal server error' },
  });
});
```

---

## Response Contracts

- Route Handler and Server Action response contracts are defined in `guides/error-handling.md` under `Canonical Response Contracts`.
- Do not redefine response contracts in endpoint-level docs.

---

## Validation

- Validate **all** incoming data with Zod before it touches business logic or the database
- Never trust request body, query params, or headers
- Define schemas close to where they're used, or in a `/schemas` folder if reused
- Zod errors should map to 400 responses with detail on what failed

---

## Auth

- Approved auth providers: Supabase Auth, Clerk, NextAuth
- Never implement auth from scratch — use one of the approved providers
- Always verify tokens server-side — never trust client-supplied user IDs
- Protect routes with middleware, not ad-hoc checks inside route handlers
- Store minimal data in sessions/tokens — look up full user data from DB when needed

---

## Environment Variables

- All secrets in `.env.local` (Next.js) or `.env` (Express) — never hardcoded
- Always maintain a `.env.example` with all variable names but no values
- Use `NEXT_PUBLIC_` prefix only for values that must be exposed to the browser
- Validate env vars at startup — fail fast if required vars are missing

```ts
// lib/env.ts — validate at startup
const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
});

export const env = envSchema.parse(process.env);
```

---

## Logging

- Use `console.error` for errors in development — replace with a proper logger (pino, winston) for production
- Always log: what operation was attempted, what failed, relevant IDs (never passwords or tokens)
- Remove all `console.log` debug statements before committing

---

## Testing (Backend)

- Use **Vitest** for unit and integration tests
- Test services independently from controllers — this is why we separate them
- Mock database calls in unit tests, use a test database for integration tests
- Every service function gets a test
- Every API endpoint gets at least one integration test covering: happy path, validation error, auth error
- React component tests: `[name].test.tsx`
- Everything else (utils, hooks, services, API routes): `[name].test.ts`
