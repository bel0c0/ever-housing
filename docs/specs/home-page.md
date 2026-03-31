# Home Page Spec

**Status:** IN PROGRESS
**Route:** `/`
**Last updated:** 2026-03-30
**Author:** ui-designer agent

---

## Purpose

The home page is the primary entry point for ever-housing. It must immediately communicate trust, showcase available properties, and guide visitors toward searching or browsing listings. The page should feel premium yet approachable, load fast, and photograph well for social sharing.

## User Story

> As a prospective homebuyer or renter, I want to land on a polished, professional page that lets me immediately search for properties or browse featured listings, so I can quickly determine whether this platform has what I need.

---

## Page Sections

### 1. Navigation Bar

**Purpose:** Persistent wayfinding across all pages.

**Layout:**
- Sticky, full-width bar at top (`position: sticky; top: 0; z-index: 50`)
- Height: 64px
- Background: `neutral-0` (#FFFFFF) with `border-b border-neutral-200`
- On scroll: add `shadow-sm` via JS/CSS scroll detection
- Max content width: `container-xl` (1280px), centered with auto margins
- Horizontal padding: `px-4 md:px-6 lg:px-8`

**Content:**
- **Left:** Logo (ever-housing wordmark, DM Serif Display, `text-primary-500`)
- **Center/Right (desktop, lg+):** Nav links -- Home, Listings, About, Contact
- **Far right (desktop):** Accent CTA Button -- "List Your Property"
- **Right (mobile, < lg):** Hamburger menu icon (`neutral-700`), opens mobile Sheet overlay

**Nav link styles:** `font-body text-sm font-medium text-neutral-600 hover:text-primary-500` with 2px bottom underline on active page using `primary-500`

**Mobile menu (Sheet):**
- Slides in from right
- Full-height overlay with `neutral-0` background
- Stacked nav links with `py-3 border-b border-neutral-100` between items
- CTA button at bottom of sheet

**shadcn components:** `Sheet`, `SheetTrigger`, `SheetContent`, `Button`, `NavigationMenu` (optional for desktop)

**Responsive behavior:**
| Breakpoint | Behavior |
|------------|----------|
| Mobile (< lg) | Logo left, hamburger right. Nav links hidden. |
| Desktop (lg+) | Logo left, nav links right, CTA button far right. |

---

### 2. Hero Section

**Purpose:** Emotional hook and primary search entry point. This is the screenshot-worthy moment.

**Layout:**
- Full-width section, min-height: `80vh` on desktop, `70vh` on mobile
- Background: Gradient overlay on top of a background image
  - Image: aspirational home exterior or neighborhood (generated via Nano Banana 2)
  - Overlay: `linear-gradient(to bottom, rgba(6,16,28,0.65) 0%, rgba(26,79,139,0.55) 100%)` -- uses primary-900 to primary-500 at reduced opacity
- Content centered vertically and horizontally
- Max content width: `container-lg` (1024px)
- Padding: `px-4 md:px-6 pt-24 pb-16 md:py-24 lg:py-32`

**Content (stacked, centered):**

1. **Overline label** (optional):
   - Text: "YOUR NEXT HOME AWAITS"
   - Style: `text-overline` -- 12px, semibold, uppercase, letter-spacing 0.05em
   - Color: `accent-400` (#FBBF24) on the dark overlay
   - Margin bottom: `mb-4`

2. **Headline:**
   - Text: "Find the Home You've Always Dreamed Of"
   - Font: DM Serif Display, `text-display` (48px/56px)
   - Color: `neutral-0` (#FFFFFF)
   - Max-width: 720px, centered
   - Mobile: scale down to `text-h1` (36px/44px)
   - Margin bottom: `mb-4`

3. **Subtitle:**
   - Text: "Browse thousands of verified listings across top neighborhoods. Your perfect home is just a search away."
   - Font: Inter, `text-body-lg` (18px/28px), regular weight
   - Color: `neutral-200` (#E5E7EB) -- slightly muted white
   - Max-width: 600px, centered
   - Margin bottom: `mb-8 md:mb-10`

4. **Search bar (hero search):**
   - Container: `bg-white rounded-xl shadow-xl p-2 md:p-3`
   - Layout: horizontal row on desktop (lg+), stacked on mobile
   - Three input fields + one submit button:

   | Field | Placeholder | Icon | Type |
   |-------|-------------|------|------|
   | Location | "City, neighborhood, or ZIP" | MapPin (Lucide) | Text input |
   | Property Type | "Any type" | Home (Lucide) | Select dropdown |
   | Price Range | "Any price" | DollarSign (Lucide) | Select dropdown |

   - Input styling: `bg-neutral-50 border-none rounded-md px-4 py-3 text-neutral-800 placeholder:text-neutral-400 focus:ring-2 focus:ring-primary-500/20`
   - Desktop: inputs side-by-side with `gap-2`, each flex-1. Vertical dividers (`border-r border-neutral-200`) between fields.
   - Mobile: inputs stacked with `gap-2`
   - Submit button: Accent CTA style -- `bg-accent-500 hover:bg-accent-600 text-white rounded-md px-6 py-3 font-bold shadow-md`
     - Text: "Search" with Search (Lucide) icon
     - Full width on mobile, fixed width on desktop

5. **Trust indicators** (below search bar):
   - Text: "2,500+ Listings | 98% Satisfaction | Trusted Since 2020"
   - Font: `text-body-sm`, `font-medium`
   - Color: `neutral-300` (#D1D5DB)
   - Margin top: `mt-6`
   - Items separated by `dot` or `|` character

**shadcn components:** `Input`, `Select`, `SelectTrigger`, `SelectContent`, `SelectItem`, `Button`

**Responsive behavior:**
| Breakpoint | Behavior |
|------------|----------|
| Mobile (< md) | Headline shrinks to h1 size. Search inputs stack vertically. Button full-width. |
| Tablet (md-lg) | Headline at display size. Search starts to flow horizontally. |
| Desktop (lg+) | Full display typography. Search bar is one horizontal row. |

---

### 3. Featured Listings

**Purpose:** Showcase 3-6 top properties to build confidence and encourage browsing.

**Layout:**
- Section padding: `py-12 md:py-16 lg:py-24`
- Background: `neutral-0` (#FFFFFF)
- Max content width: `container-xl` (1280px), centered
- Horizontal padding: `px-4 md:px-6 lg:px-8`

**Content:**

1. **Section header:**
   - Overline: "FEATURED PROPERTIES" -- `text-overline text-secondary-500 mb-2`
   - Heading: "Handpicked Homes for You" -- DM Serif Display, `text-h2` (28px/36px), `text-neutral-800`
   - Subtitle: "Explore our curated selection of exceptional properties." -- `text-body text-neutral-500 mt-2`
   - "View All Listings" link aligned right on desktop, below subtitle on mobile -- `text-primary-500 hover:text-primary-600 font-medium text-sm` with arrow icon
   - Header and link use `flex justify-between items-end` on desktop

2. **Property card grid:**
   - Grid: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8`
   - Margin top: `mt-8 md:mt-10`
   - Show 3 cards on desktop (one row), 6 total if data available (2 rows)

3. **Property Listing Card** (per card):
   - Container: `bg-white border border-neutral-200 rounded-lg shadow-md hover:shadow-lg hover:-translate-y-0.5 transition-all duration-200 overflow-hidden cursor-pointer`
   - **Image area:**
     - Aspect ratio: 4/3 (`aspect-[4/3]`)
     - `object-cover w-full`
     - Top-left badge overlay: "Featured" badge -- `bg-accent-500 text-white text-[11px] font-bold uppercase tracking-wide px-2.5 py-1 rounded-sm` positioned `absolute top-3 left-3`
     - Top-right: heart/save icon button -- `absolute top-3 right-3`, 36px circle, `bg-white/80 backdrop-blur-sm hover:bg-white` with Heart (Lucide) icon
   - **Card body** (`p-4`):
     - Price: `text-[22px] font-bold text-primary-700` -- e.g., "$425,000"
     - Address line 1: `text-body font-medium text-neutral-800 mt-1` -- e.g., "123 Oak Avenue"
     - Address line 2: `text-body-sm text-neutral-500` -- e.g., "Austin, TX 78701"
     - Metadata row: `flex items-center gap-3 mt-3 text-body-sm font-medium text-neutral-500`
       - "3 Beds" with Bed icon
       - "2 Baths" with Bath icon
       - "1,850 sqft" with Maximize icon
       - Items separated by middle dots or icon+text pairs
     - Property type badge: `mt-3` -- `bg-primary-50 text-primary-600 text-xs font-semibold px-2.5 py-1 rounded-full` -- e.g., "Single Family"

**shadcn components:** `Card`, `CardContent`, `Badge`, `Button` (icon variant for heart), `AspectRatio`

**Responsive behavior:**
| Breakpoint | Behavior |
|------------|----------|
| Mobile (< md) | 1 column, full-width cards. Show 3 cards with "View All" button below. |
| Tablet (md-lg) | 2 columns. |
| Desktop (lg+) | 3 columns. Section header and "View All" link on same row. |

---

### 4. Value Proposition -- Why Choose Us

**Purpose:** Build trust and differentiate from competitors. Three concise selling points.

**Layout:**
- Section padding: `py-12 md:py-16 lg:py-24`
- Background: `primary-50` (#EBF0F7) -- light navy tint for visual separation
- Max content width: `container-xl` (1280px), centered
- Horizontal padding: `px-4 md:px-6 lg:px-8`

**Content:**

1. **Section header** (centered):
   - Heading: "Why Families Choose ever-housing" -- DM Serif Display, `text-h2`, `text-neutral-800`
   - Subtitle: "We make finding your next home simple, transparent, and stress-free." -- `text-body text-neutral-500 mt-2 max-w-lg mx-auto`

2. **Three value cards:**
   - Layout: `grid grid-cols-1 md:grid-cols-3 gap-6 lg:gap-8 mt-10 md:mt-12`
   - Each card: `bg-white rounded-xl p-6 md:p-8 shadow-md text-center`

   | Card | Icon | Title | Description |
   |------|------|-------|-------------|
   | 1 | Shield (Lucide) | "Verified Listings" | "Every property is verified by our team. No surprises, no scams -- just real homes." |
   | 2 | Star (Lucide) | "Premium Quality" | "We curate only the best properties that meet our strict quality standards." |
   | 3 | Zap (Lucide) | "Fast & Simple" | "From search to move-in, our streamlined process saves you time and hassle." |

   - Icon container: `w-14 h-14 rounded-full bg-secondary-50 flex items-center justify-center mx-auto mb-4`
   - Icon: `w-7 h-7 text-secondary-500`
   - Title: Inter, `text-h4` (18px), `font-semibold text-neutral-800 mb-2`
   - Description: `text-body-sm text-neutral-500 leading-relaxed`

**shadcn components:** `Card`, `CardHeader`, `CardContent`

**Responsive behavior:**
| Breakpoint | Behavior |
|------------|----------|
| Mobile (< md) | 1 column, cards stacked. |
| Tablet/Desktop (md+) | 3 columns, equal width. |

---

### 5. CTA Banner

**Purpose:** Drive action -- encourage visitors to browse all listings or get in touch.

**Layout:**
- Section padding: `py-12 md:py-16 lg:py-20`
- Background: `primary-500` (#1A4F8B)
- Full-width with content constrained to `container-lg` (1024px), centered
- Horizontal padding: `px-4 md:px-6 lg:px-8`
- Text centered

**Content:**

1. **Headline:** "Ready to Find Your Perfect Home?" -- DM Serif Display, `text-h1` (36px/44px) on desktop, `text-h2` on mobile, `text-white`
2. **Subtitle:** "Join thousands of happy homeowners who found their dream home through ever-housing." -- `text-body-lg text-primary-100 mt-3 max-w-xl mx-auto`
3. **Button row:** `flex flex-col sm:flex-row gap-3 justify-center mt-8`
   - Primary CTA: Accent CTA Button -- "Browse Listings" -- `bg-accent-500 hover:bg-accent-600 text-white rounded-md px-8 py-3.5 font-bold shadow-md hover:shadow-lg transition-all duration-150`
   - Secondary CTA: Ghost/outline on dark -- "Contact Us" -- `bg-transparent border border-white/30 hover:bg-white/10 text-white rounded-md px-8 py-3.5 font-semibold transition-all duration-150`

**shadcn components:** `Button`

**Responsive behavior:**
| Breakpoint | Behavior |
|------------|----------|
| Mobile (< sm) | Headline at h2 size. Buttons stack vertically, full width. |
| Desktop (sm+) | Headline at h1 size. Buttons side by side, auto width. |

---

### 6. Footer

**Purpose:** Secondary navigation, contact info, legal, and social links.

**Layout:**
- Background: `primary-800` (#0B2038)
- Section padding: `py-12 md:py-16`
- Max content width: `container-xl` (1280px), centered
- Horizontal padding: `px-4 md:px-6 lg:px-8`

**Content:**

1. **Main footer grid:** `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 lg:gap-12`

   | Column | Content |
   |--------|---------|
   | Brand | Logo (white variant), 2-line company description (`text-body-sm text-primary-200`), social icons row (Facebook, Instagram, Twitter/X, LinkedIn) using Lucide icons, `text-primary-300 hover:text-white` |
   | Quick Links | "Quick Links" heading (`text-body-sm font-semibold text-white uppercase tracking-wide mb-4`), links: Home, Listings, About, Contact -- `text-body-sm text-primary-200 hover:text-white` with `py-1.5` spacing |
   | Property Types | "Property Types" heading, links: Single Family, Condo, Townhouse, Apartment, Land |
   | Contact | "Contact Us" heading, items: address with MapPin icon, phone with Phone icon, email with Mail icon -- `text-body-sm text-primary-200` |

2. **Divider:** `border-t border-primary-700 mt-8 md:mt-12 pt-6 md:pt-8`

3. **Bottom bar:** `flex flex-col md:flex-row justify-between items-center gap-2`
   - Copyright: "2026 ever-housing. All rights reserved." -- `text-caption text-primary-300`
   - Legal links: "Privacy Policy | Terms of Service" -- `text-caption text-primary-300 hover:text-white`

**shadcn components:** `Separator`

**Responsive behavior:**
| Breakpoint | Behavior |
|------------|----------|
| Mobile (< md) | 1 column, all sections stacked. Center-aligned text. |
| Tablet (md-lg) | 2 columns. |
| Desktop (lg+) | 4 columns. |

---

## Props and State

### Page-level State

| State | Type | Default | Description |
|-------|------|---------|-------------|
| `featuredListings` | `PropertyListing[]` | `[]` | Array of 3-6 featured property objects |
| `searchLocation` | `string` | `""` | Hero search -- location input value |
| `searchType` | `string` | `""` | Hero search -- property type select value |
| `searchPrice` | `string` | `""` | Hero search -- price range select value |
| `isScrolled` | `boolean` | `false` | Whether page has scrolled past 0 (for nav shadow) |
| `mobileMenuOpen` | `boolean` | `false` | Whether mobile nav sheet is open |

### PropertyListing Type

```ts
type PropertyListing = {
  id: string;
  slug: string;
  title: string;         // e.g., "123 Oak Avenue"
  city: string;
  state: string;
  zip: string;
  price: number;
  beds: number;
  baths: number;
  sqft: number;
  type: string;          // "Single Family" | "Condo" | "Townhouse" | etc.
  imageUrl: string;
  isFeatured: boolean;
  isSaved: boolean;
};
```

---

## Full shadcn/ui Components List

| Component | Usage |
|-----------|-------|
| `Button` | Nav CTA, hero search submit, CTA banner buttons, card save icon |
| `Input` | Hero search location field |
| `Select`, `SelectTrigger`, `SelectContent`, `SelectItem` | Hero search property type and price range |
| `Card`, `CardContent` | Property listing cards, value proposition cards |
| `Badge` | Featured badge, property type badge |
| `Sheet`, `SheetTrigger`, `SheetContent` | Mobile navigation overlay |
| `Separator` | Footer divider |
| `AspectRatio` | Property card image area |
| `NavigationMenu` (optional) | Desktop nav links |

---

## Interactions and Animations

### Scroll Behavior

| Trigger | Animation | Spec |
|---------|-----------|------|
| Page scrolls past 0px | Nav bar gains shadow | Add `shadow-sm` class. Transition: `duration-normal` (150ms). |
| Sections enter viewport | Fade-in and slight upward slide | `opacity: 0 -> 1`, `translateY(16px) -> 0`. Duration: `duration-slow` (300ms). Easing: `easing-out`. Stagger children by 100ms. Use Intersection Observer or Framer Motion `whileInView`. |

### Hover States

| Element | Hover Effect |
|---------|-------------|
| Nav links | Color shift `neutral-600` to `primary-500`. Duration: `duration-fast` (100ms). |
| Property cards | `shadow-md` to `shadow-lg`, `translateY(-2px)`. Duration: `duration-slow` (200ms). |
| Card save (heart) icon | Heart icon fills or changes color to `error` (#EF4444). |
| All buttons | Background darkens one shade (see button token specs). `duration-normal` (150ms). |
| Footer links | Color shift `primary-200` to `white`. `duration-fast` (100ms). |
| "View All Listings" link | Underline appears, arrow icon shifts right 4px. |

### Focus States

| Element | Focus Effect |
|---------|-------------|
| All interactive elements | `ring-2 ring-primary-500/20 ring-offset-2`. Visible only on keyboard navigation (`:focus-visible`). |
| Search inputs | `ring-2 ring-primary-500/20`, border color shifts to `primary-500`. |

### Click / Active States

| Element | Active Effect |
|---------|-------------|
| Buttons | Background darkens two shades (e.g., primary-500 to primary-700). |
| Property cards | Navigate to `/listings/[slug]`. |
| Hero search submit | Navigate to `/listings?location=X&type=Y&price=Z`. |
| Save (heart) button | Toggle `isSaved` state, filled/outline heart icon swap. |

### Loading / Empty States

| State | Behavior |
|-------|----------|
| Featured listings loading | Show 3 skeleton cards: `rounded-lg bg-neutral-100 animate-pulse` with placeholder image block and 3 text lines. |
| Featured listings empty | Show message: "No featured listings right now. Browse all listings." with secondary button linking to `/listings`. |

---

## Accessibility Requirements

1. **Landmarks:** Use semantic HTML -- `<header>` for nav, `<main>` for page content, `<section>` with `aria-labelledby` for each section, `<footer>` for footer.
2. **Skip link:** Hidden "Skip to main content" link before the nav bar, visible on focus. Links to `#main-content`.
3. **Heading hierarchy:** Single `<h1>` in hero. `<h2>` for each section header. `<h3>` for card titles.
4. **Images:** All property images have descriptive `alt` text (e.g., "Front exterior of 123 Oak Avenue, a two-story single family home"). Hero background image is decorative (`alt=""`).
5. **Color contrast:** All text meets WCAG 2.1 AA. Accent-500 on white is 3.4:1 -- use only for large text (18px+) or icons paired with text labels. On dark backgrounds (hero, CTA, footer), use `white` or `primary-100` text.
6. **Keyboard navigation:** All interactive elements are reachable via Tab. Enter/Space activates buttons. Escape closes mobile sheet. Select dropdowns are navigable with arrow keys.
7. **Screen readers:** Property cards include `aria-label` summarizing the listing (price, address, beds/baths). Save button: `aria-label="Save 123 Oak Avenue to favorites"` / `aria-pressed` toggling.
8. **Reduced motion:** Wrap scroll animations in `@media (prefers-reduced-motion: no-preference)`. Disable translateY on cards and fade-in animations when reduced motion is preferred.
9. **Touch targets:** All interactive elements are minimum 44x44px touch target on mobile.

---

## Graphics Needed

| Asset | Description | Format | Dimensions | Generation |
|-------|-------------|--------|------------|------------|
| Hero background | Aspirational home exterior, warm lighting, neighborhood feel | WebP + JPEG fallback | 1920x1080 (provide 2x) | Nano Banana 2 |
| Property card placeholders | 3-6 different home exterior photos | WebP | 800x600 (4:3) | Nano Banana 2 |
| OG image | "ever-housing" branded share card with hero visual | PNG | 1200x630 | Nano Banana 2 |
| Favicon | Simplified "eh" monogram or house icon, navy on transparent | SVG + ICO | 32x32, 16x16 | Nano Banana 2 |
| Logo (white variant) | For footer on dark background | SVG | Auto | Nano Banana 2 |

---

## Implementation Notes

- This page is a static/SSG page in Next.js App Router. Featured listings can be hardcoded for v1 (no database) and later pulled from Supabase.
- Use `next/image` with priority loading for the hero background and first 3 property card images.
- Search bar on the hero does not perform a live search -- it navigates to `/listings` with query parameters.
- Consider extracting `PropertyCard`, `SectionHeader`, `HeroSearch`, and `Footer` as reusable components since they will be used on other pages.
- The nav bar and footer should be layout-level components in `app/layout.tsx` so they persist across pages.
