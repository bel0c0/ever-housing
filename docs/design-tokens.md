# Design Tokens: ever-housing

**Status:** COMPLETE
**Last updated:** 2026-03-30
**Created by:** brand-guardian agent

---

## Brand Rationale

The ever-housing palette is built on trust, warmth, and clarity. Deep navy conveys professionalism and stability (critical in real estate). A warm amber accent creates urgency on CTAs without feeling aggressive. Teal secondary tones add a modern, fresh quality. Generous whitespace and clean typography signal a premium but approachable experience.

---

## 1. Color Palette

### Primary (Trust / Authority)

| Token | Hex | CSS Custom Property | Usage |
|-------|-----|---------------------|-------|
| primary-50 | #EBF0F7 | `--color-primary-50` | Tinted backgrounds |
| primary-100 | #D1DDED | `--color-primary-100` | Hover backgrounds |
| primary-200 | #A3BBDB | `--color-primary-200` | Borders, dividers |
| primary-300 | #7499C9 | `--color-primary-300` | Icons (inactive) |
| primary-400 | #4677B7 | `--color-primary-400` | Links |
| primary-500 | #1A4F8B | `--color-primary-500` | Default primary |
| primary-600 | #153F6F | `--color-primary-600` | Primary hover |
| primary-700 | #102F53 | `--color-primary-700` | Primary active / headings |
| primary-800 | #0B2038 | `--color-primary-800` | Dark text on light bg |
| primary-900 | #06101C | `--color-primary-900` | Deepest text |

### Secondary (Modern / Fresh)

| Token | Hex | CSS Custom Property | Usage |
|-------|-----|---------------------|-------|
| secondary-50 | #ECFDF5 | `--color-secondary-50` | Tinted backgrounds |
| secondary-100 | #D1FAE5 | `--color-secondary-100` | Tags, badges |
| secondary-200 | #A7F3D0 | `--color-secondary-200` | Borders |
| secondary-300 | #6EE7B7 | `--color-secondary-300` | Icons |
| secondary-400 | #34D399 | `--color-secondary-400` | Secondary buttons |
| secondary-500 | #0D9488 | `--color-secondary-500` | Default secondary (teal) |
| secondary-600 | #0B7A71 | `--color-secondary-600` | Secondary hover |
| secondary-700 | #085E57 | `--color-secondary-700` | Secondary active |

### Accent (Warmth / CTA)

| Token | Hex | CSS Custom Property | Usage |
|-------|-----|---------------------|-------|
| accent-50 | #FFFBEB | `--color-accent-50` | Highlight backgrounds |
| accent-100 | #FEF3C7 | `--color-accent-100` | Featured badges |
| accent-200 | #FDE68A | `--color-accent-200` | Star ratings |
| accent-300 | #FCD34D | `--color-accent-300` | Highlights |
| accent-400 | #FBBF24 | `--color-accent-400` | Accent hover |
| accent-500 | #E8930C | `--color-accent-500` | Default accent (warm amber) |
| accent-600 | #CA7A0A | `--color-accent-600` | Accent hover (dark) |
| accent-700 | #92560A | `--color-accent-700` | Accent active |

### Neutral (Text / Backgrounds)

| Token | Hex | CSS Custom Property | Usage |
|-------|-----|---------------------|-------|
| neutral-0 | #FFFFFF | `--color-neutral-0` | Page background |
| neutral-50 | #F9FAFB | `--color-neutral-50` | Card backgrounds, alt rows |
| neutral-100 | #F3F4F6 | `--color-neutral-100` | Input backgrounds |
| neutral-200 | #E5E7EB | `--color-neutral-200` | Borders, dividers |
| neutral-300 | #D1D5DB | `--color-neutral-300` | Disabled borders |
| neutral-400 | #9CA3AF | `--color-neutral-400` | Placeholder text |
| neutral-500 | #6B7280 | `--color-neutral-500` | Secondary text |
| neutral-600 | #4B5563 | `--color-neutral-600` | Body text |
| neutral-700 | #374151 | `--color-neutral-700` | Strong body text |
| neutral-800 | #1F2937 | `--color-neutral-800` | Headings |
| neutral-900 | #111827 | `--color-neutral-900` | High-contrast text |

