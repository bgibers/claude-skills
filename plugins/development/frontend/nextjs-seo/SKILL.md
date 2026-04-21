---
description: Next.js SEO infrastructure — JSON-LD structured data, metadata optimization, sitemap, robots, canonicals, and Google Search Console. Use when adding schema markup, auditing page meta tags, setting up sitemap.ts/robots.ts, implementing Open Graph, adding FAQ/HowTo/BreadcrumbList schemas, or connecting Google Search Console.
allowed-tools: Read, Glob, Grep, Edit, Write, Bash, WebSearch, WebFetch
model: opus
---

# Next.js SEO Infrastructure

Patterns for building production-grade SEO on Next.js 14+ App Router projects. Covers structured data (JSON-LD), metadata, sitemaps, and search console integration.

## JSON-LD Structured Data

### Reusable JsonLd component

Server-rendered so crawlers see schema in the initial HTML. XSS-safe serialization.

```tsx
// src/components/seo/json-ld.tsx
import { FC } from 'react'

interface JsonLdProps {
  data: Record<string, unknown> | Array<Record<string, unknown>>
}

export const JsonLd: FC<JsonLdProps> = ({ data }) => {
  const json = JSON.stringify(data).replace(/</g, '\\u003c')
  return <script type="application/ld+json" dangerouslySetInnerHTML={{ __html: json }} />
}
```

### Organization / Product schema (root layout)

Mount once in root `layout.tsx` — appears on every page.

```tsx
// src/components/seo/organization-schema.tsx
import { JsonLd } from './json-ld'

export function OrganizationSchema() {
  const url = 'https://your-domain.xyz'
  const schema = [
    {
      '@context': 'https://schema.org',
      '@type': 'Organization',
      '@id': `${url}/#organization`,
      name: 'Your Org',
      url,
      logo: `${url}/logo.png`,
      description: '...',
      sameAs: ['https://twitter.com/...', 'https://discord.gg/...'],
    },
    {
      '@context': 'https://schema.org',
      '@type': 'FinancialProduct', // or SoftwareApplication, WebApplication
      '@id': `${url}/#product`,
      name: 'Your Product',
      url: `${url}/app`,
      category: 'DeFi',
      description: '...',
      provider: { '@id': `${url}/#organization` },
    },
  ]
  return <JsonLd data={schema} />
}
```

Mount in root layout:
```tsx
// src/app/layout.tsx
<body>
  <OrganizationSchema />
  {children}
</body>
```

### FAQPage schema

Emit alongside any FAQ component. Extract plain text from JSX nodes for the answer field.

```tsx
import { Children, isValidElement, type ReactNode } from 'react'
import { JsonLd } from './seo/json-ld'

const reactNodeToPlainText = (node: ReactNode): string => {
  if (node == null || typeof node === 'boolean') return ''
  if (typeof node === 'string' || typeof node === 'number') return String(node)
  if (Array.isArray(node)) return node.map(reactNodeToPlainText).join('')
  if (isValidElement(node)) {
    return reactNodeToPlainText((node.props as { children?: ReactNode }).children)
  }
  return ''
}

// Inside your FAQ component render:
const faqSchema = {
  '@context': 'https://schema.org',
  '@type': 'FAQPage',
  mainEntity: faqs.map((faq) => ({
    '@type': 'Question',
    name: faq.title,
    acceptedAnswer: {
      '@type': 'Answer',
      text: reactNodeToPlainText(faq.body),
    },
  })),
}
return (
  <>
    <JsonLd data={faqSchema} />
    {/* rest of FAQ UI */}
  </>
)
```

### BreadcrumbList schema

```tsx
// src/components/seo/breadcrumb-schema.tsx
import { JsonLd } from './json-ld'

export interface BreadcrumbItem {
  name: string
  path: string // relative to BASE_URL
}

export function BreadcrumbSchema({ items }: { items: BreadcrumbItem[] }) {
  const BASE_URL = 'https://your-domain.xyz'
  const trail = [{ name: 'Home', path: '/' }, ...items]
  const schema = {
    '@context': 'https://schema.org',
    '@type': 'BreadcrumbList',
    itemListElement: trail.map((item, i) => ({
      '@type': 'ListItem',
      position: i + 1,
      name: item.name,
      item: `${BASE_URL}${item.path === '/' ? '' : item.path}`,
    })),
  }
  return <JsonLd data={schema} />
}
```

Mount in page-level layouts:
```tsx
export default function StakingLayout({ children }) {
  return (
    <>
      <BreadcrumbSchema items={[{ name: 'Staking', path: '/staking' }]} />
      {children}
    </>
  )
}
```

### HowTo schema (tutorials)

```tsx
const howToSchema = {
  '@context': 'https://schema.org',
  '@type': 'HowTo',
  name: 'How to do X',
  description: '...',
  totalTime: 'PT5M',
  step: steps.map((step, i) => ({
    '@type': 'HowToStep',
    position: i + 1,
    name: step.name,
    text: step.text,
    url: `${BASE_URL}/tutorial#step-${i + 1}`,
  })),
}
```

---

## Page Metadata

### Root metadata (shared-metadata.ts)

```ts
// src/app/shared-metadata.ts
import type { Metadata } from 'next'

const APP_TITLE = 'Brand | Tagline'
const APP_DESCRIPTION = '...'

