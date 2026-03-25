# Master Roadmap
**Product:** Autonomous Company Nervous System  
**Author:** Soheil Alavi  
**Last reviewed:** March 2026  
**Status:** Ready to build

---

## What we're building in one sentence

A system that watches your product, talks to your customers, and turns what it finds into work — so the founder stops being the nervous system of their own company.

---

## The core loop (never loses sight of this)

```
SIGNALS IN          →     INTELLIGENCE      →      WORK OUT
─────────────────         ──────────────────        ──────────────
Passive: tools watch      Validate — is this        Human: inbox item
Active: system asks       real or noise?            Agent: Goal Vector
                          Score — how important?
                          Correlate — what's the
                          root cause?
                          Route — human or auto?
```

---

## What we've validated

**From YC** — "Cursor for PM" is a validated category. The bottleneck is deciding what to build, not building it. Nobody has built the full loop.

**Our differentiation from YC's vision:**
- YC: *upload* interviews → We: *run* them automatically
- YC: human asks "what should we build?" → We: system surfaces it before you ask
- YC: outputs PRDs → We: outputs Goal Vectors (structured for coding agents)
- YC: single AI model implied → We: right model for right decision

**From Soheil's instincts:**
- Active signal generation is genuinely novel and time-saving — the hardest thing about PM is getting real signal from real people. Automating that is the wedge nobody sees coming.
- The developer terminal problem (multiple Claude Code sessions, no PM layer above them) is Stage 4 — same product, different layer.
- Design quality is a competitive advantage. Most AI tools look like AI tools. This one won't.
- One integration first. Prove the loop. Then expand.

**What we're dropping:**
- Pulseframe integration from the critical path (too complex for now — optional later)
- 26-column table from Stage 0 (start with 8)
- Real-time webhooks from Stage 1 (polling is fine)
- Multi-model council from Phase 1 (single model proves the concept faster)

---

## The five stages

### Stage 0 — Visual prototype
*Prove the product exists. Make it demo-able. Make it beautiful.*

**Duration:** 2–3 weeks  
**Data:** Seed only (Pulseframe as demo company)  
**Stack:** Next.js 15, TypeScript, Tailwind v4, shadcn/ui, no database

**What ships:**
```
App shell          Sidebar + header + main content
Activity feed      Inbox (2 items) + activity log
Approval flow      Approve / dismiss / view details
Opportunities      Table with 8 columns, 5 seed items
Detail panel       2 tabs: Executive Summary + Goal Vector
Design system      CSS variables, Inter, dark mode
Seed banner        "Sample data — connect PostHog to replace"
```

**The 5-minute demo:**
1. Open app → activity feed with 2 inbox items
2. "PostHog detected a 58% funnel drop — $1,800 ARR at risk"
3. Click approve → work item created
4. Switch to opportunities table → see all 5 items scored
5. Click a row → detail panel → Goal Vector tab
6. "This is what goes to Claude Code"

**Done when:** A non-technical person can sit down, watch the demo, and say "I want this."

**Does NOT include:** Any real API calls, auth, database, real scoring.

---

### Stage 1 — First real signal (PostHog)
*The loop works end-to-end. One real source. Real intelligence.*

**Duration:** 1–2 weeks  
**Data:** Real PostHog + seed for everything else  
**New:** Database (Supabase), PostHog API client, polling job, Claude scoring

**What ships:**
```
PostHog connection    API key + project ID input, validation
Polling job           Every 15 minutes, background
Signal extraction     Funnel drops, retention, feature adoption, errors
AI scoring            8 dimensions via Claude structured output
Work item creation    Approved signals → opportunities table
Company context       Team size, north star — saved to DB
Seed archival         Seed data hidden when real data arrives
Error handling        Bad key, rate limit, no data found
```

**The demo (upgraded):**
- Connect PostHog → "Found 3,847 events"
- Wait 60 seconds → first real signal appears in inbox
- "PostHog detected a funnel drop at your onboarding step 3"
- Approve → real work item with real AI scoring
- "The system found this. You didn't."

**Done when:** A real founder connects their own PostHog and sees a real signal they didn't know about.

**Does NOT include:** Stripe, Intercom, active surveys, full Goal Vector AI generation.

---

### Stage 2 — Active signal generation
*The system stops waiting. It asks.*

**Duration:** 2–3 weeks  
**New:** HubSpot CRM, Resend email, micro-survey engine, interview guide generator

**What ships:**
```
CRM connection        HubSpot (customers + ARR)
ARR weighting         Signals weighted by customer revenue
Micro-survey engine:
  → Detects signal needing validation
  → Identifies 2-3 relevant customers
  → Generates 3 hypothesis-driven questions
  → Shows draft to founder for approval
  → Sends via email/Intercom
  → Captures response → confirmed signal
Interview guide:
  → For high-ARR customers with churn signals
  → Hypotheses + questions + what to listen for
Synthetic persona:
  → Per-customer model from all data
  → Shown before any human contact
```

**Why this matters:** PostHog shows a funnel drop. The system auto-identifies 3 customers who hit that step, generates: *"We noticed you didn't complete setup — was it unclear what to do next, or did something go wrong?"* — sends it — gets confirmation — now it's a validated signal, not just a metric anomaly. The founder never wrote that question.

**Done when:** A survey goes out, gets a response, and the signal is marked "confirmed" — all without the founder scheduling anything.

**Does NOT include:** Automatic sending without approval, real-time call assist, Fathom integration.

---

### Stage 3 — Multi-source + cross-signal correlation
*Three tools pointing at the same problem = one task.*

