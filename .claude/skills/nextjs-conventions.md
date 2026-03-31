# Next.js Conventions Skill

## App Router File Conventions
- `layout.tsx` — shared UI wrapper, does not re-render on navigation
- `page.tsx` — unique page content, the route becomes accessible
- `loading.tsx` — loading UI shown while page content loads (uses React Suspense)
- `error.tsx` — error boundary for the route segment (must be "use client")
- `not-found.tsx` — UI for 404 within a route segment

## Server vs Client Components
- **Server components** are the default — no directive needed
- Add `"use client"` directive only when you need:
  - `useState`, `useEffect`, `useReducer`
  - Event handlers (`onClick`, `onChange`, etc.)
  - Browser-only APIs (`window`, `document`, `localStorage`)
  - Third-party libraries that use client features
- Keep client components as small and leaf-level as possible

## Data Fetching
- **Server components**: use `fetch()` directly in the component (no useEffect)
- **Route Handlers**: `app/api/[route]/route.ts` for external API calls
- **Server Actions**: `"use server"` functions for mutations (form submissions, data updates)
- Next.js automatically deduplicates identical fetch requests

## Image Optimization
- Always use `next/image` component, never raw `<img>` tags
- Always specify explicit `width` and `height` props
- Use `priority` prop for above-the-fold images (hero, logo)
- Supported formats: automatically serves WebP/AVIF when browser supports

## Font Loading
- Use `next/font/google` for Google Fonts
- Load Inter as default in `src/app/layout.tsx`:
```tsx
import { Inter } from 'next/font/google'
const inter = Inter({ subsets: ['latin'] })
```
- Fonts are self-hosted at build time (no external requests)

## Metadata
- Export `metadata` object from `page.tsx` or `layout.tsx`:
```tsx
export const metadata = {
  title: 'Page Title',
  description: 'Page description',
  openGraph: { images: ['/assets/og/og-image.png'] }
}
```
- Use `generateMetadata` function for dynamic metadata

## Environment Variables
- `NEXT_PUBLIC_` prefix — exposed to client-side JavaScript (use sparingly)
- No prefix — server-only, never sent to browser (use for API keys, secrets)
- `.env.local` — local overrides, never committed to git
- `.env` — default values, can be committed