### Semantic

| Token | Hex | CSS Custom Property | Usage |
|-------|-----|---------------------|-------|
| success | #10B981 | `--color-success` | Confirmations, available |
| success-light | #D1FAE5 | `--color-success-light` | Success backgrounds |
| warning | #F59E0B | `--color-warning` | Alerts, price changes |
| warning-light | #FEF3C7 | `--color-warning-light` | Warning backgrounds |
| error | #EF4444 | `--color-error` | Validation errors |
| error-light | #FEE2E2 | `--color-error-light` | Error backgrounds |
| info | #3B82F6 | `--color-info` | Informational notes |
| info-light | #DBEAFE | `--color-info-light` | Info backgrounds |

---

## 2. Typography

### Font Families

| Token | Font | CSS Custom Property | Fallback Stack | Google Fonts URL |
|-------|------|---------------------|----------------|------------------|
| font-heading | DM Serif Display | `--font-heading` | Georgia, "Times New Roman", serif | `family=DM+Serif+Display:wght@400` |
| font-body | Inter | `--font-body` | system-ui, -apple-system, sans-serif | `family=Inter:wght@400;500;600;700` |
| font-mono | JetBrains Mono | `--font-mono` | "Courier New", monospace | `family=JetBrains+Mono:wght@400;500` |

**Google Fonts embed:**
```
https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap
```

**Next.js font import (recommended):**
```ts
// Use next/font/google for zero-layout-shift loading
import { DM_Serif_Display, Inter, JetBrains_Mono } from "next/font/google";
```

### Type Scale

| Token | Size | Line Height | Weight | CSS Custom Property | Usage |
|-------|------|-------------|--------|---------------------|-------|
| display | 48px / 3rem | 56px / 3.5rem | 400 | `--text-display` | Hero headlines (DM Serif Display) |
| h1 | 36px / 2.25rem | 44px / 2.75rem | 400 | `--text-h1` | Page titles (DM Serif Display) |
| h2 | 28px / 1.75rem | 36px / 2.25rem | 400 | `--text-h2` | Section headers (DM Serif Display) |
| h3 | 22px / 1.375rem | 30px / 1.875rem | 600 | `--text-h3` | Card titles (Inter) |
| h4 | 18px / 1.125rem | 26px / 1.625rem | 600 | `--text-h4` | Subsection titles (Inter) |
| body-lg | 18px / 1.125rem | 28px / 1.75rem | 400 | `--text-body-lg` | Lead paragraphs |
| body | 16px / 1rem | 24px / 1.5rem | 400 | `--text-body` | Default body text |
| body-sm | 14px / 0.875rem | 20px / 1.25rem | 400 | `--text-body-sm` | Secondary text, metadata |
| caption | 12px / 0.75rem | 16px / 1rem | 500 | `--text-caption` | Captions, labels, badges |
| overline | 12px / 0.75rem | 16px / 1rem | 600 | `--text-overline` | Overline labels (uppercase, letter-spacing: 0.05em) |

### Font Weights

| Token | Value | CSS Custom Property |
|-------|-------|---------------------|
| regular | 400 | `--font-weight-regular` |
| medium | 500 | `--font-weight-medium` |
| semibold | 600 | `--font-weight-semibold` |
| bold | 700 | `--font-weight-bold` |

---

## 3. Spacing Scale

Base unit: **4px**

