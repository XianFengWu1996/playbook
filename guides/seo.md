# SEO Guidelines

> SEO is built in from the start, not added later. These conventions apply to all consumer web apps and marketing sites. Internal tools can skip this file.

---

## Core Principles

- Use Next.js Metadata API — never manually add `<meta>` tags in JSX.
- Every page has a unique, descriptive `title` and `description`.
- Pages are server-rendered or statically generated where possible — client-only rendering kills SEO.
- URLs are clean, descriptive, and permanent.

---

## Metadata API (Next.js App Router)

### Static Metadata
Use `export const metadata` for pages with fixed titles and descriptions.

```ts
// app/about/page.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'About Us — Acme',
  description: 'Learn about Acme and the team building the product.',
}
```

### Dynamic Metadata
Use `generateMetadata` for pages where content comes from the database.

```ts
// app/blog/[slug]/page.tsx
import { Metadata } from 'next'

export async function generateMetadata({ params }: { params: { slug: string } }): Promise<Metadata> {
  const post = await getPost(params.slug)

  if (!post) return { title: 'Post Not Found' }

  return {
    title: `${post.title} — Acme Blog`,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [{ url: post.coverImage, width: 1200, height: 630 }],
    },
  }
}
```

### Root Layout Metadata (Defaults)
Set sensible defaults in the root layout that individual pages can override.

```ts
// app/layout.tsx
export const metadata: Metadata = {
  title: {
    default: 'Acme — Your Tagline Here',
    template: '%s — Acme', // individual pages set just their own title, site name appended automatically
  },
  description: 'Default site description here.',
  metadataBase: new URL('https://yoursite.com'), // required for absolute OG image URLs
}
```

---

## Title & Description Rules

- **Title:** 50–60 characters. Unique per page. Format: `Page Name — Site Name`.
- **Description:** 120–160 characters. Unique per page. Summarises the page content, written to encourage clicks.
- Never duplicate titles or descriptions across pages.
- Never leave title or description empty.

```ts
// ✅ Good
title: 'Pricing — Acme'
description: 'Simple, transparent pricing for teams of all sizes. Start free, upgrade when you need to.'

// ❌ Bad
title: 'Page'
description: 'Welcome to our website.'
```

---

## Open Graph & Social Sharing

Every public page should have Open Graph tags for proper previews when shared on social media.

```ts
export const metadata: Metadata = {
  title: 'Page Title — Site Name',
  description: 'Page description.',
  openGraph: {
    title: 'Page Title',
    description: 'Page description.',
    url: 'https://yoursite.com/page',
    siteName: 'Site Name',
    images: [
      {
        url: 'https://yoursite.com/og/page.png', // 1200x630px
        width: 1200,
        height: 630,
        alt: 'Descriptive alt text for the OG image',
      },
    ],
    type: 'website', // or 'article' for blog posts
  },
  twitter: {
    card: 'summary_large_image',
    title: 'Page Title',
    description: 'Page description.',
    images: ['https://yoursite.com/og/page.png'],
  },
}
```

### OG Image Guidelines
- Size: 1200x630px — the standard for all major platforms.
- Use Next.js `ImageResponse` (`app/og/route.tsx`) to generate OG images dynamically for content pages.
- Store static OG images in `/public/og/`.
- Always provide meaningful `alt` text on OG images.

### Dynamic OG Images with ImageResponse
```ts
// app/og/route.tsx
import { ImageResponse } from 'next/og'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const title = searchParams.get('title') || 'Default Title'

  return new ImageResponse(
    (
      <div style={{ display: 'flex', flexDirection: 'column', width: '100%', height: '100%', backgroundColor: '#fff', padding: 48 }}>
        <h1 style={{ fontSize: 64 }}>{title}</h1>
      </div>
    ),
    { width: 1200, height: 630 }
  )
}
```

---

## Sitemap

Generate a sitemap automatically using Next.js. Required for all marketing sites and consumer apps.