export const defaultMetadata: Metadata = {
  title: APP_TITLE,
  description: APP_DESCRIPTION,
  metadataBase: new URL('https://your-domain.xyz'),
  // GSC verification via env var — set NEXT_PUBLIC_GSC_VERIFICATION in prod
  ...(process.env.NEXT_PUBLIC_GSC_VERIFICATION
    ? { verification: { google: process.env.NEXT_PUBLIC_GSC_VERIFICATION } }
    : {}),
}

export const ogMetadata: Metadata['openGraph'] = {
  title: APP_TITLE,
  description: APP_DESCRIPTION,
  type: 'website',
  images: ['/og-image.png'],
}

export const twitterMetadata: Metadata['twitter'] = {
  title: APP_TITLE,
  description: APP_DESCRIPTION,
  card: 'summary_large_image',
  images: ['/og-image.png'],
}
```

### Page-level metadata with SEO keywords + canonical

```ts
// src/app/(dApp)/staking/layout.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Primary Keyword — Secondary Keyword | Brand',
  description: '140-160 chars. Include primary keyword in first sentence.',
  keywords: ['primary keyword', 'secondary keyword', 'brand keyword'],
  alternates: {
    canonical: '/staking', // prevents UTM param variants from being indexed separately
  },
}
```

### SEO title rules

- Under 60 characters
- Primary keyword first, brand last (after `|`)
- Human-readable promise, not keyword string
- Good: `Real-Time Collaboration for Distributed Teams | Acme`
- Bad: `Acme | The Best All-In-One Platform for Distributed Teams`

### Meta description rules

- 140–160 characters
- Include primary keyword in first sentence
- End with a value proposition or CTA
- Match the actual page content (Google replaces mismatched descriptions)

---

## Sitemap

### sitemap.ts with priorities

```ts
// src/app/sitemap.ts
import { MetadataRoute } from 'next'

type SitemapRoute = {
  path: string
  priority?: number
  changeFrequency?: MetadataRoute.Sitemap[number]['changeFrequency']
}

const BASE_URL = 'https://your-domain.xyz'

const coreRoutes: SitemapRoute[] = [
  { path: '/', priority: 1.0, changeFrequency: 'daily' },
  { path: '/app', priority: 0.9, changeFrequency: 'daily' },
  { path: '/blog', priority: 0.8, changeFrequency: 'weekly' },
  { path: '/terms', priority: 0.3, changeFrequency: 'yearly' },
]

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  // Add dynamic routes from CMS
  const dynamicRoutes = await fetchDynamicRoutes()
  const lastModified = new Date().toISOString()

  return [
    ...coreRoutes.map(({ path, priority, changeFrequency }) => ({
      url: `${BASE_URL}${path}`,
      lastModified,
      priority,
      changeFrequency,
    })),
    ...dynamicRoutes,
  ]
}
```

### robots.ts

```ts
// src/app/robots.ts
export default function robots() {
  return {
    rules: [{ userAgent: '*', allow: '/' }],
    sitemap: 'https://your-domain.xyz/sitemap.xml',
  }
}
```

---

## Google Search Console

### Verification via env var

Set `NEXT_PUBLIC_GSC_VERIFICATION` in prod environment:
1. In GSC: Add property → URL prefix → HTML tag method → copy the `content` value
2. Set env var: `NEXT_PUBLIC_GSC_VERIFICATION=<token>`
3. The `shared-metadata.ts` pattern above renders it automatically
4. Deploy → click Verify in GSC

### Post-verification checklist

- Submit `sitemap.xml` in GSC → Sitemaps
- Request indexing for priority pages via URL Inspection
- Link GSC → GA4 (Admin → Product links → Search Console links)
- Add referral exclusions for OAuth callback domains (e.g., privy.io, auth providers) to prevent self-referral inflation

---

## Validation

- **Rich Results Test:** paste each key URL into [search.google.com/test/rich-results](https://search.google.com/test/rich-results) — must detect schemas with no errors
- **SSR check:** `curl -s <url> | grep 'application/ld+json'` — schema must be in the initial HTML, not client-rendered
- **View Source:** confirm `<meta name="google-site-verification">` appears in `<head>`
- **Sitemap:** `https://your-domain.xyz/sitemap.xml` returns 200 with all expected routes

---

## Common schemas for DeFi / Web3

| Schema type | Use case |
|---|---|
| `Organization` | Brand identity, social links, logo |
| `FinancialProduct` | Staking, lending, yield products |
| `SoftwareApplication` | dApp itself |
| `FAQPage` | Any page with Q&A content |
| `HowTo` | Tutorial / step-by-step pages |
| `BreadcrumbList` | Navigation trail for all key pages |
| `Article` | Blog posts, entity pages, guides |

---

## Anti-patterns

- Don't emit schema only on the client side — Google crawls SSR HTML. Use server components or server-rendered scripts.
- Don't stuff keywords into meta descriptions — Google detects and ignores it.
- Don't use the same title/description across multiple pages — each page needs a unique pair.
- Don't hardcode GSC verification tokens in source — use env vars so they can rotate without deploys.
- Don't skip `alternates.canonical` on pages that receive UTM-tagged traffic — without it, `?utm_source=twitter` gets indexed as a separate page.