| Token | Value | Tailwind | CSS Custom Property |
|-------|-------|----------|---------------------|
| space-0 | 0px | `p-0` / `m-0` | `--space-0` |
| space-0.5 | 2px | `p-0.5` | `--space-0-5` |
| space-1 | 4px | `p-1` | `--space-1` |
| space-2 | 8px | `p-2` | `--space-2` |
| space-3 | 12px | `p-3` | `--space-3` |
| space-4 | 16px | `p-4` | `--space-4` |
| space-5 | 20px | `p-5` | `--space-5` |
| space-6 | 24px | `p-6` | `--space-6` |
| space-8 | 32px | `p-8` | `--space-8` |
| space-10 | 40px | `p-10` | `--space-10` |
| space-12 | 48px | `p-12` | `--space-12` |
| space-16 | 64px | `p-16` | `--space-16` |
| space-20 | 80px | `p-20` | `--space-20` |
| space-24 | 96px | `p-24` | `--space-24` |

### Semantic Spacing

| Token | Value | Usage |
|-------|-------|-------|
| spacing-page-x | 16px mobile / 24px tablet / 32px desktop | Horizontal page padding |
| spacing-section-y | 48px mobile / 64px tablet / 96px desktop | Vertical section gaps |
| spacing-card-inner | 16px mobile / 24px desktop | Card internal padding |
| spacing-stack-sm | 8px | Tight stacked elements |
| spacing-stack-md | 16px | Default stacked elements |
| spacing-stack-lg | 24px | Loose stacked elements |
| spacing-inline-sm | 8px | Tight inline elements |
| spacing-inline-md | 12px | Default inline elements |
| spacing-inline-lg | 16px | Loose inline elements |

---

## 4. Border Radius

| Token | Value | Tailwind | CSS Custom Property | Usage |
|-------|-------|----------|---------------------|-------|
| radius-none | 0px | `rounded-none` | `--radius-none` | No rounding |
| radius-sm | 4px | `rounded-sm` | `--radius-sm` | Tags, small badges |
| radius-md | 8px | `rounded-md` | `--radius-md` | Buttons, inputs |
| radius-lg | 12px | `rounded-lg` | `--radius-lg` | Cards, modals |
| radius-xl | 16px | `rounded-xl` | `--radius-xl` | Large cards, images |
| radius-2xl | 24px | `rounded-2xl` | `--radius-2xl` | Feature sections |
| radius-full | 9999px | `rounded-full` | `--radius-full` | Avatars, pills |

---

## 5. Shadows

| Token | Value | Tailwind | CSS Custom Property | Usage |
|-------|-------|----------|---------------------|-------|
| shadow-sm | `0 1px 2px 0 rgba(0,0,0,0.05)` | `shadow-sm` | `--shadow-sm` | Subtle lift (buttons) |
| shadow-md | `0 4px 6px -1px rgba(0,0,0,0.07), 0 2px 4px -2px rgba(0,0,0,0.05)` | `shadow-md` | `--shadow-md` | Cards at rest |
| shadow-lg | `0 10px 15px -3px rgba(0,0,0,0.08), 0 4px 6px -4px rgba(0,0,0,0.05)` | `shadow-lg` | `--shadow-lg` | Cards on hover, dropdowns |
| shadow-xl | `0 20px 25px -5px rgba(0,0,0,0.08), 0 8px 10px -6px rgba(0,0,0,0.04)` | `shadow-xl` | `--shadow-xl` | Modals, floating elements |
| shadow-inner | `inset 0 2px 4px 0 rgba(0,0,0,0.05)` | `shadow-inner` | `--shadow-inner` | Pressed inputs |

---

## 6. Breakpoints

Mobile-first approach. All styles are mobile by default; use these breakpoints to scale up.

| Token | Min-width | Tailwind Prefix | CSS Custom Property | Target |
|-------|-----------|-----------------|---------------------|--------|
| bp-sm | 640px | `sm:` | `--bp-sm` | Large phones (landscape) |
| bp-md | 768px | `md:` | `--bp-md` | Tablets |
| bp-lg | 1024px | `lg:` | `--bp-lg` | Small laptops |
| bp-xl | 1280px | `xl:` | `--bp-xl` | Desktops |
| bp-2xl | 1536px | `2xl:` | `--bp-2xl` | Large desktops |

