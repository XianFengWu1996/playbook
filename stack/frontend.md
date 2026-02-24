# Frontend Stack

> Reference for how we build the frontend. Read this alongside the global CLAUDE.md.

---

## Core Technologies

| Technology      | Version             | Purpose           |
| --------------- | ------------------- | ----------------- |
| Next.js         | Latest (App Router) | Framework         |
| TypeScript      | Latest              | Language          |
| Tailwind CSS    | v3                  | Styling           |
| shadcn/ui       | Latest              | Component library |
| Zustand         | Latest              | Global state      |
| React Hook Form | Latest              | Form management   |
| Zod             | Latest              | Schema validation |
| Lucide React    | Latest              | Icons             |

---

## Next.js Conventions

- Always use the **App Router** — never Pages Router for new projects
- Use **Server Components by default** — only add `"use client"` when you need interactivity, browser APIs, or hooks
- Use **Server Actions** for form submissions and mutations where possible
- Use **Route Handlers** (`/src/app/api/v1/`) for external-facing API endpoints
- All API routes use `/api/v1/` — see `guides/api-design.md` for versioning policy
- Keep `page.tsx` files thin — move logic into components and services
- Use `loading.tsx` and `error.tsx` for route-level loading and error states

### Folder Structure

```
src/
├── app/
├── components/
├── lib/
├── hooks/
├── store/
├── types/
└── services/
```

Inside `src/app`:

```txt
src/app/
├── (auth)/               ← Route group for auth pages
│   ├── login/
│   └── signup/
├── (dashboard)/          ← Route group for protected pages
│   ├── layout.tsx        ← Dashboard shell with nav
│   └── [feature]/
├── api/
│   └── v1/
│       └── [endpoint]/
│           └── route.ts
├── layout.tsx            ← Root layout
├── page.tsx              ← Home page
├── loading.tsx
└── error.tsx
```

---

## TypeScript

- No `any` types. If you're tempted, use `unknown` and narrow it properly.
- Define all props as explicit TypeScript interfaces, not inline types
- Keep shared types in `/types` — don't define the same shape in multiple places
- Use `type` for unions and utility types, `interface` for object shapes
- Always type API responses — never assume the shape of external data

```ts
// ✅ Good
interface UserCardProps {
  user: User
  onDelete: (id: string) => void
}

// ❌ Bad
const UserCard = ({ user, onDelete }: any) => { ... }
```

---

## Styling with Tailwind + shadcn/ui

- Use **shadcn/ui components first** before building anything from scratch
- For custom components, use Tailwind utility classes only — no inline styles, no separate CSS files (exception: `globals.css` for base styles)
- Use `cn()` utility (from `lib/utils`) to conditionally merge class names
- Responsive design order: mobile first — `sm:`, `md:`, `lg:`, `xl:`
- Dark mode: use Tailwind's `dark:` variant, not custom CSS

```tsx
// ✅ Good — using cn() for conditional classes
<div className={cn("rounded-lg p-4", isActive && "bg-primary text-white")}>

// ❌ Bad — inline styles
<div style={{ borderRadius: 8, padding: 16 }}>
```

### Approved shadcn/ui Components

Install and use these rather than building from scratch:

- `Button`, `Input`, `Label`, `Textarea` — all form elements
- `Dialog` — modals and overlays
- `Sheet` — slide-over panels
- `Dropdown Menu` — context menus and dropdowns
- `Select` — select inputs
- `Calendar` + `Date Picker` — all date inputs (uses react-day-picker)
- `Table` — data tables (pair with TanStack Table for complex cases)
- `Toast` / `Sonner` — notifications
- `Card` — content containers
- `Skeleton` — loading states
- `Alert`, `Badge`, `Separator` — utility UI

---

## State Management with Zustand

- Use Zustand for **global, shared state** only — user session, app-wide UI state, shared data
- Use **local `useState`** for component-level state that doesn't need to be shared
- Use **server state / React Query** for data that comes from the server
- Keep stores small and focused — one store per domain (e.g. `useAuthStore`, `useUIStore`)
- Always define the store type explicitly

```ts
// ✅ Good store structure
import { create } from 'zustand';

interface AuthStore {
  user: User | null;
  setUser: (user: User | null) => void;
  clearUser: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  setUser: (user) => set({ user }),
  clearUser: () => set({ user: null }),
}));
```

---

## Forms with React Hook Form + Zod

- All forms use **React Hook Form** — no uncontrolled inputs, no manual state for forms
- All form schemas defined with **Zod** and inferred as TypeScript types
- Validate on submit, show inline errors per field
- Disable submit button while submitting

```ts
const formSchema = z.object({
  email: z.string().email('Invalid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});

type FormData = z.infer<typeof formSchema>;
```

---

## Component Guidelines

- One component per file
- Co-locate the component, its types, and its tests in the same folder
- Prefer composition over large monolithic components
- Extract repeated JSX into a component after the second use
- Use `children` prop for layout/wrapper components rather than passing content as props

```
components/
└── UserCard/
    ├── index.tsx
    ├── types.ts
    └── UserCard.test.tsx
```

---

## Performance

- Use `next/image` for all images — never a raw `<img>` tag
- Use `next/link` for all internal navigation — never a raw `<a>` tag
- Use `next/font` for fonts
- Lazy load heavy components with `dynamic()` from `next/dynamic`
- Memoize expensive computations with `useMemo`, callbacks with `useCallback` — but only when there's an actual performance reason, not preemptively

---

## Testing (Frontend)

- Use **Vitest** + **React Testing Library**
- Test what the user sees and does — not internal implementation
- Every custom hook gets a test
- Every utility function gets a test
- Component tests cover: renders correctly, user interactions, error states

```tsx
// ✅ Test behavior
it('shows error message when login fails', async () => {
  render(<LoginForm />)
  await userEvent.click(screen.getByRole('button', { name: /sign in/i }))
  expect(screen.getByText(/invalid credentials/i)).toBeInTheDocument()
})

// ❌ Don't test implementation
it('sets isLoading state to true', () => { ... })
```
