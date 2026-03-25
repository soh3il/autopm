# Nervous System — Build Documents

**Product:** Autonomous company nervous system  
**Founder:** Soheil Alavi  
**Status:** Pre-build — documents complete, ready for Claude Code  
**Last updated:** March 2026

---

## What we're building

A system that collects signals about your product — passively from your tools, actively from your customers — turns them into prioritized work, and gets that work done.

```
SIGNALS IN → INTELLIGENCE → WORK OUT
```

The founder of a 5-10 person B2B SaaS is currently the nervous system of their company. They check 6-8 dashboards every morning, mentally connect signals, decide what matters, write tickets, brief engineers. This system replaces that function — not the human, but the function.

---

## The document suite

| Document | Purpose | Read when |
|----------|---------|-----------|
| `README.md` | This file — orientation | First |
| `PRD.md` | Full product spec — what we're building and why | Before any build work |
| `ROADMAP.md` | Stage-by-stage plan — what ships when | Before planning sprints |
| `TECH-SPEC.md` | Architecture, stack, schema, API contracts | Before writing code |
| `design-brief.md` | Design system, tokens, components, rules | Before writing any UI |
| `CLAUDE-CODE-PROMPT.md` | Exact prompt to start Claude Code session | When starting a build session |
| `seed-data/` | JSON seed files for prototype | When building Stage 0 |

---

## How the documents relate

```
PRD
 └── defines what to build and for whom
      │
      ├── ROADMAP
      │    └── breaks it into stages with acceptance criteria
      │
      ├── TECH-SPEC
      │    └── how to build it — stack, schema, architecture
      │
      ├── design-brief
      │    └── how it looks — tokens, components, rules
      │
      └── seed-data/
           └── what to put in it — Pulseframe as demo company
```

`CLAUDE-CODE-PROMPT.md` references all of the above and gives Claude Code the orientation to build Stage 0.

---

## The five stages

```
Stage 0  Visual prototype with seed data (Pulseframe demo)
Stage 1  PostHog connected — real signals, real work items
Stage 2  Active signals — micro-surveys, interview guides
Stage 3  Multi-source — Stripe + Intercom + correlation
Stage 4  Agent execution — Goal Vectors, terminal PM layer
Stage 5  Fully autonomous loop — system learns, self-improves
```

Each stage has its own acceptance criteria in `ROADMAP.md`.

---

## The two key insights

**Cross-signal correlation.** Three tools pointing at the same problem = one task. No current tool connects them.

**Active signal generation.** The system doesn't wait for signals — it generates them. It knows your customers (CRM), their value (Stripe), their behavior (PostHog), their complaints (Intercom). It sends 3-question micro-surveys automatically. It writes your interview guides. It tracks hypotheses during live calls.

YC wants a tool where you upload interviews. We build a tool that runs them.

---

## The demo

PostHog connected → system detects 62% funnel drop at onboarding step 3 → auto-sends 3 customers a micro-survey → 2 confirm the pain → system creates a validated work item → founder approves → Goal Vector generated → Claude Code executes.

That loop, end-to-end, is the demo. The founder never opened PostHog.

---

## Demo company for prototype

We use **Pulseframe** (Soheil's own product — pulseframe.io) as the demo company for seed data. Not fake "Acme Corp" data. Real signals a real founder would care about. All seed data carries a `"seed": true` flag and is clearly marked in the UI.
