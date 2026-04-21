---
description: GA4/GTM analytics for Next.js SPAs — SPA pageview tracking, custom event helpers, conversion tracking, purchase events, micro-conversion funnels, and UTM tagging. Use when adding Google Analytics, fixing SPA pageview tracking, implementing event tracking, setting up conversion funnels, configuring GTM, or adding UTM campaign attribution.
allowed-tools: Read, Glob, Grep, Edit, Write, Bash, WebSearch, WebFetch
model: opus
---

# GA4 Analytics for Next.js

Patterns for wiring GA4 via Google Tag Manager in Next.js 14+ App Router SPAs. Covers the SPA pageview bug fix, centralized event tracking, conversion values, and the `purchase` event for monetization reports.

## Architecture

```
Frontend (Next.js)          GTM Container              GA4 Property
─────────────────          ─────────────              ────────────
GoogleTagManager component → loads container
sendGTMEvent({ event })    → pushes to dataLayer
                           → triggers fire           → events recorded
                           → GA4 tags map params     → reports populate
```

- **Frontend** pushes events to `window.dataLayer` via `sendGTMEvent` from `@next/third-parties/google`.
- **GTM** consumes dataLayer events via Custom Event triggers and forwards them to GA4 via GA4 Event tags.
- **GA4** receives the events and populates reports.

Frontend code never references a GA4 Measurement ID (`G-XXXXXXXX`) — only the GTM container ID.

---

## Setup

### 1. Install GTM in root layout

```tsx
// src/app/layout.tsx
import { GoogleTagManager } from '@next/third-parties/google'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      {process.env.NEXT_PUBLIC_GTM_ID && (
        <GoogleTagManager gtmId={process.env.NEXT_PUBLIC_GTM_ID} />
      )}
      <body>
        {children}
        <AnalyticsTracker />
      </body>
    </html>
  )
}
```

Gate behind `NEXT_PUBLIC_GTM_ID` env var so dev environments don't pollute the prod container.

### 2. Fix the SPA pageview bug

Next.js App Router does NOT fire `page_view` on client-side route changes. This causes 95%+ of landing pages to show as `(not set)` in GA4 reports. The fix is a custom hook.

```ts
// src/lib/analytics/use-track-pageview.ts
'use client'

import { sendGTMEvent } from '@next/third-parties/google'
import { usePathname, useSearchParams } from 'next/navigation'
import { useEffect, useRef } from 'react'

export function useTrackPageview() {
  const pathname = usePathname()
  const searchParams = useSearchParams()
  const isFirstRender = useRef(true)

  useEffect(() => {
    // Skip first render — GTM fires its own page_view on initial load
    if (isFirstRender.current) {
      isFirstRender.current = false
      return
    }

    const search = searchParams?.toString() ?? ''
    const pagePath = search ? `${pathname}?${search}` : pathname

    sendGTMEvent({
      event: 'page_view',
      page_path: pagePath,
      page_search: search,
      page_title: typeof document !== 'undefined' ? document.title : '',
      page_location: typeof window !== 'undefined' ? window.location.href : '',
    })
  }, [pathname, searchParams])
}
```

Mount it once via a client component:

```tsx
// src/components/analytics-tracker.tsx
'use client'

import { Suspense } from 'react'
import { useTrackPageview } from '@/lib/analytics/use-track-pageview'

function PageviewTracker() {
  useTrackPageview()
  return null
}

// Suspense required because useSearchParams needs it in App Router
export function AnalyticsTracker() {
  return (
    <Suspense fallback={null}>
      <PageviewTracker />
    </Suspense>
  )
}
```

**GTM-side:** create a Custom Event trigger for `page_view`, wire it to a GA4 Event tag that maps `page_path` / `page_title` / `page_location` from Data Layer Variables.

### 3. Centralized event helpers

Never scatter raw `sendGTMEvent` calls across components. Centralize in one file — typed, named, with computed values.