**Duration:** 3–4 weeks  
**New:** Stripe, Intercom, GitHub/Sentry, Fathom/Fireflies, correlation engine

**What ships:**
```
Stripe              Churn signals, MRR movement, cohort patterns
Intercom            Support pattern extraction, feature request clustering
GitHub / Sentry     Error spikes, stale PRs, deploy failures
Fathom / Fireflies  Post-call transcript → signals in 5 minutes
Correlation engine:
  → Detects 2+ sources pointing at same root cause
  → Merges into ONE work item (not 3 duplicates)
  → Shows evidence trail in detail panel
Full scoring        All 26 dimensions now populated
Auto-surveys        Low-risk surveys go out without approval
Real-time call      Live transcript → hypotheses surface during call
```

**The jaw-drop moment:** Stripe shows 3 churned customers. Intercom shows those same 3 customers all asked about CSV export. PostHog shows they all dropped off at the data export screen. One work item: "Build CSV export — $4,200 ARR at risk." Nobody connected these three things. The system did.

**Done when:** One work item is created from 3 different source signals automatically.

---

### Stage 4 — Agent execution layer
*Work doesn't just get identified. It gets done.*

**Duration:** 4–6 weeks  
**New:** Goal Vector AI generation, agent session tracking, multi-terminal PM view

**What ships:**
```
Goal Vector (full):
  → Objective, constraints, toolset, context
  → Success metrics, acceptance criteria, do-not list
  → One-click copy → paste into Claude Code
Agent session tracker:
  → Connect running Claude Code / Cursor sessions
  → Track: task, status, time running, blockers
  → Dashboard: all agents simultaneously
Multi-terminal PM:
  → See all parallel agent sessions
  → Reassign between agents
  → Blocked agent → human inbox
Work queue:
  → Approved items queue up
  → Agents pull in priority order
Outcome logging:
  → Task completed → outcome stored
  → Feeds back to signal scoring (did it work?)
```

**This closes the developer terminal gap:** The founder has 3 Claude Code sessions running. Right now there's no PM layer above them — no visibility into what they're working on, what's blocked, what to prioritize next. This view is that layer.

**Done when:** A work item is approved → Goal Vector generated → pasted into Claude Code → agent executes → outcome logged → all visible from one screen.

---

### Stage 5 — Fully autonomous loop
*The founder only sees what genuinely needs a human.*

**Duration:** Ongoing  
**This is not a destination — it's a direction.**

**What evolves:**
```
Trust calibration     System earns right to auto-execute
                      Starts: ask everything
                      Grows: ask only complex things
                      Matures: ask only what needs a human

Self-improving         Every correction trains the model
                      Your override data = moat nobody can copy

Company memory         Past decisions shape future recommendations
                      "Last time you saw this signal, you built X"

Weekly digest          What the system did autonomously this week
                      What it learned. What it got right and wrong.

Anomaly detection      System knows when something is outside normal
                      Flags things you wouldn't have thought to check
```

**The vision:** Monday morning. Founder opens the app. Inbox has 2 items that genuinely need a decision. Everything else ran. 3 work items were created, scored, and queued while they slept. 1 survey went out. 2 agent sessions completed tasks. The system filed the outcomes. The founder drinks their coffee.

---

## The full timeline

```
Week 1-3     Stage 0    Visual prototype — seed data, world-class design
Week 4-5     Stage 1    PostHog connected — first real signal detected
Week 7-9     Stage 2    Active signals — micro-surveys, interview guides
Week 10-13   Stage 3    Multi-source — Stripe, Intercom, correlation
Week 14-19   Stage 4    Agent execution — Goal Vectors, terminal PM
Week 20+     Stage 5    Autonomous loop — system learns, self-improves
```

---

## The document suite

Every document in this project has a specific job:

| Document | Job | When to read |
|----------|-----|-------------|
| `README.md` | Orientation — what and why | First |
| `MASTER-ROADMAP.md` | This file — where we're going | Before every stage |
| `PRD.md` | Full product spec — all the detail | Deep dives |
| `TECH-SPEC.md` | Stack, schema, API contracts | Before coding |
| `design-brief.md` | Design system — prevents AI slop | Before any UI work |
| `CLAUDE-CODE-PROMPT.md` | Paste into Claude Code to start Stage 0 | When starting build |
| `seed-data/*.json` | Pulseframe demo data | Stage 0 build |

---

## How to start right now

1. Open Claude Code
2. Create new project
3. Put all docs in a `docs/` folder
4. Paste `CLAUDE-CODE-PROMPT.md` as the first message
5. Let it read the docs and build Stage 0

When every acceptance criterion in Stage 0 is checked — and not before — we write the Stage 1 prompt and move forward.

---

## The honest assessment

**What's genuinely novel:**
- Active signal generation (micro-surveys, interview guides) — nobody does this
- Cross-signal correlation — nobody connects the dots across tools
- Goal Vectors as PM output format — right for the agent era
- Using Pulseframe's own PostHog as the first real demo — authentic

**What we need to stay disciplined about:**
- Don't add features to a stage that doesn't need them
- The demo must work in 5 minutes or the product is too complex
- Design quality is non-negotiable — it's Soheil's competitive advantage
- The seed data must feel real — Pulseframe as demo company, not Acme Corp

**The one-sentence pitch:**
*"YC wants a tool where you upload interviews. We build a tool that runs them — and connects everything your tools already know into work your agents can execute."*

---

*This roadmap is the source of truth. When something conflicts with it, update the roadmap first, then update everything else.*
