# Database Stack

> Reference for how we use MongoDB and Supabase. The project-level SPEC.md will always specify which one to use. Read alongside global CLAUDE.md.

---

## Choosing the Right Database

| Use MongoDB when...                                     | Use Supabase when...                              |
| ------------------------------------------------------- | ------------------------------------------------- |
| Data structure is complex or varies between records     | Data is relational and predictable                |
| You need flexible schemas that evolve quickly           | You need auth built in out of the box             |
| Deeply nested or hierarchical data                      | You need Row Level Security (RLS)                 |
| High write throughput                                   | You want a managed Postgres with a good dashboard |
| The project is API-first with no need for built-in auth | Simpler apps where Postgres is a natural fit      |

When in doubt, default to **Supabase** for new projects. The built-in auth and RLS save significant time.

---

## MongoDB

### Setup

- Use **Mongoose** for schema definition and validation — never raw MongoDB driver
- Create a single connection file at `/lib/mongodb.ts` and reuse it — never create multiple connections
- Use connection caching in Next.js to avoid creating a new connection on every request

```ts
// lib/mongodb.ts
import mongoose from 'mongoose';

const MONGODB_URI = process.env.MONGODB_URI!;

if (!MONGODB_URI) throw new Error('MONGODB_URI is not defined');

let cached = global.mongoose || { conn: null, promise: null };

export async function connectDB() {
  if (cached.conn) return cached.conn;

  cached.promise = cached.promise || mongoose.connect(MONGODB_URI);
  cached.conn = await cached.promise;
  return cached.conn;
}
```

### Schemas & Models

- Always define a Mongoose schema — never save unvalidated documents
- Keep models in `/models` folder, one file per model
- Always define TypeScript interfaces for your documents
- Use `timestamps: true` on every schema — always have `createdAt` and `updatedAt`

```ts
// models/User.ts
import mongoose, { Document, Schema } from 'mongoose';

export interface IUser extends Document {
  email: string;
  name: string;
  createdAt: Date;
  updatedAt: Date;
}

const UserSchema = new Schema<IUser>(
  {
    email: { type: String, required: true, unique: true, lowercase: true },
    name: { type: String, required: true },
  },
  { timestamps: true },
);

export const User =
  mongoose.models.User || mongoose.model<IUser>('User', UserSchema);
```

### Querying

- Always use `.lean()` on read queries that don't need Mongoose document methods — it's significantly faster
- Always handle the case where a document isn't found — never assume a query returns a result
- Use Mongoose's built-in validation — don't validate manually what the schema can validate
- Avoid deeply nested queries — if you're doing complex joins, reconsider the data model

```ts
// ✅ Good
const user = await User.findById(id).lean();
if (!user) throw new Error('User not found');

// ❌ Bad — assumes result exists
const user = await User.findById(id);
return user.email;
```

### Indexes

- Add indexes for any field you query or sort by frequently
- Always index fields used in `find()`, `sort()`, and `unique` constraints
- Define indexes in the schema, not manually in the database

```ts
UserSchema.index({ email: 1 });
UserSchema.index({ createdAt: -1 });
```

---

## Supabase

### Setup

- Create a single Supabase client file — one for server, one for client if needed
- Never expose the `service_role` key to the browser — only use `anon` key client-side
- Use the server client for all server-side operations (API routes, Server Actions, Server Components)

```ts
// lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export function createClient() {
  const cookieStore = cookies();
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => cookieStore.getAll(),
        setAll: (cookiesToSet) => {
          cookiesToSet.forEach(({ name, value, options }) =>
            cookieStore.set(name, value, options),
          );
        },
      },
    },
  );
}
```

```ts
// lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr';

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
  );
}
```

### Auth

- Use Supabase Auth for all authentication — never roll your own
- Handle auth state with the Supabase client + Zustand store for UI
- Protect routes using middleware (`middleware.ts`) — check session server-side
- Always use the server client to verify sessions — never trust client-supplied user data

```ts
// middleware.ts
import { createServerClient } from '@supabase/ssr';
import { NextResponse } from 'next/server';

export async function middleware(request) {
  // verify session, redirect if not authenticated
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/protected/:path*'],
};
```

### Row Level Security (RLS)

- **Always enable RLS** on every table — never leave it disabled in production
- Write RLS policies for every operation (SELECT, INSERT, UPDATE, DELETE)
- Test RLS policies before shipping — verify users can only access their own data
- Use `auth.uid()` in policies to scope data to the authenticated user

```sql
-- Example RLS policy
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can only see their own posts"
  ON posts FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can only insert their own posts"
  ON posts FOR INSERT
  WITH CHECK (auth.uid() = user_id);
```

### Querying

- Always check for errors in Supabase responses — destructure `{ data, error }` and handle both
- Use TypeScript types generated from your Supabase schema for type-safe queries
- Keep queries in `/services` files — never write Supabase queries directly in components

```ts
// ✅ Good
const { data, error } = await supabase
  .from('posts')
  .select('*')
  .eq('user_id', userId);

if (error) throw new Error(error.message);
if (!data) return [];

// ❌ Bad — ignores error
const { data } = await supabase.from('posts').select('*');
return data;
```

### TypeScript Types

Generate and use Supabase TypeScript types for full type safety:

```bash
npx supabase gen types typescript --project-id YOUR_PROJECT_ID > types/supabase.ts
```

Regenerate these whenever the schema changes.

---

## General Rules (Both Databases)

- **Never expose database errors directly to the client** — catch errors server-side, return generic messages to users, log the real error
- **Never store passwords** — use Supabase Auth or bcrypt, never plain text or reversible encryption
- **Never hardcode connection strings** — always use environment variables
- **Always handle "not found"** — never assume a query returns data
- **Index what you query** — if you add a new query pattern, consider whether an index is needed
- **Validate before saving** — use Zod or Mongoose schema validation before any write operation
