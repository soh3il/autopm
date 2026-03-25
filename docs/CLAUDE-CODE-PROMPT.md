# Claude Code Kickoff Prompt — Stage 0

Copy and paste this entire prompt when starting a Claude Code session.

---

## Your task

Build Stage 0 of the autonomous company nervous system — a visual prototype with seed data that looks world-class and can be demoed in 5 minutes.

**Do not start writing code yet.** First read the four documents below in this order:

1. `docs/README.md` — understand what we're building
2. `docs/ROADMAP.md` — understand Stage 0 specifically (acceptance criteria at the bottom of the Stage 0 section)
3. `docs/TECH-SPEC.md` — understand the stack and project structure
4. `docs/design-brief.md` — understand the design system (read this carefully — it controls everything visual)

Then set up the project and build Stage 0.

---

## Stage 0 scope (do not exceed this)

**What ships in Stage 0:**
- Next.js 15 project with TypeScript strict, Tailwind v4, shadcn/ui
- Design system implemented (CSS variables, Inter font, all tokens from design-brief.md)
- App shell: sidebar (220px) + header (48px) + main content
- Activity feed page (`/feed`) — the primary view
  - Seed data banner at top (clearly marks demo data, "Connect PostHog" CTA)
  - Inbox section: 2 items from `seed-data/activity.json` that have `requiresApproval: true`
  - Each inbox item has: title, description, source badge, severity badge, approve + dismiss buttons, "Details →" link
  - Activity log section: remaining items from `seed-data/activity.json`
- Opportunities table page (`/opportunities`)
  - 8 columns only: Feature, Score, Decision, Risk, Value, Priority Δ, Urgency, Type
  - Sortable by Score and Value
  - All 5 seed opportunities from `seed-data/opportunities.json`
  - Row click opens detail panel
- Detail panel (right drawer, 640px)
  - Tab 1: Executive Summary
    - Recommendation badge (Build/Research/Delay/Reject — color coded)
    - AI reasoning paragraph
    - 3 metric cards: Business Value, Customer Demand, Priority Score
  - Tab 2: Goal Vector
    - Shows the structured output a coding agent would consume
    - For seed data, show a placeholder Goal Vector
- Company context onboarding (static form at `/settings/company` — no saving yet)
- Dark mode toggle in header — works for all components

**What does NOT ship in Stage 0:**
- Any real API calls
- Authentication
- Database (no Prisma, no Supabase)
- Saving any state
- The full 26-column table
- The 5-tab detail panel (just 2 tabs)
- Real scoring

---

## Design non-negotiables

These are hard rules. Violating them means the design is wrong.

1. **Implement the CSS variables from design-brief.md exactly.** Use `--bg-canvas`, `--text-primary`, `--border-subtle`, etc. everywhere. No hardcoded hex colors except in the seed data banner.

2. **Typography uses Inter at the exact sizes defined.** 11px meta, 12px secondary, 13px body, 14px labels, 16px card titles, 20px page titles, 28px metric numbers.

3. **Badges encode meaning, never decoration:**
   - Build → green (`bg-success-bg text-success-text`)
   - Research → amber (`bg-warning-bg text-warning-text`)
   - Delay → amber
   - Reject → red (`bg-danger-bg text-danger-text`)
   - Critical urgency → red
   - High urgency → amber

4. **Inbox items have a left accent border** (2px, color matches severity: red for HIGH, amber for MEDIUM)

5. **No AI slop:** no purple gradients, no glowing cards, no particles, no "AI" written everywhere, no excessive animation. If it looks like a 2023 AI product landing page, it's wrong.

6. **Dark mode works from day one.** After implementing any component, test it in dark mode immediately.

7. **Empty states are designed.** If inbox is empty: icon + "No signals yet" + "Connect PostHog to start" CTA.

8. **Numbers in tables use tabular figures.** Add `font-variant-numeric: tabular-nums` to all numeric columns.

---

## Seed data usage

Load seed data from JSON files in `docs/seed-data/`:
- `company.json` — Pulseframe company context
- `signals.json` — 4 PostHog signals
- `opportunities.json` — 5 work items (pre-scored)
- `activity.json` — 6 activity feed items

For Stage 0, just import these as static JSON. No database needed.

Mark all seed content visually with the seed banner at the top of every page:
```tsx
// Always visible when seed data is active
<div className="border-b border-info-border bg-info-bg px-4 py-2 flex items-center gap-3">
  <span className="text-xs font-medium text-info-text">
    Sample data — Pulseframe (Demo Company)
  </span>
  <span className="text-xs text-info-text/70">
    Connect PostHog to replace with your real data
  </span>
  <Button variant="outline" size="sm" className="ml-auto text-xs h-7">
    Connect PostHog →
  </Button>
</div>
```

---

## Acceptance criteria checklist

Before calling Stage 0 complete, verify every item:

- [ ] Loading `/feed` shows the activity feed with seed data banner at top
- [ ] Two inbox items visible (sig_001 and sig_002 from activity.json)
- [ ] Each inbox item shows: title, description, source badge, severity badge
- [ ] Approve button visually responds (changes state — even if just removes from inbox for now)
- [ ] Dismiss button visually responds
- [ ] "Details →" navigates to or opens detail panel
- [ ] Activity log section below inbox shows 4 automated activities
- [ ] Navigating to `/opportunities` shows the opportunities table
- [ ] Table has 8 columns, all 5 seed opportunities visible
- [ ] Score column shows a mini progress bar
- [ ] Decision column shows colored badge (green for Build, amber for Research/Delay, red for Reject)
- [ ] Clicking any row opens a right-side drawer
- [ ] Drawer shows Tab 1: Executive Summary with recommendation badge, reasoning, 3 metric cards
- [ ] Drawer shows Tab 2: Goal Vector with formatted output
- [ ] Dark mode toggle in header works — switch and verify all components look correct
- [ ] Seed banner visible on all pages
- [ ] No console errors
- [ ] No hardcoded hex colors (only CSS variables)
- [ ] Design matches the reference products (Linear, Stripe) in density and restraint

---

## Reference for the demo

The 5-minute demo script for Stage 0:

1. "This is the activity feed — what the system surfaces for your attention" (show inbox)
2. "PostHog detected a 58% funnel drop. 31 users affected. $1,800 ARR at risk." (point to first inbox item)
3. "I approve this — it creates a work item" (click approve)
4. "Here's the full opportunities table — everything the system is tracking" (switch to opportunities)
5. "Click any row to see the full analysis" (open detail panel)
6. "Tab 2 is the Goal Vector — what gets handed to Claude Code to execute" (show goal vector tab)

That's the demo. World-class design. 5 minutes. No engineering background needed to understand it.

---

## When you're done with Stage 0

Update `ROADMAP.md`: check off all Stage 0 acceptance criteria.

Then we move to Stage 1: connect PostHog with a real API key and replace the seed data with real signals.

The Stage 1 kickoff prompt will be in `docs/CLAUDE-CODE-STAGE1-PROMPT.md`.
