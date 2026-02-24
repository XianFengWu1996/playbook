# Accessibility Standards

> Accessibility is built in, not bolted on. These standards ensure our apps work for everyone, including users with disabilities, and satisfy WCAG 2.1 AA compliance as a baseline.

---

## Core Principles

- **Semantic HTML first.** Use the right element for the job — a button should be a `<button>`, not a `<div onClick>`.
- **Keyboard navigability.** Every interactive element must be reachable and operable with a keyboard alone.
- **Visible focus.** Never remove focus outlines without replacing them with a visible alternative.
- **Meaningful text.** Every image, icon, and interactive element needs a text alternative.

---

## Semantic HTML

Use HTML elements for their intended purpose — this gives you accessibility for free.

```tsx
// ✅ Semantic — screen readers understand these
<button onClick={handleSubmit}>Submit</button>
<nav aria-label="Main navigation">...</nav>
<main>...</main>
<header>...</header>
<footer>...</footer>
<h1>Page Title</h1>

// ❌ Non-semantic — loses meaning for assistive technology
<div onClick={handleSubmit}>Submit</div>
<div class="nav">...</div>
```

### Heading Hierarchy
- Use headings in order: `h1` → `h2` → `h3` — never skip levels.
- One `h1` per page — the main page title.
- Headings describe content structure, not visual style.

---

## Interactive Elements

### Buttons vs Links
- `<button>` — triggers an action (submit, open modal, delete)
- `<a href>` — navigates to a URL
- Never use one in place of the other

### Keyboard Support
- All interactive elements are focusable via Tab
- Buttons activate on Enter and Space
- Links activate on Enter
- Modals trap focus while open and return focus to the trigger when closed (shadcn/ui Dialog handles this automatically)
- Dropdowns close on Escape

### Focus Management
- Never use `outline: none` or `outline: 0` without a visible replacement
- Use Tailwind's `focus-visible:ring` utilities for consistent focus styles
- After opening a modal or dialog, move focus inside it
- After closing, return focus to the element that opened it

```tsx
// ✅ Tailwind focus styles
<button className="focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-primary">
  Click me
</button>
```

---

## Images & Icons

### Images
- All `<Image>` components must have a descriptive `alt` attribute.
- Decorative images use `alt=""` — this tells screen readers to skip them.
- Never use the filename or "image of" as alt text — describe what the image conveys.

```tsx
// ✅ Descriptive alt text
<Image src="/team.jpg" alt="Our team of five engineers at the 2024 offsite" />

// ✅ Decorative image — intentionally empty
<Image src="/divider.png" alt="" />

// ❌ Unhelpful alt text
<Image src="/team.jpg" alt="image" />
<Image src="/team.jpg" alt="team.jpg" />
```

### Icons
- Icon-only buttons must have an accessible label.
- Use `aria-label` on the button or `sr-only` text inside it.

```tsx
// ✅ Icon button with accessible label
<button aria-label="Delete post">
  <TrashIcon className="h-4 w-4" />
</button>

// ✅ Alternative using sr-only text
<button>
  <TrashIcon className="h-4 w-4" aria-hidden="true" />
  <span className="sr-only">Delete post</span>
</button>

// ❌ Icon with no label — screen reader says nothing useful
<button>
  <TrashIcon className="h-4 w-4" />
</button>
```

---

## Forms

- Every input must have a visible, associated `<label>` — not just placeholder text.
- Placeholder text disappears on input and has low contrast — it is not a label replacement.
- Error messages are linked to their input via `aria-describedby`.
- Required fields are marked with `aria-required` or `required`.
- Group related inputs with `<fieldset>` and `<legend>`.

```tsx
// ✅ Properly labeled input with error
<div>
  <Label htmlFor="email">Email address</Label>
  <Input
    id="email"
    type="email"
    aria-describedby="email-error"
    aria-required="true"
  />
  {error && (
    <p id="email-error" role="alert" className="text-sm text-destructive">
      {error}
    </p>
  )}
</div>
```

---

## Color & Contrast

- Text must meet WCAG AA contrast ratios:
  - Normal text: 4.5:1 minimum
  - Large text (18px+ or 14px+ bold): 3:1 minimum
- Never use color alone to convey information — always pair with text or icons.
- Tailwind's default color palette meets contrast requirements when used as intended (e.g. `text-foreground` on `bg-background`).

```tsx
// ❌ Color alone — colorblind users can't distinguish
<span className="text-red-500">Error</span>
<span className="text-green-500">Success</span>

// ✅ Color + icon + text
<span className="flex items-center gap-1 text-destructive">
  <XCircle className="h-4 w-4" aria-hidden="true" />
  Error: invalid email
</span>
```

---

## ARIA

Use ARIA only when HTML semantics aren't enough — ARIA enhances semantics, it doesn't replace them.

Common ARIA attributes:
- `aria-label` — accessible name when visible text isn't sufficient
- `aria-describedby` — links an element to its description (error messages, help text)
- `aria-hidden="true"` — hides decorative elements from screen readers
- `aria-live="polite"` — announces dynamic content updates (toasts, status messages)
- `role="alert"` — immediately announces important messages (errors)

```tsx
// ✅ Live region for dynamic status updates
<div aria-live="polite" aria-atomic="true" className="sr-only">
  {statusMessage}
</div>
```

---

## Motion & Animation

- Respect the user's `prefers-reduced-motion` preference.
- Tailwind supports this with the `motion-reduce:` variant.

```tsx
// ✅ Respects reduced motion preference
<div className="transition-all duration-300 motion-reduce:transition-none">
```

---

## Testing Accessibility

- Tab through every interactive flow to verify keyboard navigation.
- Test with a screen reader periodically (VoiceOver on Mac, NVDA on Windows).
- Use the browser's built-in accessibility inspector (Chrome DevTools → Accessibility panel).
- Check color contrast with browser DevTools or the Colour Contrast Analyser tool.

---

## shadcn/ui Accessibility Notes

shadcn/ui components are built on Radix UI, which handles most accessibility patterns correctly out of the box:
- Dialog traps focus and returns it on close
- DropdownMenu handles keyboard navigation
- Select handles ARIA roles and keyboard
- Always provide `aria-label` on icon-only trigger buttons even when using shadcn/ui components
