# Design Brief — Autonomous Company Nervous System
**Version:** 2.0 — Research-backed rewrite  
**For:** Claude Code prototype  
**Foundation:** Deep study of Airbnb, Stripe, Apple, Linear, Vercel/Geist  
**Principle:** Understand why great design works, then apply that thinking — not imitate the surface

---

## How the Great Companies Think About Design

Before writing a single token value, understand the *philosophy* behind each reference. These are not aesthetic choices. They are strategic ones.

---

### Airbnb — Trust through warmth at scale

Airbnb's design insight: the product IS the marketing. Every design decision serves one goal: make the world feel smaller and safer.

**What they discovered:**
- "90% of UI is text" — Karri Saarinen, who built Airbnb's DLS. When text is the product, typography IS the product. They commissioned Cereal (custom typeface via Dalton Maag) because no existing font met their requirements: scalable from button to billboard, readable at 10px and 120px, human but credible.
- Cereal's design keywords: **human, friendly, welcoming, creative professionalism**. Taller x-height for small screens. Slightly slanted open apertures for warmth. The 'a' and 'b' can be drawn in one continuous stroke — like handwriting.
- 8px spacing base. Border radius 8–16px — meaningfully rounder than enterprise tools.
- Primary Rausch pink (#ff385c) used sparingly. Most UI is white, gray, dark text. Color earns presence.
- **The lesson for us:** Warmth is trust infrastructure. A founder trusting this system with their company needs to feel cared for, not processed.

**Take from Airbnb:** Generous border radius (8–16px on cards). Warmth in empty states. Typography that breathes. The 8px base. Color only to signal meaning.

---

### Stripe — Trust through precision and calm

Stripe's insight: payment is the highest-anxiety moment in commerce. The job is to make power feel effortless and build confidence through perfect craft.

**What they discovered:**
- "Calm technology" — powerful functionality that doesn't demand attention. Brand blue (#635BFF) used sparingly for primary actions only. Everything else recedes.
- Built an entire accessible color system from scratch: hand-picked vibrant colors that ALSO meet WCAG contrast. Not one or the other — both.
- Their internal UI uses **Sohne** by Klim Type Foundry — rational, neutral, precise. Not warm, not cold. Simply credible.
- Data is always the hero. Metrics, numbers, and state get full visual priority. Chrome (navigation, borders) is as invisible as possible.
- Tight border radius: 4px on inputs and small components. The aesthetic is professional restraint.
- **The lesson for us:** The opportunities table, signal feed, and metric cards need Stripe-level precision. Numbers must be readable. State must be clear. Trust through flawless execution.

**Take from Stripe:** Hairline borders. Tight radius on data elements (4px). Semantic color only. Tabular numbers everywhere. Specific error states, never generic.

---

### Apple — Trust through familiarity and invisible craft

Apple's insight: the best interface is one the user never thinks about.

**The three principles:**
1. **Clarity** — text is readable at any size, icons are precise, adornments minimal. Every element must justify its existence.
2. **Deference** — the interface never competes with content. The user's data is the hero. Chrome is subordinate.
3. **Depth** — visual layers and motion communicate relationships. Things feel real because they have physical logic.

**What they discovered about typography:**
- SF Pro has **size-specific optical adjustments** — the font changes its letterform at different sizes. Wider apertures and looser tracking at small sizes; tighter and more refined at large sizes.
- Numbers in SF Pro have proportional widths by default — harmonious in data-dense interfaces. We must manually replicate this with `font-variant-numeric: tabular-nums`.
- Dynamic letter-spacing: tight at large sizes, neutral at small sizes. This is why headings feel "designed" and body text feels "readable."
- **The lesson for us:** Every element should be there because it needs to be. Every absence is intentional.

**Take from Apple:** Negative letter-spacing on large text. Semantic color that adapts to context. Motion that explains, not decorates. The "clarity" test for every element.

---

### Linear — Trust through speed and density

Linear's insight: the best tool for engineers gets out of the way. Maximum density, maximum speed, maximum precision.

**What they discovered:**
- Founded by Karri Saarinen (same person who built Airbnb's DLS). He knows design systems reduce decisions so teams move faster.
- Inter as the font: optimized for screens, free, invisible. In their 2024 redesign, they introduced **Inter Display** for headings for "more expression" while keeping regular Inter for body.
- Color in LCH color space for theme generation (closest to human eye perception). Their recent refresh: warmer, slightly less saturated grays. "Go too warm and the interface risks looking muddy."
- Density principle: 12px sidebar padding, 36px item height, tight row heights. Information hierarchy via size and weight — not color or padding.
- **The lesson for us:** Founders scan 15 signals every morning. Dense but not cramped. Don't make them scroll when they don't need to.

**Take from Linear:** Inter variable. Dense information architecture. 36px row height. 12px sidebar padding. Color secondary to size/weight. Uppercase 11px labels for structural sections (sparing).

---

### Vercel / Geist — Trust through developer credibility

Vercel's insight (from their own blog, 2025): "A design system gives LLMs something to work with. Design tokens in `globals.css` become a baseline that models use when generating new UIs."

**What they discovered:**
- Geist maps tokens directly to shadcn/ui CSS variables. Their stack: tokens → globals.css → shadcn components → product.
- A shadcn/ui registry can distribute branded components that Claude Code, Cursor, and v0 all understand. The design system becomes legible to AI tools — which is exactly what we need.
- **The lesson for us:** Building the design system correctly in `globals.css` isn't just for humans. It's how Claude Code generates correct UI consistently in every session.

---

## Our Design Synthesis

From all five companies, four core properties emerge for our product:

| Property | Source | Application |
|----------|--------|-------------|
| **Precision** | Stripe + Apple | Data tables, numbers, states are pixel-perfect |
| **Density** | Linear | Founders scan fast. Respect their time with dense, scannable UI |
| **Warmth** | Airbnb | This tool holds a founder's company. It should feel made, not generated |
| **Speed** | Vercel/Geist | Navigation instant. Actions where expected. Zero thinking required |

---

## Typography

### Font family

```css
--font-sans: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
--font-mono: "JetBrains Mono", "Fira Code", ui-monospace, monospace;
```

**Why Inter:** Used by Linear, Vercel, Notion, Raycast, Figma, GitHub. Optimized for screen rendering. Excellent tabular number support. Free via Google Fonts. Most importantly: it doesn't compete with content.

**Load (in `<head>`):**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap" rel="stylesheet">
```

### Type scale

```
Size    Line-height  Weight  Letter-spacing  Role
─────────────────────────────────────────────────────────────────────
10px    1.4         500     +0.02em         meta, timestamps, version tags
11px    1.4         400     +0.01em         secondary labels, sidebar section text
12px    1.5         400     0               table secondary text, captions
13px    1.6         400     0               PRIMARY BODY — table cells, feed items
14px    1.5         500     -0.01em         column headers, card labels
16px    1.4         500     -0.01em         card titles, panel headers
20px    1.3         600     -0.02em         page titles
28px    1.2         600     -0.03em         metric numbers, scores
36px    1.1         700     -0.04em         hero numbers (rare)
```

**Critical rules:**
- 13px is primary body. This matches Linear. It is NOT too small for developer-facing tools.
- Numbers in tables: always `font-variant-numeric: tabular-nums` + `font-family: var(--font-mono)`
- Section headers like "INBOX", "ACTIVITY": `text-[10px] font-medium uppercase tracking-[0.08em]` — only for structural labels
- Large headings (20px+): always apply negative letter-spacing
- Never mix more than 2 font weights in one component

---

## Color System

### Architecture (two-layer, from Stripe/Linear/Vercel research)

```
Primitive palette   →   Semantic tokens   →   Components
(named scales)          (meaningful roles)     (use semantic only)
```

Components NEVER reference primitives. Only semantic tokens. This enables dark mode by remapping tokens without touching components.

### Semantic tokens

```css
:root {
  /* ── Backgrounds ──────────────────────────── */
  --color-bg:            #ffffff;    /* page */
  --color-bg-subtle:     #f9fafb;    /* sidebar, secondary zones */
  --color-bg-elevated:   #ffffff;    /* cards, popovers */
  --color-bg-overlay:    #f3f4f6;    /* hover, selected rows */
  --color-bg-inverse:    #111827;    /* inverse surfaces */

  /* ── Borders ──────────────────────────────── */
  --color-border:        #e5e7eb;    /* hairline — most borders */
  --color-border-strong: #d1d5db;    /* inputs, focused elements */
  --color-border-subtle: #f3f4f6;    /* very subtle separation */

  /* ── Text ─────────────────────────────────── */
  --color-text-primary:   #111827;
  --color-text-secondary: #374151;
  --color-text-tertiary:  #6b7280;
  --color-text-disabled:  #9ca3af;
  --color-text-inverse:   #f9fafb;
  --color-text-link:      #2563eb;

  /* ── Brand ────────────────────────────────── */
  /* ONE accent color. Used ONLY for: active nav, primary buttons, focus rings, progress */
  --color-brand:         #5b5fc7;    /* indigo — calm, precise */
  --color-brand-subtle:  #eef2ff;
  --color-brand-border:  #c7d2fe;
  --color-brand-text:    #3730a3;

  /* ── Status (semantic meaning only) ──────── */
  --color-success:        #16a34a;   /* Build / positive / complete */
  --color-success-bg:     #f0fdf4;
  --color-success-border: #bbf7d0;
  --color-success-text:   #166534;

  --color-warning:        #d97706;   /* Research / Delay / needs attention */
  --color-warning-bg:     #fffbeb;
  --color-warning-border: #fde68a;
  --color-warning-text:   #92400e;

  --color-danger:         #dc2626;   /* Reject / Critical / error / churn */
  --color-danger-bg:      #fef2f2;
  --color-danger-border:  #fecaca;
  --color-danger-text:    #991b1b;

  --color-info:           #2563eb;   /* seed banner / informational */
  --color-info-bg:        #eff6ff;
  --color-info-border:    #bfdbfe;
  --color-info-text:      #1e40af;

  --color-neutral:        #6b7280;   /* pending / AI processing / secondary */
  --color-neutral-bg:     #f9fafb;
  --color-neutral-border: #e5e7eb;
  --color-neutral-text:   #374151;
}

.dark {
  /* Backgrounds — Linear-inspired: warm dark, not pure black */
  --color-bg:            #0f0f10;
  --color-bg-subtle:     #161618;
  --color-bg-elevated:   #1c1c1f;
  --color-bg-overlay:    #252528;
  --color-bg-inverse:    #f9fafb;

  --color-border:        #2a2a2d;
  --color-border-strong: #3a3a3d;
  --color-border-subtle: #1f1f22;

  --color-text-primary:   #f4f4f5;   /* near-white, not blinding */
  --color-text-secondary: #a1a1aa;
  --color-text-tertiary:  #71717a;
  --color-text-disabled:  #52525b;
  --color-text-inverse:   #111827;
  --color-text-link:      #818cf8;

  --color-brand:         #818cf8;    /* brighter for dark mode contrast */
  --color-brand-subtle:  #1e1b4b;
  --color-brand-border:  #3730a3;
  --color-brand-text:    #c7d2fe;

  --color-success:        #22c55e;
  --color-success-bg:     #052e16;
  --color-success-border: #166534;
  --color-success-text:   #86efac;

  --color-warning:        #f59e0b;
  --color-warning-bg:     #1c1200;
  --color-warning-border: #78350f;
  --color-warning-text:   #fde68a;

  --color-danger:         #f87171;
  --color-danger-bg:      #1f0000;
  --color-danger-border:  #7f1d1d;
  --color-danger-text:    #fca5a5;

  --color-info:           #60a5fa;
  --color-info-bg:        #0c1a35;
  --color-info-border:    #1e3a5f;
  --color-info-text:      #bfdbfe;

  --color-neutral:        #9ca3af;
  --color-neutral-bg:     #1c1c1f;
  --color-neutral-border: #2a2a2d;
  --color-neutral-text:   #d1d5db;
}
```

### shadcn/ui token mapping

Map our semantic tokens to shadcn's expected variables so every component inherits the system:

```css
/* In globals.css, after the tokens above */
:root {
  --background: var(--color-bg);
  --foreground: var(--color-text-primary);
  --card: var(--color-bg-elevated);
  --card-foreground: var(--color-text-primary);
  --popover: var(--color-bg-elevated);
  --popover-foreground: var(--color-text-primary);
  --primary: var(--color-brand);
  --primary-foreground: #ffffff;
  --secondary: var(--color-bg-subtle);
  --secondary-foreground: var(--color-text-secondary);
  --muted: var(--color-bg-subtle);
  --muted-foreground: var(--color-text-tertiary);
  --accent: var(--color-brand-subtle);
  --accent-foreground: var(--color-brand-text);
  --destructive: var(--color-danger);
  --destructive-foreground: #ffffff;
  --border: var(--color-border);
  --input: var(--color-border-strong);
  --ring: var(--color-brand);
  --radius: 6px;
}
```

### Color decision table

| Color | Use for | Never use for |
|-------|---------|---------------|
| `brand` | Primary button, active nav, focus ring, progress bar | Decorative fills, backgrounds |
| `success` | Build badge, positive delta, completed | Generic "new" badges |
| `warning` | Research/Delay badge, medium signal, needs review | General accent |
| `danger` | Reject badge, critical signal, churn risk, errors | Dismiss button (not destructive) |
| `info` | Seed banner, tooltips, informational context | Primary actions |
| `neutral` | Pending, AI processing, secondary badges | Anything with strong semantic meaning |

---

## Spacing

```css
/* 4px base unit — tighter than Airbnb's 8px, matches Linear's density */
--space-1:  4px
--space-2:  8px
--space-3:  12px
--space-4:  16px
--space-5:  20px
--space-6:  24px
--space-8:  32px
--space-10: 40px
--space-12: 48px
--space-16: 64px
```

| Context | Value |
|---------|-------|
| Table cell padding | 8px vertical, 12px horizontal |
| Sidebar item | 6px vertical, 12px horizontal |
| Card (compact) | 16px |
| Card (standard) | 24px |
| Between cards in list | 12px |
| Between major sections | 24px |

---

## Border Radius

```css
--radius-xs:   3px     /* tags, tight badges */
--radius-sm:   4px     /* Stripe-style: inputs, table elements, small badges */
--radius-md:   6px     /* buttons, standard components */
--radius-lg:   8px     /* cards, panels — Airbnb warmth */
--radius-xl:   12px    /* large cards, drawers */
--radius-2xl:  16px    /* modals, major overlays */
--radius-full: 9999px  /* pills, avatars */
```

| Element | Radius |
|---------|--------|
| Data elements (table rows, inputs, small badges) | `--radius-sm` (4px) |
| Cards and panels | `--radius-lg` (8px) |
| Buttons | `--radius-md` (6px) |
| Drawers (exposed corners only) | `--radius-xl` (12px) |
| Pills, avatars | `--radius-full` |

---

## Shadows

```css
--shadow-xs: 0 1px 2px 0 rgba(0,0,0,0.05);
--shadow-sm: 0 1px 3px 0 rgba(0,0,0,0.07), 0 1px 2px -1px rgba(0,0,0,0.05);
--shadow-md: 0 4px 6px -1px rgba(0,0,0,0.07), 0 2px 4px -2px rgba(0,0,0,0.05);
--shadow-lg: 0 10px 15px -3px rgba(0,0,0,0.08), 0 4px 6px -4px rgba(0,0,0,0.05);
```

**Dark mode:** use border instead of shadow. Elevation = background color differences, not depth.

---

## Motion

```css
--duration-fast:    100ms  /* button press, checkbox */
--duration-default: 150ms  /* hover, color change */
--duration-slow:    200ms  /* panel transitions */
--duration-enter:   250ms  /* drawer open, modal appear */
--duration-exit:    150ms  /* always exit faster than enter */

--ease-default: cubic-bezier(0.16, 1, 0.3, 1)   /* snappy, physical */
--ease-in:      cubic-bezier(0.4, 0, 1, 1)       /* exits */
--ease-out:     cubic-bezier(0, 0, 0.2, 1)       /* entrances */
```

---

## Component Stack

```bash
# Install sequence
npx shadcn@latest init

npx shadcn@latest add button input label textarea select
npx shadcn@latest add card badge separator skeleton avatar
npx shadcn@latest add table dialog sheet drawer
npx shadcn@latest add dropdown-menu command popover
npx shadcn@latest add tabs scroll-area tooltip
npx shadcn@latest add progress switch
npx shadcn@latest add chart

npm install @tanstack/react-table
```

### Key component patterns

**Inbox item (left border encodes severity):**
```tsx
<div className={cn(
  "rounded-lg border p-4 transition-colors duration-150",
  "border-l-2",
  severity === "critical" && "border-l-[var(--color-danger)] bg-[var(--color-danger-bg)]/30",
  severity === "high"     && "border-l-[var(--color-warning)] bg-[var(--color-warning-bg)]/30",
  severity === "medium"   && "border-l-[var(--color-neutral)] bg-[var(--color-bg-elevated)]",
)}>
  <div className="flex items-start justify-between">
    <div className="flex-1 min-w-0 pr-4">
      <p className="text-sm font-medium text-[var(--color-text-primary)] leading-snug">{title}</p>
      <p className="mt-0.5 text-xs text-[var(--color-text-tertiary)]">{description}</p>
      <div className="mt-2 flex items-center gap-2">
        <span className="text-[10px] font-medium text-[var(--color-text-tertiary)]">{source}</span>
        <span className="text-[10px] text-[var(--color-text-disabled)]">{time}</span>
      </div>
    </div>
    <Badge {...recommendationBadgeProps}>{recommendation}</Badge>
  </div>
  <div className="mt-3 flex items-center gap-2">
    <Button size="sm">Approve</Button>
    <Button variant="ghost" size="sm">Dismiss</Button>
    <Button variant="ghost" size="sm" className="ml-auto">Details →</Button>
  </div>
</div>
```

**Metric card (number is the hero):**
```tsx
<div className="rounded-lg border border-[var(--color-border)] bg-[var(--color-bg-elevated)] p-4">
  <p className="text-[10px] font-medium uppercase tracking-[0.08em] text-[var(--color-text-tertiary)]">
    {label}
  </p>
  <p className="mt-1 text-[28px] font-semibold leading-none tabular-nums text-[var(--color-text-primary)]">
    {value}
  </p>
  {delta && (
    <p className={cn("mt-1 text-xs", positive ? "text-[var(--color-success-text)]" : "text-[var(--color-danger-text)]")}>
      {delta}
    </p>
  )}
</div>
```

**Evidence score bar:**
```tsx
<div className="flex items-center gap-2">
  <div className="h-1 flex-1 rounded-full bg-[var(--color-border)]">
    <div
      className="h-1 rounded-full bg-[var(--color-brand)] transition-all duration-300"
      style={{ width: `${score}%` }}
    />
  </div>
  <span className="text-xs tabular-nums text-[var(--color-text-tertiary)] w-8 text-right">{score}%</span>
</div>
```

---

## Layout

### App shell (220px sidebar)

```tsx
<div className="flex h-screen overflow-hidden bg-[var(--color-bg)]">
  {/* Sidebar */}
  <aside className="flex w-[220px] shrink-0 flex-col border-r border-[var(--color-border)] bg-[var(--color-bg-subtle)]">
    {/* Logo */}
    <div className="flex h-12 items-center px-4 border-b border-[var(--color-border)]">
      <span className="text-sm font-semibold text-[var(--color-text-primary)]">Nervous System</span>
    </div>
    {/* Nav */}
    <nav className="flex-1 p-2 space-y-0.5">
      {navItems.map(item => (
        <NavItem key={item.href} {...item} />
      ))}
    </nav>
  </aside>
  
  {/* Main */}
  <main className="flex flex-1 flex-col overflow-hidden">
    {/* Header */}
    <header className="flex h-12 shrink-0 items-center border-b border-[var(--color-border)] px-4">
      {/* breadcrumb or page title */}
    </header>
    {/* Content */}
    <div className="flex-1 overflow-y-auto p-6">
      {children}
    </div>
  </main>
</div>
```

**Nav item:**
```tsx
<Link
  href={href}
  className={cn(
    "flex items-center gap-2 rounded-md px-3 py-1.5 text-sm",
    "text-[var(--color-text-tertiary)]",
    "hover:bg-[var(--color-bg-overlay)] hover:text-[var(--color-text-secondary)]",
    "transition-colors duration-150",
    isActive && [
      "bg-[var(--color-brand-subtle)]",
      "text-[var(--color-brand)]",
      "font-medium",
      "hover:bg-[var(--color-brand-subtle)]",
      "hover:text-[var(--color-brand)]",
    ]
  )}
>
  <Icon className="h-4 w-4 shrink-0" />
  {label}
</Link>
```

---

## Screen Specs

### Activity Feed

**Seed data banner (always visible when using demo data):**
```tsx
<div className="border-b border-[var(--color-info-border)] bg-[var(--color-info-bg)] px-4 py-2">
  <div className="flex items-center gap-3">
    <span className="text-xs font-medium text-[var(--color-info-text)]">
      Sample data — Pulseframe (Demo Company)
    </span>
    <span className="text-xs text-[var(--color-info-text)]/70">
      Connect PostHog to replace with your real data
    </span>
    <Button variant="outline" size="sm" className="ml-auto h-7 text-xs">
      Connect PostHog →
    </Button>
  </div>
</div>
```

**Two zones — INBOX and ACTIVITY:**
```tsx
{/* INBOX header */}
<div className="flex items-center gap-2 px-1 mb-3">
  <span className="text-[10px] font-medium uppercase tracking-[0.08em] text-[var(--color-text-tertiary)]">
    INBOX
  </span>
  {inboxCount > 0 && (
    <span className="rounded-full bg-[var(--color-warning)] px-1.5 py-0.5 text-[10px] font-semibold text-white">
      {inboxCount}
    </span>
  )}
</div>
{/* inbox items */}

{/* Divider */}
<div className="my-6 border-t border-[var(--color-border)]" />

{/* ACTIVITY header */}
<div className="flex items-center gap-2 px-1 mb-3">
  <span className="text-[10px] font-medium uppercase tracking-[0.08em] text-[var(--color-text-tertiary)]">
    ACTIVITY
  </span>
</div>
{/* activity items — single line, no cards */}
```

### Opportunities Table

8 columns for Stage 0:

| Column | Width | Notes |
|--------|-------|-------|
| Feature | flex | Title + description excerpt |
| Evidence Score | 120px | Progress bar + number |
| Decision | 100px | Colored badge |
| Risk | 70px | Number, right-aligned |
| Value | 90px | $N, tabular, right-aligned |
| Priority Δ | 80px | +N/-N, success/danger color |
| Urgency | 80px | Badge |
| Type | 80px | Neutral badge |

Row specs: `h-10` (40px), `hover:bg-[var(--color-bg-overlay)]`, click to open drawer.

### Detail Panel

```tsx
<Sheet>
  <SheetContent side="right" className="w-[640px] max-w-full p-0 flex flex-col">
    <SheetHeader className="border-b border-[var(--color-border)] p-6 flex-shrink-0">
      <div className="flex items-start justify-between gap-4">
        <div className="min-w-0">
          <SheetTitle className="text-base font-semibold leading-tight">{title}</SheetTitle>
          <p className="mt-1 text-sm text-[var(--color-text-tertiary)] leading-relaxed">{description}</p>
        </div>
        <Badge className="shrink-0 ...recommendation styles...">{recommendation}</Badge>
      </div>
    </SheetHeader>
    
    <Tabs defaultValue="summary" className="flex flex-col flex-1 min-h-0">
      <TabsList className="shrink-0 w-full justify-start rounded-none border-b px-6 h-10">
        <TabsTrigger value="summary">Summary</TabsTrigger>
        <TabsTrigger value="goal-vector">Goal Vector</TabsTrigger>
      </TabsList>
      <div className="flex-1 overflow-y-auto">
        <TabsContent value="summary" className="p-6">
          {/* 3 metric cards in a row, then AI reasoning */}
        </TabsContent>
        <TabsContent value="goal-vector" className="p-6">
          {/* Formatted Goal Vector — markdown-style with code blocks */}
        </TabsContent>
      </div>
    </Tabs>
  </SheetContent>
</Sheet>
```

---

## The 10 Non-Negotiables

**1. No hardcoded hex.** Every color = CSS variable. If Claude Code writes `#6366f1`, that is wrong.

**2. Tabular numbers.** `font-variant-numeric: tabular-nums` + `font-family: var(--font-mono)` on every column with numbers, prices, or percentages.

**3. Dark mode from day 1.** After writing any component, switch mode and verify. Not an afterthought.

**4. Focus states.** `focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--color-brand)] focus-visible:ring-offset-2` on every interactive element.

**5. Badges encode meaning.** Green = Build = good. Amber = Research/Delay = uncertain. Red = Reject/Critical = urgent. These meanings are fixed. Never decorate with badge colors.

**6. Left border on inbox items.** `border-l-2` with status color. The universal pattern for "this needs attention."

**7. Designed empty states.** Icon + title + description + CTA. Never just blank space.

**8. Loading states exist.** `Skeleton` components before every async content. Never empty tables while loading.

**9. Motion max 250ms.** Except sheet/modal transitions (250ms enter, 150ms exit). Everything else 150ms max.

**10. Type is consistent.** Only the scale defined above. No ad-hoc font combinations.

---

## Anti-patterns

These will make the product look like AI slop:

```
✗ Purple/indigo gradients as backgrounds
✗ Glowing cards with colored box-shadow
✗ "AI" written everywhere
✗ Corner radius >16px on most things
✗ Multiple competing colors in one component
✗ Bold text for decoration
✗ Unnecessary icons in every label
✗ Padding that pads rather than breathes
✗ Hover tooltips on obvious UI elements
✗ Borders that divide without purpose
✗ Animations that don't communicate state change
```

---

## Tech Stack

```
Framework:  Next.js 15 (App Router)
Language:   TypeScript strict
Styling:    Tailwind CSS v4
Components: shadcn/ui
Charts:     Recharts via shadcn chart
Tables:     TanStack Table v8
Icons:      Lucide React
Fonts:      Inter variable (Google Fonts)
Deploy:     Vercel
```

---

## The Demo Standard

The finished prototype should pass three tests:

1. Placed next to Linear's issue list — does it look like it belongs in the same ecosystem?
2. Shown to a designer cold — do they immediately understand what it does?
3. Shown to a non-technical founder — do they say "I want this"?

All three: the design is right.

---

*This brief is the design source of truth. When in doubt: would this belong at Stripe, Linear, or Airbnb? If not — simplify until it would.*