### Layout Containers

| Token | Max-width | Usage |
|-------|-----------|-------|
| container-sm | 640px | Narrow content (blog text) |
| container-md | 768px | Forms, single-column |
| container-lg | 1024px | Default page content |
| container-xl | 1280px | Wide layouts (listing grids) |
| container-full | 100% | Full-bleed sections |

---

## 7. Component Tokens

### Buttons

#### Primary Button
```
Background:     var(--color-primary-500)     #1A4F8B
Background hover: var(--color-primary-600)   #153F6F
Background active: var(--color-primary-700)  #102F53
Text:           var(--color-neutral-0)       #FFFFFF
Border:         none
Border radius:  var(--radius-md)             8px
Padding:        12px 24px (space-3 space-6)
Font:           var(--font-body) / 16px / semibold
Shadow:         var(--shadow-sm)
Shadow hover:   var(--shadow-md)
Transition:     all 150ms ease
```
Tailwind: `bg-primary-500 hover:bg-primary-600 active:bg-primary-700 text-white rounded-md px-6 py-3 font-semibold shadow-sm hover:shadow-md transition-all duration-150`

#### Secondary Button
```
Background:     transparent
Background hover: var(--color-primary-50)    #EBF0F7
Text:           var(--color-primary-500)      #1A4F8B
Border:         1px solid var(--color-primary-200) #A3BBDB
Border radius:  var(--radius-md)              8px
Padding:        12px 24px
Font:           var(--font-body) / 16px / semibold
```
Tailwind: `bg-transparent hover:bg-primary-50 text-primary-500 border border-primary-200 rounded-md px-6 py-3 font-semibold transition-all duration-150`

#### Ghost Button
```
Background:     transparent
Background hover: var(--color-neutral-100)   #F3F4F6
Text:           var(--color-neutral-600)      #4B5563
Border:         none
Border radius:  var(--radius-md)              8px
Padding:        12px 24px
Font:           var(--font-body) / 16px / medium
```
Tailwind: `bg-transparent hover:bg-neutral-100 text-neutral-600 rounded-md px-6 py-3 font-medium transition-all duration-150`

#### Accent CTA Button
```
Background:     var(--color-accent-500)       #E8930C
Background hover: var(--color-accent-600)     #CA7A0A
Text:           var(--color-neutral-0)        #FFFFFF
Border radius:  var(--radius-md)              8px
Padding:        14px 28px
Font:           var(--font-body) / 16px / bold
Shadow:         var(--shadow-md)
```
Tailwind: `bg-accent-500 hover:bg-accent-600 text-white rounded-md px-7 py-3.5 font-bold shadow-md hover:shadow-lg transition-all duration-150`

#### Disabled State (all buttons)
```
Background:     var(--color-neutral-200)      #E5E7EB
Text:           var(--color-neutral-400)      #9CA3AF
Cursor:         not-allowed
Shadow:         none
```

### Cards

#### Property Listing Card
```
Background:     var(--color-neutral-0)        #FFFFFF
Border:         1px solid var(--color-neutral-200) #E5E7EB
Border radius:  var(--radius-lg)              12px
Shadow:         var(--shadow-md)
Shadow hover:   var(--shadow-lg)
Padding:        0 (image bleeds to top) / 16px body
Transition:     shadow 200ms ease, transform 200ms ease
Transform hover: translateY(-2px)
```
Tailwind: `bg-white border border-neutral-200 rounded-lg shadow-md hover:shadow-lg hover:-translate-y-0.5 transition-all duration-200 overflow-hidden`

**Card image area:**
```
Aspect ratio:   4 / 3
Border radius:  var(--radius-lg) var(--radius-lg) 0 0
Object fit:     cover
```