```ts
// src/lib/analytics/events.ts
import { sendGTMEvent } from '@next/third-parties/google'

// Helper: parse amount strings safely
const parseAmount = (amount: string): number => {
  const n = parseFloat(amount)
  return Number.isFinite(n) ? n : 0
}

const computeUsdValue = (
  amount: string,
  tokenPriceUsd: number | undefined,
): number | undefined => {
  if (!tokenPriceUsd || tokenPriceUsd <= 0) return undefined
  const parsed = parseAmount(amount)
  if (parsed <= 0) return undefined
  return parsed * tokenPriceUsd
}

// ── Wallet ───────────────────────────────────────
export const trackWalletConnectInitiated = () => {
  sendGTMEvent({ event: 'wallet_connect_initiated' })
}

// ── Micro-conversions (funnel diagnosis) ─────────
export const trackPageViewed = (pageName: string) => {
  sendGTMEvent({ event: `${pageName}_page_viewed` })
}

export const trackAmountEntered = (args: { page: string; amount: string }) => {
  sendGTMEvent({ event: `${args.page}_amount_entered`, amount: args.amount })
}

// ── Primary conversions ──────────────────────────
export const trackActionInitiated = (args: {
  action: string
  chain: string
  amount: string
}) => {
  sendGTMEvent({
    event: `${args.action}_initiated`,
    chain: args.chain,
    amount: args.amount,
  })
}

export const trackActionConfirmed = (args: {
  action: string
  chain: string
  amount: string
  txHash: string
  tokenPriceUsd?: number
}) => {
  const valueUsd = computeUsdValue(args.amount, args.tokenPriceUsd)

  // Internal event for custom reports
  sendGTMEvent({
    event: `${args.action}_confirmed`,
    chain: args.chain,
    amount: args.amount,
    txHash: `tx_${args.txHash}`,
    value: valueUsd,
    currency: valueUsd !== undefined ? 'USD' : undefined,
  })

  // GA4-recommended `purchase` event — unlocks Monetization reports
  if (valueUsd !== undefined) {
    sendGTMEvent({
      event: 'purchase',
      transaction_id: args.txHash,
      value: valueUsd,
      currency: 'USD',
      items: [
        {
          item_id: args.action,
          item_name: `${args.action} action`,
          item_category: args.action,
          price: valueUsd,
          quantity: 1,
        },
      ],
    })
  }
}
```

### 4. Using event helpers in components

```tsx
// In a staking widget
import { trackActionInitiated, trackActionConfirmed } from '@/lib/analytics/events'

// Before tx submission
trackActionInitiated({ action: 'stake', chain: selectedChain.name, amount: data.stake })

// After tx confirmation
trackActionConfirmed({
  action: 'stake',
  chain: selectedChain.name,
  amount: data.stake,
  txHash: txResult.transactionHash,
  tokenPriceUsd: priceFromStore,
})
```

---

## Micro-Conversion Events

When a funnel has a large drop-off between two known events, add micro-conversion events between them to diagnose WHERE in the step the user abandons.

Example: 77% drop-off between `wallet_connect` and `stake_initiated`:

```
wallet_connect_initiated  (1814 users)
     │
     ├── staking_page_viewed    ← did they reach the page?
     ├── apr_viewed             ← did they see the APY?
     ├── stake_amount_entered   ← did they type an amount?
     │
stake_initiated           (379 users)
```

### Firing once per session (gating with ref)

Micro-conversion events should fire **once per session**, not on every interaction:

```tsx
const trackedRef = useRef(false)

const maybeTrack = (value: string) => {
  if (trackedRef.current) return
  const parsed = parseFloat(value)
  if (!Number.isFinite(parsed) || parsed <= 0) return
  trackedRef.current = true
  trackAmountEntered({ page: 'stake', amount: value })
}
```

### IntersectionObserver for "viewed" events

For "did the user see X" signals, use IntersectionObserver (works on mobile + desktop):

```tsx
const containerRef = useRef<HTMLDivElement>(null)
const firedRef = useRef(false)

useEffect(() => {
  if (firedRef.current || !containerRef.current) return
  const observer = new IntersectionObserver(
    (entries) => {
      if (entries[0]?.isIntersecting && !firedRef.current) {
        firedRef.current = true
        trackAprViewed()
        observer.disconnect()
      }
    },
    { threshold: 0.5 },
  )
  observer.observe(containerRef.current)
  return () => observer.disconnect()
}, [])
```

---

## The `purchase` Event

GA4 has a built-in `purchase` event that unlocks the entire Monetization report suite (revenue, LTV, conversion rate, ecommerce funnels) without custom dashboards.

### Shape

```ts
sendGTMEvent({
  event: 'purchase',
  transaction_id: txHash,        // unique per tx
  value: amountInUsd,            // numeric, in reporting currency
  currency: 'USD',               // ISO 4217
  items: [{
    item_id: 'stake_mon',
    item_name: 'Liquid stake MON',
    item_category: 'staking',
    price: amountInUsd,
    quantity: 1,
  }],
})
```

