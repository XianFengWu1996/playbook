# Performance Guidelines

> Performance is a feature. These guidelines help avoid common mistakes that make apps feel slow. Apply these by default — don't wait for a performance problem to appear.

---

## Next.js Performance Defaults

### Server Components First
- Use Server Components by default — they render on the server and send minimal JavaScript to the browser.
- Only add `"use client"` when you need interactivity, browser APIs, or React hooks.
- Moving data fetching to Server Components eliminates client-side loading states for initial renders.

```tsx
// ✅ Server Component — no JS sent to client for this fetch
async function UserList() {
  const users = await getUsers() // runs on server
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
}

// ❌ Unnecessary client component just for a data fetch
'use client'
function UserList() {
  const [users, setUsers] = useState([])
  useEffect(() => { fetch('/api/users').then(...) }, [])
}
```

### Images
- Always use `next/image` — never a raw `<img>` tag.
- Always provide `width` and `height` to prevent layout shift.
- Use `priority` prop for above-the-fold images (hero images, logos).
- Use `loading="lazy"` (default) for below-the-fold images.

```tsx
// ✅ Good
import Image from 'next/image'
<Image src="/hero.jpg" alt="Hero" width={1200} height={600} priority />

// ❌ Bad
<img src="/hero.jpg" alt="Hero" />
```

### Fonts
- Always use `next/font` — never import fonts via a `<link>` tag in the HTML.
- This eliminates Cumulative Layout Shift from font loading.

```ts
import { Inter } from 'next/font/google'
const inter = Inter({ subsets: ['latin'] })
```

### Navigation
- Always use `next/link` for internal navigation — never a raw `<a>` tag.
- This enables client-side navigation without full page reloads.

---

## Code Splitting & Lazy Loading

- Use `next/dynamic` to lazy load heavy components that aren't needed on initial render.
- Good candidates: charts, rich text editors, modals with complex content, map components.

```tsx
import dynamic from 'next/dynamic'

const HeavyChart = dynamic(() => import('@/components/HeavyChart'), {
  loading: () => <Skeleton className="h-64 w-full" />,
  ssr: false // if it uses browser APIs
})
```

---

## React Performance

### Memoization — Use Sparingly
- Only use `useMemo` and `useCallback` when you have a measured performance problem — not preemptively.
- Premature memoization adds complexity without benefit.
- Good use cases: expensive calculations run on every render, stable callbacks passed to heavily optimized child components.

```tsx
// ✅ Worth memoizing — expensive calculation
const sortedData = useMemo(() =>
  largeArray.sort(complexSortFn),
  [largeArray]
)

// ❌ Not worth memoizing — simple operation
const fullName = useMemo(() => `${first} ${last}`, [first, last])
```

### Avoid Unnecessary Re-renders
- Keep state as low in the component tree as possible.
- Don't put everything in a global Zustand store — local `useState` is faster for component-scoped state.
- Avoid creating new objects or arrays inline in JSX props — they trigger re-renders.

```tsx
// ❌ New object created every render
<Component style={{ color: 'red' }} />

// ✅ Stable reference
const style = { color: 'red' } // outside component, or useMemo
<Component style={style} />
```

---

## Data Fetching Performance

- Fetch data in parallel where possible — avoid sequential awaits for independent requests.

```ts
// ✅ Parallel — faster
const [user, posts] = await Promise.all([getUser(id), getPosts(id)])

// ❌ Sequential — slower
const user = await getUser(id)
const posts = await getPosts(id)
```

- Use React Query's caching to avoid redundant network requests.
- Set appropriate `staleTime` in React Query — default is 0 which refetches too aggressively for most data.

```ts
const { data } = useQuery({
  queryKey: ['user', id],
  queryFn: () => getUser(id),
  staleTime: 5 * 60 * 1000, // 5 minutes — adjust based on how often data changes
})
```

---

## Cache Invalidation Rule

- Every write/mutation must define and implement a matching cache invalidation strategy before task completion.

---

## Bundle Size

- Avoid importing entire libraries when you only need one function.

```ts
// ✅ Tree-shakeable import
import { format } from 'date-fns'

// ❌ Imports entire library
import _ from 'lodash'
```

- Check bundle size before adding a new library — use `bundlephobia.com` to evaluate impact.
- Prefer smaller alternatives where they exist (e.g. `date-fns` over `moment.js`).

---

## Loading States

- Every async operation needs a loading state — never leave the UI frozen.
- Use `Skeleton` components (from shadcn/ui) for content loading — not spinners for layout-heavy sections.
- Use `Suspense` boundaries in Server Components to stream content progressively.

```tsx
// ✅ Streaming with Suspense
<Suspense fallback={<DashboardSkeleton />}>
  <Dashboard />
</Suspense>
```

---

## What Never to Do

- Raw `<img>` tags — always `next/image`
- Raw `<a>` tags for internal links — always `next/link`
- Fetching data in `useEffect` when a Server Component would do
- Sequential awaits for independent async operations
- Importing entire libraries for one function
- Premature memoization everywhere "just in case"
- No loading states on async operations