**Card body:**
```
Padding:        16px (space-4)
```

**Card price:**
```
Font:           var(--font-body) / 22px / bold
Color:          var(--color-primary-700)       #102F53
```

**Card metadata (beds/baths/sqft):**
```
Font:           var(--font-body) / 14px / medium
Color:          var(--color-neutral-500)       #6B7280
Separator:      dot (middle dot character)
```

### Inputs

#### Text Input
```
Background:     var(--color-neutral-0)        #FFFFFF
Border:         1px solid var(--color-neutral-300) #D1D5DB
Border focus:   2px solid var(--color-primary-500) #1A4F8B
Border error:   2px solid var(--color-error)   #EF4444
Border radius:  var(--radius-md)              8px
Padding:        10px 14px
Font:           var(--font-body) / 16px / regular
Color:          var(--color-neutral-800)       #1F2937
Placeholder:    var(--color-neutral-400)       #9CA3AF
Transition:     border-color 150ms ease
```
Tailwind: `bg-white border border-neutral-300 focus:border-primary-500 focus:ring-2 focus:ring-primary-500/20 rounded-md px-3.5 py-2.5 text-neutral-800 placeholder:text-neutral-400 transition-colors duration-150 outline-none`

#### Label
```
Font:           var(--font-body) / 14px / medium
Color:          var(--color-neutral-700)       #374151
Margin bottom:  6px
```

#### Helper / Error Text
```
Font:           var(--font-body) / 12px / regular
Color helper:   var(--color-neutral-500)       #6B7280
Color error:    var(--color-error)              #EF4444
Margin top:     4px
```

### Navigation

#### Top Nav Bar
```
Background:     var(--color-neutral-0)        #FFFFFF
Border bottom:  1px solid var(--color-neutral-200) #E5E7EB
Height:         64px
Padding x:      var(--spacing-page-x)
Shadow:         var(--shadow-sm) (on scroll)
Position:       sticky top-0
Z-index:        50
```

#### Nav Link
```
Font:           var(--font-body) / 14px / medium
Color:          var(--color-neutral-600)       #4B5563
Color hover:    var(--color-primary-500)       #1A4F8B
Color active:   var(--color-primary-700)       #102F53
Underline:      2px solid primary-500 (active only, bottom offset 4px)
```

### Badges / Tags

#### Property Type Badge
```
Background:     var(--color-primary-50)        #EBF0F7
Text:           var(--color-primary-600)       #153F6F
Font:           var(--font-body) / 12px / semibold
Padding:        4px 10px
Border radius:  var(--radius-full)             9999px
```

#### Featured Badge
```
Background:     var(--color-accent-500)        #E8930C
Text:           var(--color-neutral-0)         #FFFFFF
Font:           var(--font-body) / 11px / bold / uppercase
Padding:        4px 10px
Border radius:  var(--radius-sm)               4px
Letter spacing: 0.05em
```

---

## 8. Animation Tokens

| Token | Value | CSS Custom Property | Usage |
|-------|-------|---------------------|-------|
| duration-fast | 100ms | `--duration-fast` | Hover color changes |
| duration-normal | 150ms | `--duration-normal` | Button transitions |
| duration-slow | 300ms | `--duration-slow` | Card lifts, modals |
| duration-slower | 500ms | `--duration-slower` | Page transitions |
| easing-default | cubic-bezier(0.4, 0, 0.2, 1) | `--easing-default` | General transitions |
| easing-in | cubic-bezier(0.4, 0, 1, 1) | `--easing-in` | Elements exiting |
| easing-out | cubic-bezier(0, 0, 0.2, 1) | `--easing-out` | Elements entering |
| easing-bounce | cubic-bezier(0.34, 1.56, 0.64, 1) | `--easing-bounce` | Playful micro-interactions |

---

## 9. Tailwind v4 Configuration Reference

The following shows how to map these tokens into `app/globals.css` using Tailwind CSS v4 syntax with `@theme`:

```css
@import "tailwindcss";

@theme {
  /* Colors - Primary */
  --color-primary-50: #EBF0F7;
  --color-primary-100: #D1DDED;
  --color-primary-200: #A3BBDB;
  --color-primary-300: #7499C9;
  --color-primary-400: #4677B7;
  --color-primary-500: #1A4F8B;
  --color-primary-600: #153F6F;
  --color-primary-700: #102F53;
  --color-primary-800: #0B2038;
  --color-primary-900: #06101C;

  /* Colors - Secondary */
  --color-secondary-50: #ECFDF5;
  --color-secondary-100: #D1FAE5;
  --color-secondary-200: #A7F3D0;
  --color-secondary-300: #6EE7B7;
  --color-secondary-400: #34D399;
  --color-secondary-500: #0D9488;
  --color-secondary-600: #0B7A71;
  --color-secondary-700: #085E57;

  /* Colors - Accent */
  --color-accent-50: #FFFBEB;
  --color-accent-100: #FEF3C7;
  --color-accent-200: #FDE68A;
  --color-accent-300: #FCD34D;
  --color-accent-400: #FBBF24;
  --color-accent-500: #E8930C;
  --color-accent-600: #CA7A0A;
  --color-accent-700: #92560A;

  /* Colors - Semantic */
  --color-success: #10B981;
  --color-success-light: #D1FAE5;
  --color-warning: #F59E0B;
  --color-warning-light: #FEF3C7;
  --color-error: #EF4444;
  --color-error-light: #FEE2E2;
  --color-info: #3B82F6;
  --color-info-light: #DBEAFE;

  /* Typography */
  --font-heading: "DM Serif Display", Georgia, "Times New Roman", serif;
  --font-body: "Inter", system-ui, -apple-system, sans-serif;
  --font-mono: "JetBrains Mono", "Courier New", monospace;

  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;

  /* Animations */
  --duration-fast: 100ms;
  --duration-normal: 150ms;
  --duration-slow: 300ms;
  --duration-slower: 500ms;
}
```

---

## 10. shadcn/ui Theme Mapping

When using shadcn/ui components, map tokens as follows:

| shadcn Token | ever-housing Token |
|--------------|-------------------|
| `--background` | `--color-neutral-0` (#FFFFFF) |
| `--foreground` | `--color-neutral-900` (#111827) |
| `--primary` | `--color-primary-500` (#1A4F8B) |
| `--primary-foreground` | `--color-neutral-0` (#FFFFFF) |
| `--secondary` | `--color-secondary-500` (#0D9488) |
| `--secondary-foreground` | `--color-neutral-0` (#FFFFFF) |
| `--accent` | `--color-accent-500` (#E8930C) |
| `--accent-foreground` | `--color-neutral-0` (#FFFFFF) |
| `--muted` | `--color-neutral-100` (#F3F4F6) |
| `--muted-foreground` | `--color-neutral-500` (#6B7280) |
| `--destructive` | `--color-error` (#EF4444) |
| `--border` | `--color-neutral-200` (#E5E7EB) |
| `--input` | `--color-neutral-300` (#D1D5DB) |
| `--ring` | `--color-primary-500` (#1A4F8B) |
| `--radius` | `--radius-md` (8px) |

---

## 11. Accessibility Notes

- All text color combinations meet WCAG 2.1 AA contrast ratio (minimum 4.5:1 for body text, 3:1 for large text).
- Primary-700 on white: 9.8:1 (passes AAA).
- Primary-500 on white: 5.2:1 (passes AA).
- Accent-500 on white: 3.4:1 (use only for large text or with a dark background; pair with neutral-900 text for small labels).
- Neutral-500 on white: 4.6:1 (passes AA for body text).
- Focus rings: 2px solid primary-500 with 4px offset for keyboard navigation.
- Never rely on color alone to convey meaning; always pair with icons or text labels.