### Rules

- **Always include `value` as a number** — not a string. GA4 drops non-numeric values silently.
- **Skip if value is 0 or unavailable** — `purchase` with `value: 0` pollutes Monetization reports.
- **`transaction_id` must be unique** — use the on-chain tx hash. GA4 deduplicates on this field.
- **Fire alongside your internal event** (e.g., `stake_confirmed`), not instead of it. Keep both.

### GTM-side

- Create a Custom Event trigger for `purchase`.
- Create a GA4 Event tag mapping `transaction_id`, `value`, `currency`, `items` from DLVs.
- Mark `purchase` as a Key Event in GA4 Admin.

---

## GTM Configuration Checklist

### Data Layer Variables (DLVs)

Create one per parameter the frontend pushes:

| DLV name | dataLayer key |
|---|---|
| `DLV - page_path` | `page_path` |
| `DLV - page_title` | `page_title` |
| `DLV - page_location` | `page_location` |
| `DLV - value` | `value` |
| `DLV - currency` | `currency` |
| `DLV - transaction_id` | `transaction_id` |
| `DLV - items` | `items` |
| `DLV - chain` | `chain` |
| `DLV - amount` | `amount` |
| `DLV - txHash` | `txHash` |

### Tags

1. **GA4 Configuration** — Measurement ID, trigger: All Pages Initialization
2. **GA4 Event — page_view** — for SPA route changes, trigger: Custom Event `page_view`
3. **GA4 Event — purchase** — maps `transaction_id`, `value`, `currency`, `items`, trigger: Custom Event `purchase`
4. **One GA4 Event tag per custom event** — or a regex-matched generic tag

### GA4 Admin

- Mark key events: `purchase`, `stake_confirmed`, `wallet_connect_initiated`
- Referral exclusions: add OAuth callback domains (privy.io, auth providers, self-domain)
- Audiences: Power Users (triggered stake), Bouncers (single session, no wallet connect)
- Link Search Console property

---

## UTM Tagging

Without UTM parameters on outbound links, GA4 attributes traffic as "Direct / (none)."

### Standard schema

```
https://your-domain.xyz/<path>?utm_source={source}&utm_medium={medium}&utm_campaign={campaign}
```

| Parameter | Values |
|---|---|
| `utm_source` | `twitter`, `discord`, `telegram`, `layer3`, `newsletter`, `partner` |
| `utm_medium` | `social`, `quest`, `email`, `referral`, `paid-social` |
| `utm_campaign` | `kebab-case-campaign-slug` |
| `utm_content` | (optional) variant identifier |

### Example

```
https://example.com/pricing?utm_source=twitter&utm_medium=social&utm_campaign=spring-launch&utm_content=hero-thread
```

### Anti-patterns

- Don't UTM-tag internal links (overwrites the original acquisition source)
- Don't use uppercase or spaces in UTM values (GA4 treats `Twitter` and `twitter` as different sources)
- Don't invent new source names ad-hoc — use a documented standard

---

## Validation

1. Install the **GA4 DebugView** Chrome extension.
2. Open your site → Realtime → DebugView in GA4.
3. Navigate between pages → confirm `page_view` fires on each SPA navigation.
4. Complete a conversion flow → confirm the full event chain appears in order.
5. Confirm `purchase` events carry non-zero `value` and `currency: USD`.

---

## Environment Variables

| Env var | What it does |
|---|---|
| `NEXT_PUBLIC_GTM_ID` | GTM container ID (e.g., `GTM-XXXXXXX`). Unset in dev to skip GTM. |
| `NEXT_PUBLIC_GSC_VERIFICATION` | Google Search Console HTML meta tag token. |

---

## Common pitfalls

| Pitfall | Fix |
|---|---|
| 95% landing pages show `(not set)` | SPA pageview hook not mounted — check `AnalyticsTracker` is in root layout |
| $0.00 revenue in Monetization | `purchase` event missing or `value` sent as string instead of number |
| Events fire twice on page load | `useTrackPageview` not skipping first render — check `isFirstRender` ref |
| Self-referrals inflate Direct traffic | Add OAuth callback domains to GA4 referral exclusions |
| All traffic shows Direct/(none) | Outbound links missing UTM params — implement tagging standard |
| Events fire in dev but not prod | `NEXT_PUBLIC_GTM_ID` not set in prod env |
| GTM preview works but GA4 empty | GA4 tag inside GTM not published — check container version |