```ts
// app/sitemap.ts
import { MetadataRoute } from 'next'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getPosts()

  const staticRoutes: MetadataRoute.Sitemap = [
    { url: 'https://yoursite.com', lastModified: new Date(), changeFrequency: 'monthly', priority: 1 },
    { url: 'https://yoursite.com/about', lastModified: new Date(), changeFrequency: 'monthly', priority: 0.8 },
    { url: 'https://yoursite.com/blog', lastModified: new Date(), changeFrequency: 'weekly', priority: 0.8 },
  ]

  const dynamicRoutes: MetadataRoute.Sitemap = posts.map((post) => ({
    url: `https://yoursite.com/blog/${post.slug}`,
    lastModified: post.updatedAt,
    changeFrequency: 'weekly',
    priority: 0.6,
  }))

  return [...staticRoutes, ...dynamicRoutes]
}
```

- Sitemap is automatically available at `/sitemap.xml`
- Submit to Google Search Console after first deployment

---

## Robots.txt

```ts
// app/robots.ts
import { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: '*',
      allow: '/',
      disallow: ['/api/', '/dashboard/', '/admin/'], // block private routes
    },
    sitemap: 'https://yoursite.com/sitemap.xml',
  }
}
```

---

## Structured Data (JSON-LD)

Add structured data to help search engines understand your content. Use for blog posts, products, FAQs, and organisations.

```tsx
// components/JsonLd.tsx
export function JsonLd({ data }: { data: Record<string, unknown> }) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }}
    />
  )
}

// Usage in a blog post page
<JsonLd data={{
  '@context': 'https://schema.org',
  '@type': 'Article',
  headline: post.title,
  description: post.excerpt,
  datePublished: post.publishedAt,
  dateModified: post.updatedAt,
  author: { '@type': 'Person', name: post.author },
  image: post.coverImage,
}} />
```

Common schema types:
- `Article` / `BlogPosting` — blog posts
- `Product` — product pages
- `FAQPage` — FAQ sections
- `Organization` — company info in root layout
- `BreadcrumbList` — breadcrumb navigation

---

## URLs & Routing

- URLs are lowercase, hyphen-separated, descriptive: `/blog/getting-started-with-nextjs` not `/blog/post?id=123`
- Avoid query params in URLs for content pages — use path segments instead
- Set up permanent redirects (301) for any URL that changes — never leave broken links
- Use canonical URLs to prevent duplicate content issues

```ts
// Canonical URL in metadata
export const metadata: Metadata = {
  alternates: {
    canonical: 'https://yoursite.com/blog/post-slug',
  },
}
```

---

## Performance & Core Web Vitals

SEO is directly tied to Core Web Vitals. Follow the performance guide — these directly impact rankings:

- **LCP (Largest Contentful Paint):** Use `priority` on hero images, use Server Components for fast initial load
- **CLS (Cumulative Layout Shift):** Always set `width` and `height` on images, use `next/font`
- **INP (Interaction to Next Paint):** Keep JavaScript minimal, lazy load non-critical components

---

## Checklist Per Page

Before shipping any public page:

- [ ] Unique `title` (50–60 chars)
- [ ] Unique `description` (120–160 chars)
- [ ] Open Graph tags set (`og:title`, `og:description`, `og:image`)
- [ ] Twitter card tags set
- [ ] OG image is 1200x630px
- [ ] Page is server-rendered or statically generated (not client-only)
- [ ] URL is clean and descriptive
- [ ] Canonical URL set (for dynamic content pages)
- [ ] Structured data added (for blog posts, products, FAQs)
- [ ] Page included in sitemap

---

## What Never to Do

- Client-only rendering for public content pages — crawlers can't see it
- Duplicate `title` or `description` across pages
- Missing `alt` text on images — hurts both SEO and accessibility
- Blocking important pages in `robots.txt`
- Changing URLs without setting up redirects
- Relying on JavaScript to render content crawlers need to index
