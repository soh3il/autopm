# Roadmap

**Product:** Autonomous company nervous system  
**Approach:** One stage at a time. Don't start Stage N+1 until Stage N is solid.

---

## Stage 0 — Visual prototype with seed data
**Goal:** Prove the UI/UX. Make it look world-class. Demo-able in 5 minutes.  
**Data:** Seed only (Pulseframe as demo company — see `seed-data/`)  
**Integrations:** None  
**Estimate:** 2–3 weeks

### What ships
- App shell: sidebar, header, main content area
- Activity feed: inbox items + activity log
- Approval flow: approve / dismiss / view details
- Opportunities table: 8 core columns, sortable, filterable
- Detail panel: 2 tabs (Executive Summary + Goal Vector)
- Seed data banner — clearly marks demo data
- Dark mode working from day one
- Company context onboarding form (static, no saving yet)

### Acceptance criteria
- [ ] Loading the app shows the activity feed with 2–3 inbox items from seed data
- [ ] Each inbox item has approve / dismiss actions that visually respond
- [ ] Opportunities table shows 5 seed opportunities with correct badges and scores
- [ ] Clicking a row opens the detail panel from the right
- [ ] Detail panel shows Executive Summary tab with metric cards
- [ ] Goal Vector tab shows a formatted agent-ready output
- [ ] Seed data banner visible at top, with "Connect PostHog" CTA
- [ ] Dark mode toggle works — all components look correct in both modes
- [ ] No AI slop: no purple gradients, no glowing cards — matches design-brief.md
- [ ] Demo walkthrough takes under 5 minutes and is compelling

### What is NOT in Stage 0
- Real API calls of any kind
- Authentication / user accounts
- Saving any state to a database
- Any real scoring (all numbers come from seed JSON)

---

## Stage 1 — PostHog connected (first real signal)
**Goal:** The loop works end-to-end with one real data source.  
**Data:** Real PostHog data + seed data for everything else  
**Integrations:** PostHog REST API  
**Estimate:** 1–2 weeks after Stage 0

### What ships
- PostHog credentials input (API key + project ID)
- Connection validation ("Connected — found 3,847 events")
- Signal polling job (every 15 minutes)
- Signal types extracted: funnel drops, retention anomalies, feature adoption
- Automatic work item generation from signals
- AI scoring (8 core dimensions, not 26 yet)
- Real signals appear in activity feed
- Seed data archived when real data arrives
- Basic company context saved (team size, north star metric)

### Acceptance criteria
- [ ] User can paste PostHog API key and project ID and see confirmation
- [ ] Poll runs within 60 seconds of connecting
- [ ] At least one real signal detected and shown in activity feed
- [ ] Signal has: source (PostHog), type, description, severity, detected_at
- [ ] Approving a signal creates a work item in the opportunities table
- [ ] Work item has AI-generated score across 8 dimensions
- [ ] Seed data banner disappears after first successful poll
- [ ] Error states handled: bad API key, rate limit, no data found

### What is NOT in Stage 1
- Any integration other than PostHog
- Active signal generation (surveys, interview guides)
- Full 26-column scoring
- Goal Vector generation (just the structure, not AI-generated content)

---

## Stage 2 — Active signal generation
**Goal:** Signals are now validated, not just observed. The system generates signals, not just receives them.  
**Data:** PostHog + CRM + active surveys  
**Integrations:** HubSpot or Salesforce (CRM), email sending (Resend or similar)  
**Estimate:** 2–3 weeks after Stage 1

### What ships
- CRM connection (HubSpot first — most common at small startups)
- Customer profile enrichment: ARR, plan, usage, contact info
- Signal weighting by customer ARR
- Micro-survey engine:
  - Identifies customers relevant to a detected signal
  - Generates 3 hypothesis-driven questions
  - Sends via email (Resend) or Intercom
  - Captures responses and adds them as confirmed signals
- Interview guide generator:
  - For high-ARR customers showing churn signals
  - Outputs structured question set with hypotheses
- Synthetic persona builder:
  - Per-customer model from all available data
  - Shows before any human contact

### Acceptance criteria
- [ ] CRM connected — customers visible with ARR values
- [ ] Signal scoring adjusts when customer ARR is known
- [ ] System identifies 3 customers relevant to a funnel drop signal
- [ ] Draft micro-survey generated and shown for human review before sending
- [ ] Human approves → survey goes out via email
- [ ] Response captured → signal marked as "survey confirmed"
- [ ] Confirmed signal has higher priority score than unconfirmed equivalent
- [ ] Interview guide generated for a high-ARR customer with churn signal
- [ ] Guide shows: hypotheses, suggested questions, signals to listen for

