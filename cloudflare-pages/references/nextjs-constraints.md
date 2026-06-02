# Next.js Constraints on Cloudflare Edge Runtime

## What is NOT available

| Feature | Status | Alternative |
|---------|--------|-------------|
| `fs`, `path`, `child_process` | Not available | Use Web APIs or KV/R2 bindings |
| Puppeteer / headless Chrome | Not available without paid Browser Rendering binding | Use `window.print()` + `@media print` CSS |
| `src/proxy.ts` (Next.js 16 middleware convention) | Not supported by OpenNext yet | Use `src/middleware.ts` with a `default` export |
| Long-running background jobs | No persistent threads | Use Cloudflare Queues or Durable Objects |

## Async Params (Next.js 15+)

In page and layout components, `params` and `searchParams` are Promises:

```ts
export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params  // always await before accessing fields
  ...
}
```

## Middleware

OpenNext requires `src/middleware.ts` with a named `default` export:

```ts
// src/middleware.ts
import { NextRequest, NextResponse } from "next/server"

export default function middleware(request: NextRequest) {
  // auth checks, redirects, etc.
}

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
}
```

Do NOT create both `proxy.ts` and `middleware.ts` simultaneously.

## Environment Variables

- Variables prefixed `NEXT_PUBLIC_` are inlined at build time and exposed to the browser.
- Server-only variables (without `NEXT_PUBLIC_`) are available in Server Components and API routes via `process.env.NAME`.
- Secrets set via `wrangler secret put` are available as `process.env.NAME` in server-side code only.

## PDF Export

Puppeteer is not available on Cloudflare Pages without the paid Browser Rendering binding. Use the print approach instead:

1. Create a dedicated `/print` route that renders all report pages stacked vertically
2. Use `useEffect(() => { window.print() }, [])` to trigger the browser print dialog
3. Use `@media print` CSS: `page-break-after: always`, `@page { size: A4; margin: 14mm 18mm }`
4. Recharts SVGs are real DOM elements and print natively without issues