### What is NOT in Stage 2
- Real-time call assist (Stage 3)
- Automatic survey sending without human approval (Stage 3)
- Fathom/Fireflies integration

---

## Stage 3 — Multi-source passive + correlation
**Goal:** The "one root cause" insight. Three tools pointing at the same problem = one task.  
**Integrations:** Stripe, Intercom, Fathom/Fireflies, GitHub/Sentry  
**Estimate:** 3–4 weeks after Stage 2

### What ships
- Stripe integration: churn signals, MRR movement, cohort analysis
- Intercom integration: support pattern extraction, feature request clustering
- GitHub/Sentry integration: error spikes, stale PRs
- Fathom/Fireflies: post-call transcript extraction
- Cross-signal correlation engine:
  - Detects when 2+ sources point at same root cause
  - Merges into single work item instead of creating 3 duplicates
  - Shows correlation evidence in detail panel
- Full 26-dimension scoring (all dimensions now have real data)
- Company context fully populated from integrations
- Auto-survey sending (no longer needs human approval for low-risk surveys)
- Real-time call assist (Fathom live transcript → hypothesis surface)

### Acceptance criteria
- [ ] Stripe churn + Intercom complaint pattern + PostHog drop → one work item with correlation note
- [ ] Work item shows all 3 contributing signals in detail panel
- [ ] Score reflects combined signal strength (higher than any single source)
- [ ] Post-call transcript processed within 5 minutes of call ending
- [ ] Transcript signals tagged to customer and their ARR
- [ ] Auto-surveys go out without approval for signals below risk threshold
- [ ] All 26 scoring dimensions populated for most opportunities

---

## Stage 4 — Agent execution layer
**Goal:** Work doesn't just get identified — it gets done. The developer terminal PM layer.  
**Integrations:** Claude Code / Cursor (via Goal Vector format), GitHub, Linear  
**Estimate:** 4–6 weeks after Stage 3

### What ships
- Goal Vector output fully implemented:
  - Objective, constraints, toolset, context, success metrics, acceptance criteria
  - Exportable as markdown for any coding agent
- Agent session tracker:
  - Connect to running Claude Code / Cursor sessions
  - Track: what each session is working on, current status, blockers
  - Dashboard: all running agents, their tasks, estimated completion
- Multi-terminal PM view:
  - See all parallel agent sessions
  - Reassign work items between agents
  - Flag blockers for human attention
- Outcome logging:
  - When an agent completes a task, outcome logged
  - Feeds back into opportunity scoring (did this actually help?)
- Work queue:
  - Approved work items form a queue
  - Agents pull from queue automatically
  - Priority order maintained

### Acceptance criteria
- [ ] Approved work item → Goal Vector generated → copyable in one click
- [ ] Goal Vector pasted into Claude Code → agent understands and executes
- [ ] Active Claude Code sessions visible in dashboard
- [ ] Session shows: task name, time running, last action, status
- [ ] Completed task → outcome logged → feeds back to signal
- [ ] Multiple agents working in parallel visible simultaneously
- [ ] Blocked agent surfaces to human inbox for intervention

---

## Stage 5 — Fully autonomous loop
**Goal:** The founder only sees what genuinely needs a human decision. Everything else runs.  
**Estimate:** Ongoing after Stage 4

### What ships
- Trust calibration: system earns right to auto-execute based on track record
- Self-improving scoring: corrections from human feed model
- Anomaly detection: system knows when something is outside normal range
- Scheduled reporting: weekly digest of what the system did autonomously
- Escalation intelligence: knows when a decision is complex enough for human
- Company memory: past decisions inform future recommendations

### The autonomy spectrum
```
Stage 1: Ask everything
Stage 2: Ask most things
Stage 3: Ask important things
Stage 4: Ask only complex things
Stage 5: Ask only what genuinely needs a human
```

---

## What we're NOT building (and why)

| Rejected idea | Why |
|--------------|-----|
| Multi-model council (Pulseframe) in core product | Too complex for Phase 1; keep as optional integration |
| 26-column table in Stage 0 | Start with 8, earn the rest |
| Generic "AI for everyone" positioning | Too broad — solo founder-PM is the wedge |
| Real-time webhooks in Stage 1 | Polling is fine; webhooks are optimization |
| Mobile app | Desktop first, always |
| Enterprise features (SSO, audit logs, RBAC) | After product-market fit |
