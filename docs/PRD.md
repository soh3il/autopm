# Opportunity Engine — Product Requirements Document
**Version:** 2.0  
**Author:** Soheil Alavi  
**Status:** Shaping — pre-build  
**Last updated:** March 2026  
**Target:** Claude Code build (PostHog wedge, Phase 1)

---

## 1. What This Actually Is

This is not a PM dashboard. It is not a prioritization tool. It is not "Jira with AI."

It is an **autonomous company nervous system** — a system that watches every signal source a company already uses, extracts meaning from those signals, generates work automatically, and either executes that work via agents or routes it to a human for approval.

The founder of a 5-10 person B2B SaaS startup is currently the nervous system. They spend their morning checking 6-8 dashboards, mentally connecting signals that no tool connects, deciding what matters, writing tickets, briefing engineers. This system replaces that function — not the human, but the function.

**The loop:**
```
Signal detected → Intent extracted → Work item created →
Triaged by AI → Human approves or auto-executes →
Agent acts → Outcome logged → System learns
```

**Two insights nobody else has combined:**

**Cross-signal correlation.** Stripe shows churn in a cohort. Intercom shows 4 tickets about the same issue. PostHog shows a funnel drop at step 3. Three dashboards, three mental contexts, one root cause, one task that fixes all three. No current tool connects them.

**Active signal generation.** Every existing PM tool waits for signals to arrive. We generate them. The system knows your customers (CRM), their value (Stripe ARR), their behavior (PostHog), their complaints (Intercom), what they said on their last call (Fathom). It forms a hypothesis — "this customer segment is blocked by X" — and verifies it automatically via a 3-question micro-survey, without the founder scheduling a single call. YC says customer interviews are the most important PM input. We automate the interview.

---

## 2. Why This Hasn't Been Built Before (Honest Assessment)

"Connect all your tools into one intelligent system" is the graveyard of a thousand startups. Zapier, Segment, Databox, Geckoboard, MuleSoft — all tried versions of this. The question must be answered: what's actually different now?

**Three things changed, not two:**

**LLMs can now read unstructured signal and extract intent.** The old bottleneck wasn't connecting tools — it was understanding what came out. A ticket arrived and the old system saw text. Now you can understand it — pattern match across 200 tickets, extract the signal, generate the right work item. That wasn't reliable before 2024.

**Coding agents can now close the loop.** Before, the system could surface a task. But who acts on it? Now the task can go to Claude Code or Cursor and get done. The loop closes. That changes the value from "better dashboard" to "work gets done."

**AI can now generate signals, not just receive them.** This is new as of 2025. The system can form a hypothesis from passive data, write 3 precise questions, send them to the right customers automatically, and get confirmation — without any human involvement. Customer interviews used to require a human to schedule, conduct, and synthesize them. Now the synthesis happens before the human even gets on the call, and the questions are pre-validated against behavioral data. The signal quality goes up while the founder's time investment goes down.

**What has NOT changed:** Connecting to 40 APIs is still slow, fragile, and expensive. Which is why the build strategy is one integration first, prove the intelligence layer, then expand.

---

## 3. Target User

**Primary:** Founder-PM at a 5-10 person B2B SaaS startup

This is the person who:
- Is the CEO, PM, and sometimes does support
- Checks 6-8 dashboards every morning
- Manually triages signals into Slack/Linear/Notion
- Is the company's nervous system by default
- Pays $200/month before the demo is over if it works

**Why not enterprise first:** Enterprise has too many stakeholders, too slow a sales cycle, and too much existing process to replace. Small companies have the sharpest pain, fastest decisions, and loudest word-of-mouth. Start small, build the case study, grow upmarket.

**Typical tool stack (passive signals — system watches):**

| Tool | Signal it generates | Work it creates |
|------|---------------------|-----------------|
| PostHog / Mixpanel | Funnel drops, unused features, retention | UX investigation, deprecation, fix tasks |
| Stripe / ChartMogul | Churn, MRR movement, cohort changes | Churn analysis, onboarding fix, pricing task |
| Intercom / Zendesk | Support patterns, feature requests, NPS | Doc tasks, opportunity scored, retention task |
| GitHub / Sentry | Errors, stale PRs, deploy failures | Bug fix (urgent), review nudge, tech debt |
| Google Ads / SEO | Quality scores, keyword gaps, rank drops | New landing page, SEO optimization task |
| HubSpot / Salesforce CRM | Stale deals, lost deal reasons, pipeline, customer value | Follow-up task, product gap logged, ARR weighting |
| Slack / Notion | Repeated questions, decisions made | Internal doc task, decision logged to memory |
| Fathom / Fireflies | Call transcripts, churn language, requests | Retention risk task, opportunity scored |
| G2 / Competitors | Competitor moves, review patterns | Competitive response task, marketing angle |

**Active signal generation (system generates, not just watches):**

| Method | How it works | Signal produced |
|--------|-------------|-----------------|
| Micro-survey | 3 hypothesis-driven questions sent automatically via email/Intercom to relevant customers | Validated confirmation or refutation of a passive signal |
| Synthetic persona | Data-driven model of each customer segment — behavior + complaints + ARR + call history | Pre-formed hypothesis before any human contact |
| Interview guide | AI-prepared question set for human-led calls, based on gaps in passive signals | Structured questions targeting exactly what's unknown |
| Real-time call assist | During a live call, surfaces active hypotheses to founder as customer speaks | Immediate signal capture, tagged to customer ARR |
| Post-call extraction | Fathom/Fireflies transcript → structured signals, attributed to customer | Verified qualitative signal added to opportunity backlog |

---

## 4. The Three Oversight Modes

Not every signal needs a human. The system is opinionated about when to act vs. when to ask.

**Human in the loop** — AI pauses, presents findings, waits for approval before acting.
Used for: Promoting an opportunity to "build now", sending a Goal Vector to a dev queue, marking a customer as churn risk, deprecating a feature.

**Human on the loop** — AI acts, human observes in real time and can intervene.
Used for: Re-scoring opportunities when new signals arrive, updating priority rankings, generating analysis and drafts.

**Human out of the loop** — AI executes fully autonomously.
Used for: Surfacing new signals, deduplicating mentions, logging decisions, updating the activity feed.

The oversight level is a property of the *decision*, not the system. High-stakes actions pause. Routine actions run. The human's job is to watch the feed and act on what matters.

---

## 5. The Agentic Architecture

```
┌─────────────────────────────────────────────────────┐
│  HUMAN LAYER — observe, command, correct             │
│  Goal vectors · approvals · overrides · audit trail  │
└─────────────────────────┬───────────────────────────┘
                          │
              ┌───────────▼───────────┐
              │   ROUNDTABLE COUNCIL  │  ← high-stakes decisions only
              │  Multi-model debate   │
              │  Claude · GPT · Gemini│
              │  Returns synthesis +  │
              │  dissenting views     │
              └───────────┬───────────┘
                          │ (escalated signals only)
              ┌───────────▼───────────┐
              │   ORCHESTRATOR AGENT  │
              │  Decomposes goals,    │
              │  routes to specialists│
              │  decides: single model│
              │  or council?          │
              └──┬────┬────┬────┬────┘
                 │    │    │    │
         ┌───────┘    │    │    └────────┐
         ▼            ▼    ▼             ▼
    [Discovery]  [Scoring] [Feasibility] [Handoff]
    Monitors     Runs 26   Checks        Generates
    signals      dims      capacity      Goal Vectors
         │            │    │             │
         └────────────┴────┴─────────────┘
                          │
              ┌───────────▼───────────┐
              │  COMPANY CONTEXT MEM  │
              │  Strategy · Capacity  │
              │  Customer ARR · Hist. │
              └───────────┬───────────┘
                          │
              ┌───────────▼───────────┐
              │   LIVE DATA SOURCES   │
              │  PostHog · Stripe     │
              │  Intercom · GitHub    │
              │  Slack · CRM · Ads    │
              └───────────────────────┘
```

### 5.1 When to use Roundtable vs. single model

The key architectural decision: multi-model debate is not always better. It's slower and more expensive. The orchestrator decides which path to take based on decision complexity and stakes.

**Single model (fast path):**
- Routine signal processing — detecting funnel drops, deduplicating mentions
- Structured scoring — running the 26 dimensions against a new opportunity
- Generating drafts — Goal Vector first pass, investigation summaries
- Low-stakes routing — classifying signal type, urgency tier

**Roundtable council (deliberate path):**
- Strategic decisions — "should we build mobile app or API-first?"
- High-stakes prioritization — top opportunity when resources are constrained
- Ambiguous signals — conflicting data pointing in different directions
- Founder override review — "the AI said build, I said delay — let's debate why"
- Quarterly roadmap — which bets to make for the next 90 days

**What the founder sees when Roundtable is invoked:**

Not just "AI recommends: build this."

Instead: "Three models debated this. Claude weighted customer ARR heavily and recommends build. GPT-4 flagged the technical complexity as underestimated and recommends research first. Gemini identified a competitive window closing in 60 days and recommends urgent build. Synthesis: build, but de-risk the technical complexity with a 2-week spike first."

That's meaningfully different from a single recommendation. The founder can see what each model weighted, where they disagreed, and make a more informed call.

### 5.2 Roundtable as infrastructure, not feature

Roundtable is already built. It has an MCP. The nervous system calls it via the MCP — it doesn't rebuild the council capability. This is the right separation:

- **Nervous system** owns: signal detection, context memory, work item creation, activity feed, human approval flows, Goal Vector generation
- **Roundtable** owns: multi-model debate, synthesis, dissenting views, reasoning transparency

When the orchestrator decides a decision warrants the council, it assembles the full context package — all relevant signals, company context, past decisions, constraints — and passes it to Roundtable via MCP. Roundtable returns the synthesis. The nervous system displays it in the activity feed with full debate trail attached.

**Goal Vectors replace User Stories as the output format.**

User stories are instructions for humans: "As a user, I want X so that Y." They prescribe the solution. Coding agents don't need that — they need a quantifiable outcome and constraints. A Goal Vector is:

```
Goal Vector {
  objective:   "Reduce onboarding drop-off at step 3 by 40%"  // the WHAT
  constraint:  "Must not increase infrastructure cost >5%"     // the HOW MUCH  
  toolset:     ["PostHog", "React frontend", "onboarding API"] // the WHERE
  context:     "Step 3 has 62% drop-off per PostHog. Intercom
                shows 8 tickets this month about 'confusing
                setup'. Customer ARR at risk: $180K."
  priority:    "HIGH"
  approved_by: "Soheil · March 25 2026"
}
```

This is what gets handed to a coding agent. Not a PRD. Not a Jira ticket. A Goal Vector with full context attached.

---

## 6. Primary UI: The Activity Feed (Not a Table)

**The dashboard model is wrong for an agentic product.** A dashboard is passive — you go to it. An activity feed is active — it comes to you.

The primary view is a live feed of what the system is doing and what it needs from you.

```
┌─────────────────────────────────────────────────────┐
│  [Command bar: "Set goal..." "Add context..." ]      │
├─────────────────────────────────────────────────────┤
│  INBOX — needs your attention                        │
│  ┌─────────────────────────────────────────────┐    │
│  │ ⚠ APPROVAL NEEDED                           │    │
│  │ PostHog: 62% drop-off at onboarding step 3  │    │
│  │ Correlated with 8 Intercom tickets this mo. │    │
│  │ Estimated ARR at risk: $180K                │    │
│  │ → Recommended: create fix task + assign     │    │
│  │ [Approve & create task] [Dismiss] [Details] │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │ ⚠ APPROVAL NEEDED                           │    │
│  │ Stripe: 3 accounts churned this week        │    │
│  │ All 3 mentioned "missing X" in exit survey  │    │
│  │ → Recommended: elevate X to top opportunity │    │
│  │ [Approve] [Dismiss] [Details]               │    │
│  └─────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────┤
│  ACTIVITY — what the system did automatically        │
│  • Scored 3 new opportunities from PostHog data     │
│  • Deduplicated 12 Intercom mentions → 4 opps       │
│  • Updated priority scores for 8 existing items     │
│  • Logged decision: "CSV export → build Q2"         │
├─────────────────────────────────────────────────────┤
│  OPPORTUNITIES — current state snapshot             │
│  [The table from v1 — still exists, secondary view] │
└─────────────────────────────────────────────────────┘
```

The table from v1 is preserved — it's the "snapshot" view of current state. But it's no longer the primary interaction surface. The feed is.

---

## 7. Opportunities Table (Preserved from v1)

Still exists as the secondary view. Every row is an opportunity, every column is AI-computed.

### 7.1 All Columns (26 total)

| Column | Type | Description |
|--------|------|-------------|
| Feature Idea | Text | Name and one-line description |
| General Score | % + bar | Overall AI-computed priority (0–100%) |
| Decision Recommendation | Badge | Build / Research / Delay / Reject |
| Risk Assessment | % + bar | Composite risk score |
| Type | Badge | New / Improvement / Bug / Compliance |
| Difficulty | Badge | Low / Medium / Hard |
| Business Value | Currency | Estimated ARR impact |
| Priority Movement | % delta | Change vs last analysis |
| Impact Simulation | hidden | 6-month projected impact curve |
| Customer Demand | Number | Mention volume across sources |
| Dev Time | Hours | Estimated engineering hours |
| Strategic Impact | Score | Alignment with current OKRs |
| Competitive Advantage | Score | Differentiation potential |
| AI Confidence Score | % | Confidence in the analysis |
| AI Risk Analysis | Text | Key risks identified |
| Adoption Forecast | % | Predicted user adoption |
| User Sentiment | Sentiment | Positive / Neutral / Negative |
| Support Ticket Reduction | % | Estimated support load reduction |
| Retention Impact | % | Effect on churn/retention |
| Cross Team Dependency | Badge | Eng / Design / Data / Legal |
| Next Steps | Text | AI-recommended immediate actions |
| Launch Strategy | Text | Suggested rollout approach |
| Cost Estimate | Currency | Total estimated build cost |
| Sentiment Data | hidden | Raw sentiment breakdown |
| Risk Reward | hidden | Risk/reward ratio |
| Urgency Level | Badge | Critical / High / Medium / Low |

### 7.2 Table Behaviors
- Columns toggleable via "View Columns" panel
- Sortable and filterable by any column
- Rows selectable (bulk actions)
- Pagination: 10 rows default
- Search across all opportunity names
- Row click → Detail Panel (5 tabs, preserved from v1)

---

## 8. Detail Panel (Preserved from v1, 5 tabs)

### Tab 1: Executive Summary
- Key Decision Summary: value props bullet list + recommended action
- User Story card (AI-generated, 95% confidence badge)
- Feature Explanation card: Description / How It Works / Expected Outcome KPIs
- Three metric cards: Business Value / Customer Demand / Priority Score

### Tab 2: Impact & Prioritization
- Business Impact: Retention / Acquisition / Activation / Revenue (4 quadrants)
- Customer Impact: segments, ARR attribution, "who else benefits"
- Prioritization Frameworks: RICE / Kano / JTBD / Opportunity Solution Tree
- Risk vs. Reward Analysis (Score: X/10)
- High Urgency Alert (conditional)
- Feature Impact Simulator (6-month forecast)

### Tab 3: Feasibility & Execution
- AI Execution Feasibility (Overall: Low/Medium/High + confidence %)
- Technical Feasibility Breakdown (API / Data Processing / Security)
- Training & Integration Timeline (estimated weeks + acceleration factors)
- Resource Requirements (by role + total hours)
- Historical Comparison (on-time delivery / scope changes / resource accuracy)

### Tab 4: Strategic & Market Fit
- Competitive Analysis (Ahead/Behind/Parity badge)
- AI Forecast: Future Demand & Risk (confidence %)
- Data Sources section (shows which signals contributed to this analysis)

### Tab 5: AI Agents
Six agents, each opens a full output panel:
1. AI-Driven Tradeoff Analysis
2. AI Resource Optimizer (3 scenarios: Balanced / Speed / Resource Optimized)
3. Impact Simulator
4. Risk Assessor (4 dimensions: Technical / Resource / Market / Operational)
5. Feature Roadmap Generator (Timeline / Tasks / Milestones views)
6. **Developer Handoff Docs** ← most important; generates Goal Vector for coding agents

---

## 9. Developer Handoff — Goal Vector Output Format

The output that coding agents consume. Not a PRD. Not a user story. A structured Goal Vector.

```markdown
# Goal Vector: [Opportunity Name]
## Status: APPROVED TO BUILD
## Priority: HIGH | Urgency: CRITICAL | Approved by: [name] [date]

## Objective
[Specific, measurable outcome — e.g. "Reduce step 3 drop-off by 40%"]

## Constraints
- Performance: [e.g. "Response time must stay under 200ms"]
- Cost: [e.g. "Must not increase infra cost >5%"]
- Scope: [e.g. "Frontend only — no backend changes"]

## Toolset
- Codebase: [repo + relevant directories]
- APIs available: [list]
- Design system: [link]

## Context (why this matters)
[Signal evidence: PostHog data, Intercom tickets, customer ARR at risk,
 strategic alignment — everything the agent needs to understand the problem]

## Success Metrics
- Primary: [metric + target + measurement method]
- Secondary: [metric + target]
- Guardrail: [what must NOT get worse]

## Acceptance Criteria
- [ ] [Testable, binary criterion]
- [ ] [Testable, binary criterion]

## Known Edge Cases
[Specific scenarios to handle]

## Dependencies
- Blocked by: [none / link]
- Blocks: [none / link]

## Do Not
[Explicit constraints — what the agent must not touch or change]
```

---

## 10. Company Context Memory

The intelligence layer only works if it knows the company. This is stored and updated continuously.

```
CompanyContext {
  team: {
    headcount: number
    engineers: number
    designers: number
    velocity: story_points_per_sprint
    active_projects: string[]
    capacity_available: date
  }

  strategy: {
    bets: string[]              // "expand enterprise", "reduce churn"
    okrs: OKR[]
    north_star: string
    horizon: "quarterly" | "biannual"
    past_decisions: Decision[]  // what was approved, rejected, why
  }

  customers: {
    total: number
    segments: Segment[]         // each: ARR, count, churn_rate
    top_accounts: Account[]     // name, ARR, health_score, mentions
  }

  product: {
    stack: string[]
    integrations: string[]
    tech_debt: string[]
    build_history: Feature[]    // what was built, how long, outcome
  }
}
```

**The moat:** Every time a human overrides an AI recommendation, that signal is captured. "The AI said build, the founder said delay" — that's training data specific to this company that no competitor can replicate. The system gets smarter with use in a way that's impossible to copy from scratch.

---

## 11. Signal Processing Intelligence

When a signal arrives from any source, the AI:

1. **Extracts intent** — what problem does this signal reveal?
2. **Deduplicates** — is this already captured in an existing opportunity?
3. **Attributes** — which customer sent this signal, and what's their ARR?
4. **Correlates** — does this connect to other signals from other sources?
5. **Scores** — recomputes all affected opportunity scores
6. **Routes** — auto-execute, surface for approval, or log silently

### Scoring Model

```
general_score = weighted_average({
  customer_demand:     0.25,  // mention volume × customer ARR
  business_value:      0.20,  // estimated ARR impact
  strategic_alignment: 0.20,  // fit with current OKRs/bets
  feasibility:         0.15,  // inverse of difficulty × dev time
  urgency:             0.10,  // time-sensitivity signals
  competitive:         0.10,  // differentiation potential
})
```

### Context-Aware Scoring Examples
- Feature from 3 customers worth $500K ARR > feature from 50 customers worth $10K ARR
- Feature needing 2 engineers scores lower if both are fully booked for 6 weeks
- Feature aligning with a current OKR gets a strategic multiplier
- Feature a competitor just shipped gets an urgency bump
- Feature a founder previously rejected gets a skepticism penalty

---

## 12. Active Signal Generation Layer

This is what separates us from every other tool in the space — including what YC describes.

YC's "Cursor for PM" asks founders to *upload* customer interviews. That still requires the founder to schedule calls, conduct them, record them, upload them. It's a better workflow, but manual at the source.

We automate the source itself.

### The core insight

Before a human ever picks up the phone, the system already knows:
- **Who** the customer is — CRM (HubSpot / Salesforce)
- **What they're worth** — Stripe ARR, subscription tier
- **How they use the product** — PostHog events, feature usage, session data
- **What they've complained about** — Intercom tickets, support history
- **What they said last time** — Fathom / Fireflies call transcript

From this, the system can form a precise hypothesis before any human contact: *"This customer has been active for 3 months, uses the API heavily, has never touched the dashboard, and submitted a ticket about rate limits. Our assumption: they're trying to automate workflows but are hitting API constraints. Let's verify."*

Then it acts on that hypothesis automatically.

---

### Layer 1: Micro-surveys (fully automated)

The system identifies customers where a passive signal exists but confirmation is needed. It generates 3 hypothesis-driven questions — not generic "how are you finding the product?" but specific, behavior-aware questions:

*"We noticed you haven't used the export feature — is that because you don't need it, because you couldn't find it, or because it doesn't work the way you expected?"*

These go out automatically via email or Intercom, triggered by signal detection. Response rates are higher because the questions feel personally relevant — customers think "how did they know that?"

Responses return as structured signals, attributed to customer ARR, feeding directly into opportunity scoring.

**Signal validity:** A single passive signal (PostHog funnel drop) becomes a validated signal when 2+ customers confirm the same pain via micro-survey. This cross-validation is the validity filter — the system won't create a high-priority work item from passive signal alone if a cheap verification step is available.

**What gets auto-surveyed:**
- Customers who dropped at a specific funnel step
- Customers who have never used a feature the system flagged as low-adoption
- Customers who churned or are showing churn signals (Stripe + PostHog correlation)
- Customers whose cohort shows anomalous behavior vs segment average

**Frequency limits:** Max 1 survey per customer per 30 days. 3 questions maximum. Always opt-out link included.

---

### Layer 2: Synthetic personas (pre-contact intelligence)

Before sending a survey or scheduling a call, the system builds a data-driven model of each customer:

```
Customer: Acme Corp
ARR: $4,800/yr (Pro plan)
Active since: 8 months
Usage pattern: Heavy API, minimal UI, 3x weekly
Support history: 2 tickets — both about rate limits
Last call: "We're building an automation pipeline" (Fathom, 6 weeks ago)
Segment: Developer-led, automation use case

Hypothesis: Acme is building internal tooling on top of the API.
They're likely blocked by rate limits or missing webhook support.
Similar customers who churned cited "API limitations" in exit surveys.
Churn risk: MEDIUM. Window to act: 4-6 weeks.

Suggested action: Proactive outreach + survey about API use case.
Best person to reach: [CEO name] based on last call participant.
```

This isn't a persona invented from thin air. It's a synthesis of every data point the system already has. The founder sees this before making any contact — they walk into every conversation fully prepared.

---

### Layer 3: Interview guide generation

For high-value customers (top 20% ARR, or customers showing churn signals), the system generates a custom interview guide:

```
Interview: Acme Corp — API Use Case Discovery
Prepared: [date] | Duration: 30 min suggested

CONTEXT FOR INTERVIEWER
Acme has been on Pro for 8 months. Heavy API user, minimal UI usage.
Two tickets about rate limits. Last call mentioned "automation pipeline."
Key unknown: what exactly they're building and what's blocking them.

HYPOTHESES TO TEST
H1: Rate limits are blocking a production use case (confidence: HIGH)
H2: They need webhook support we don't have (confidence: MEDIUM)
H3: They're considering building in-house vs. using us (confidence: LOW)

QUESTIONS
Opening: "Tell me about the automation pipeline you mentioned last time — where are you with that?"
Probe H1: "Have you hit any walls with the current API limits?"
Probe H2: "Are you doing any event-driven processing, or is it all polling-based?"
Probe H3: "What would make this a no-brainer to keep building on top of us vs. handling internally?"
Closing: "What's the one thing we could ship that would make your next quarter significantly easier?"

SIGNALS TO LISTEN FOR
→ If they mention specific rate numbers → create "API rate limit increase" opportunity
→ If they mention webhooks → elevate "webhook support" from delay to build
→ If they mention competitors → log competitive signal immediately
```

The founder doesn't prepare for interviews. The system does it for them.

---

### Layer 4: Real-time call assist

During a live call (via Fathom, Fireflies, or any recording tool), the system monitors the transcript in real-time and surfaces relevant context to the founder:

- Customer mentions "export" → system surfaces the export-related signals and pending hypothesis
- Customer expresses frustration → system flags sentiment shift, suggests probe question
- Customer mentions a competitor → system logs immediately as competitive signal
- Customer confirms a hypothesis → system marks H1/H2/H3 as validated in real-time

The founder stays present in the conversation. The system handles the note-taking, hypothesis tracking, and signal capture simultaneously.

---

### Layer 5: Post-call extraction (automated)

After every recorded call:
1. Transcript pulled from Fathom/Fireflies
2. Claude extracts: pain points mentioned, feature requests, competitive mentions, churn signals, sentiment
3. Each extraction attributed to the customer (and their ARR)
4. Signals scored and added to opportunity backlog automatically
5. Interview guide hypotheses marked as confirmed / refuted / unclear
6. Next suggested action generated: "Follow up with API rate limit increase proposal — customer confirmed blocking use case"

The founder's time on the call is the input. The structured signals are the output. Nothing falls through the cracks.

---

### The validity filter

Not all signals are created equal. The system weights signals by:

```
Signal weight = base_signal_strength
  × customer_arr_weight        // $10K ARR customer = 10x weight of $100/mo
  × confirmation_multiplier    // passive only = 1x, survey confirmed = 3x, interview confirmed = 5x
  × recency_decay              // signal from today > signal from 6 months ago
  × segment_breadth            // 1 customer = 1x, same signal from 5 customers = 4x
```

A single passive signal from a small customer doesn't create a work item. The same signal confirmed by interview from a high-ARR customer in a key segment goes straight to the inbox as high-priority.

This is why the active signal layer matters: it's the confirmation step that turns noise into validated product intelligence.

---

### What this means vs. competitors

| Capability | Dovetail | Productboard | BuildBetter | YC vision | **This** |
|-----------|----------|-------------|-------------|-----------|----------|
| Watches passive signals | No | No | Partial | No | Yes |
| Generates active signals | No | No | No | No | **Yes** |
| Auto-sends micro-surveys | No | No | No | No | **Yes** |
| Prepares interview guides | No | No | No | No | **Yes** |
| Real-time call assist | No | No | No | No | **Yes** |
| Cross-validates signals | No | No | No | No | **Yes** |
| Weights by customer ARR | No | No | No | No | **Yes** |

YC wants a tool where you *upload* interviews. We build a tool that *runs* them.

---

### Stage 1: Intelligence Layer (Build this first)
Connect data sources, extract intent, score and surface work. Humans still execute. You're replacing the "what should we work on" function.

Value prop: "Stop checking 6 dashboards. Everything that matters comes to you."

### Stage 2: Agent Handoff (Build second)
Generate Goal Vectors. Coding agents, content agents, design agents pick them up and execute. You're replacing the "write the ticket and brief the team" function.

Value prop: "Work doesn't just get identified. It gets done."

### Stage 3: Closed Loop (Build third)
Outcomes feed back in. The system learns what kinds of work actually move the metrics. You're replacing the "did that work?" function.

Value prop: "The system gets smarter every week. It knows what works for your company specifically."

Stage 1 alone is a $50-200/month SaaS that saves a founder 10 hours a week. Stage 3 is a company's operating system.

---

## 13. Phase 1 MVP — PostHog Wedge

### Why PostHog first
- Soheil already has a working PostHog integration from Roundtable
- Signals are clean and structured (events, funnels, sessions, cohorts)
- "What to do" is usually unambiguous — funnel drop → investigate and fix
- Developer-facing tool → fastest early adopters
- Avoids the "connect everything" trap — prove the intelligence layer on one source

### Phase 1 Scope

**Build in this order:**

1. **PostHog API integration** — pull events, funnels, retention data, session recordings
2. **Signal extraction** — Claude analyzes PostHog data, identifies meaningful patterns
3. **Work item generation** — converts signals into scored, structured tasks
4. **Activity Feed UI** — shows what the system found and what it recommends
5. **Approval flow** — human approves/dismisses/modifies before anything executes
6. **Opportunities table** — snapshot view of all generated items
7. **Company context onboarding** — team size, OKRs, strategy bets (simple form)
8. **Goal Vector generator** — Developer Handoff Docs for approved items

**Phase 1 demo scenario:**
Connect PostHog → system analyzes last 30 days → surfaces "62% drop-off at onboarding step 3, affecting $180K ARR" → generates investigation task → founder approves → Goal Vector generated → ready for Claude Code to execute.

That loop, working end-to-end, is the demo. One nerve. Proven.

### What is NOT in Phase 1
- Any integration other than PostHog
- Stripe, Intercom, Slack, GitHub (Phase 2)
- Real-time webhooks (polling is fine for Phase 1)
- Multi-user collaboration
- Roadmap view
- Closed-loop learning (Phase 3)

---

## 14. Technical Architecture

### Frontend
- React + TypeScript
- Tailwind CSS
- Shadcn/ui components
- TanStack Table (opportunities table)
- TanStack Query (data fetching)
- Real-time activity feed via polling or WebSocket

### Backend
- Next.js API routes (or Node/Express)
- PostgreSQL (primary database)
- Redis (caching + job queues)
- Bull/BullMQ (background signal processing jobs)

### AI Layer
- Anthropic Claude API (claude-sonnet-4-6)
- Structured output via tool use for all scoring and signal extraction
- Embeddings for semantic deduplication of opportunities
- Company context injected into every analysis call
- Human correction capture → fine-tuning pipeline (Phase 3)

---

## 14b. Integration API Reference

All integrations use direct REST API calls. No MCP, no middleware. One exception: Roundtable is called via its MCP. Everything else is REST.

### Authentication pattern (same for all)
Credentials stored encrypted in the `Integration` table. Injected at request time via environment or secrets manager. Never logged, never exposed to frontend.

---

### Integration 1: PostHog (Phase 1 — build first)

**Base URL:** `https://us.posthog.com` (or `https://eu.posthog.com` for EU-hosted)

**Auth:** Personal API Key via Authorization header
```
Authorization: Bearer phx_your_personal_api_key
```

**Required credentials from user:**
- `POSTHOG_API_KEY` — Personal API key (created in Account Settings → Personal API Keys)
- `POSTHOG_PROJECT_ID` — Numeric project ID (found in URL: `/project/12345/...`)
- `POSTHOG_HOST` — `https://us.posthog.com` or custom self-hosted URL

**Rate limits:**
- Analytics endpoints (insights, persons, recordings): 240/min, 1200/hour
- Query endpoint (`/api/projects/:id/query`): 2400/hour
- Strategy: poll every 15 minutes, well within limits

---

**Endpoint 1: Funnel analysis** ← most important signal for Phase 1
```
POST /api/projects/{project_id}/insights/funnel/

Headers:
  Authorization: Bearer {api_key}
  Content-Type: application/json

Body:
{
  "insight": "FUNNELS",
  "events": [
    {"id": "signup_started", "order": 0},
    {"id": "email_verified", "order": 1},
    {"id": "onboarding_complete", "order": 2}
  ],
  "date_from": "-30d",
  "funnel_window_days": 14
}

Key response fields:
  result[n].count          → users who reached this step
  result[n].conversion_rate → % who converted from previous step
  result[n].average_conversion_time → seconds between steps
  result[n].name           → step name
```

**Signal to extract:** Any step with `conversion_rate < 60%` → create investigation task.

---

**Endpoint 2: Trends (event volume over time)**
```
GET /api/projects/{project_id}/insights/trend/

Query params:
  events=[{"id":"page_view"}]
  date_from=-7d
  interval=day

Key response fields:
  result[n].data[]         → daily counts array
  result[n].label          → event name
  result[n].aggregated_value → total
```

**Signal to extract:** Event volume drop >30% week-over-week → create investigation task.

---

**Endpoint 3: Retention**
```
GET /api/projects/{project_id}/insights/retention/

Query params:
  date_from=-8w
  target_entity={"id":"signup","type":"events"}
  returning_entity={"id":"active","type":"events"}
  period=Week
  retention_type=retention_first_time

Key response fields:
  result[n].date           → cohort week
  result[n].values[n].count → retained users at week n
  result[n].values[n].percentage → retention rate
```

**Signal to extract:** Week 1 retention dropping below 40% → churn risk task.

---

**Endpoint 4: Session recordings list** (find rage clicks, dead clicks)
```
GET /api/projects/{project_id}/session_recordings/

Query params:
  properties=[{"key":"$session_duration","value":30,"operator":"gt"}]
  order=-start_time
  limit=50

Key response fields:
  results[n].id            → recording ID
  results[n].person        → user who recorded
  results[n].click_count   → total clicks
  results[n].rage_click_count → rage clicks (frustration signal)
  results[n].activity_score → engagement score
```

**Signal to extract:** Recordings with `rage_click_count > 3` on same element → UX bug task.

---

**Endpoint 5: HogQL query** (most flexible — use for custom signal extraction)
```
POST /api/projects/{project_id}/query/

Body:
{
  "query": {
    "kind": "HogQLQuery",
    "query": "SELECT event, count() as cnt FROM events WHERE timestamp > now() - interval 7 day GROUP BY event ORDER BY cnt DESC LIMIT 20"
  }
}

Key response fields:
  results[][]              → rows of query results
  columns[]               → column names
```

**Use for:** Custom signal queries, feature adoption analysis, error event frequency.

---

**Endpoint 6: Persons list** (match signals to customers)
```
GET /api/projects/{project_id}/persons/

Query params:
  properties=[{"key":"email","value":"@acme.com","operator":"icontains"}]
  limit=100

Key response fields:
  results[n].id            → PostHog person ID
  results[n].distinct_ids  → array of user identifiers
  results[n].properties    → all person properties (email, plan, ARR if set)
```

**Use for:** Attributing signals to specific customers and their ARR.

---

**PostHog polling job (runs every 15 minutes):**
```typescript
async function pollPostHog(integration: Integration) {
  const signals: Signal[] = []

  // 1. Pull funnel data for all configured funnels
  const funnels = await getFunnelInsights(integration)
  signals.push(...extractFunnelDropSignals(funnels))

  // 2. Pull retention data
  const retention = await getRetentionData(integration)
  signals.push(...extractRetentionSignals(retention))

  // 3. Pull recent rage-click recordings
  const recordings = await getRecordingsWithRageClicks(integration)
  signals.push(...extractRageClickSignals(recordings))

  // 4. Run custom HogQL queries for error events
  const errors = await queryErrorEvents(integration)
  signals.push(...extractErrorSignals(errors))

  // 5. Store signals, deduplicate, trigger scoring
  await processSignals(signals, integration.company_id)
}
```

---

### Integration 2: Stripe (Phase 2)

**Base URL:** `https://api.stripe.com/v1`

**Auth:** Secret key via Authorization header (Basic auth, key as username)
```
Authorization: Bearer sk_live_your_secret_key
```

**Required credentials:**
- `STRIPE_SECRET_KEY` — Secret key (never publishable key)

**Rate limits:** 100 reads/second per key — effectively unlimited for polling use

---

**Key endpoints:**

**Subscriptions — detect churn signals**
```
GET /v1/subscriptions?status=canceled&created[gte]={7_days_ago}&limit=100

Key fields:
  data[n].id               → subscription ID
  data[n].customer         → customer ID (join with /v1/customers)
  data[n].canceled_at      → when they churned
  data[n].cancellation_details.reason → why they churned
  data[n].cancellation_details.comment → free text reason
  data[n].metadata         → any custom fields you've set
```

**Customers — get ARR per customer**
```
GET /v1/customers/{customer_id}

Key fields:
  id, email, name, created
  metadata                 → custom fields (plan, ARR if stored here)
  subscriptions.data[]     → active subscriptions
```

**Compute MRR manually:**
```
GET /v1/subscriptions?status=active&limit=100&expand[]=data.items

For each subscription:
  mrr += (plan.amount / (plan.interval === 'year' ? 12 : 1)) * quantity
```

**Webhook events to listen for (real-time, Phase 2+):**
```
customer.subscription.deleted  → churn signal (immediate)
customer.subscription.updated  → upgrade/downgrade signal
invoice.payment_failed         → involuntary churn risk
customer.created               → new customer (expansion tracking)
```

**Stripe polling job (runs every hour):**
```typescript
async function pollStripe(integration: Integration) {
  const signals: Signal[] = []

  // 1. Recent cancellations with reasons
  const canceled = await getRecentCancellations(integration, days=7)
  signals.push(...extractChurnSignals(canceled))

  // 2. Failed payments (involuntary churn risk)
  const failedInvoices = await getFailedInvoices(integration, days=7)
  signals.push(...extractPaymentFailureSignals(failedInvoices))

  // 3. MRR snapshot (store for trend detection)
  const mrr = await computeCurrentMRR(integration)
  await storeMRRSnapshot(mrr, integration.company_id)

  await processSignals(signals, integration.company_id)
}
```

---

### Integration 3: Intercom (Phase 2)

**Base URL:** `https://api.intercom.io`

**Auth:** Access token via Authorization header
```
Authorization: Bearer your_access_token
Intercom-Version: 2.14
Accept: application/json
```

**Required credentials:**
- `INTERCOM_ACCESS_TOKEN` — From Developer Hub → Configure → Authentication

---

**Key endpoints:**

**List conversations (recent)**
```
GET /conversations?order=desc&sort=updated_at&per_page=50

Key fields:
  conversations[n].id
  conversations[n].created_at
  conversations[n].source.body  → first message content
  conversations[n].contacts[].id → customer ID
  conversations[n].state         → open | closed | snoozed
  conversations[n].statistics.count_replies
```

**Get full conversation with all messages**
```
GET /conversations/{id}?display_as=plaintext

Key fields:
  conversation_parts.conversation_parts[] → all messages
  Each part: body, author.type (user|admin), created_at
```

**Pattern detection strategy:**

Don't read every ticket individually — extract patterns in batches:

```typescript
async function pollIntercom(integration: Integration) {
  // 1. Fetch last 100 closed conversations from past 7 days
  const conversations = await getRecentConversations(integration, limit=100)

  // 2. Extract text from all conversations
  const texts = conversations.map(c => ({
    id: c.id,
    customer_id: c.contacts[0]?.id,
    text: extractPlainText(c)
  }))

  // 3. Send batch to Claude for pattern extraction
  const patterns = await extractPatterns(texts)
  // Claude returns: [{pattern: "CSV export", count: 12, customer_ids: [...]}]

  // 4. Convert patterns to signals
  const signals = patterns.map(p => ({
    type: 'feature_request_pattern',
    description: p.pattern,
    mention_count: p.count,
    customer_ids: p.customer_ids,
    source: 'intercom'
  }))

  await processSignals(signals, integration.company_id)
}
```

---

### Data flow: signal → database → work item

```
API Poll
  │
  ▼
Signal extracted
  {
    source: "posthog",
    type: "funnel_drop",
    description: "62% drop at onboarding step 3",
    raw_data: { step: 3, conversion_rate: 0.38, users_affected: 847 },
    severity: "high",
    detected_at: timestamp
  }
  │
  ▼
Deduplication check
  → Has a similar signal been seen in last 7 days?
  → If yes: update existing, increment frequency
  → If no: create new Signal record
  │
  ▼
ARR attribution (if customer_ids available)
  → Join with Customer table
  → Compute total ARR at risk
  → Attach to signal
  │
  ▼
Work item generation (Claude analysis)
  → Is this signal worth a work item?
  → What type? (bug | investigation | opportunity | task)
  → What priority?
  → Attach all context
  │
  ▼
Routing decision
  → Low risk: add to activity feed silently
  → Medium risk: surface in inbox for approval
  → High stakes / ambiguous: trigger Roundtable council
  │
  ▼
WorkItem stored
  → Visible in activity feed
  → Available in opportunities table
  → Awaiting human action or auto-execution
```

---

### Credentials storage

All API keys stored encrypted at rest using AES-256.

```typescript
// Never store plaintext in DB
const Integration = {
  id: uuid,
  company_id: uuid,
  type: "posthog" | "stripe" | "intercom" | ...,
  credentials: encrypt({
    api_key: "phx_...",
    project_id: "12345",
    host: "https://us.posthog.com"
  }),
  scopes: ["read:events", "read:persons", "read:insights"],
  last_synced_at: timestamp,
  status: "active" | "error" | "paused",
  error_message?: string
}
```

**Onboarding UX for credentials:**
- Simple form: "Paste your PostHog Personal API Key" + "Paste your Project ID"
- System validates immediately with a test call to `/api/projects/{id}/`
- Shows "Connected — found 3,847 events" on success
- Never show the key back to the user after entry

### Core Data Model

```
Signal {
  id
  source: "posthog" | "stripe" | "intercom" | ...
  type: "funnel_drop" | "error_spike" | "churn" | "feature_request" | ...
  raw_data: JSON
  extracted_intent: string
  customer_id?: string
  arr_at_risk?: number
  detected_at: timestamp
}

WorkItem {
  id
  title: string
  description: string
  source_signals: Signal[]
  type: "opportunity" | "bug" | "task" | "investigation"
  status: "pending_approval" | "approved" | "dismissed" | "executing" | "done"
  scores: WorkItemScores
  goal_vector?: GoalVector
  created_at: timestamp
  approved_by?: string
  approved_at?: timestamp
}

GoalVector {
  id
  work_item_id
  objective: string
  constraints: string[]
  toolset: string[]
  context: string
  success_metrics: Metric[]
  acceptance_criteria: string[]
  do_not: string[]
  generated_at: timestamp
}

CompanyContext {
  id
  team_config: JSON
  strategy_config: JSON
  customer_segments: JSON
  product_config: JSON
  decision_history: Decision[]
  updated_at: timestamp
}
```

---

## 15. The Product Stack

These are two products that work together, not one product trying to do everything:

**Roundtable** (already built)
- Multi-model AI council
- Invoked for high-stakes, ambiguous decisions
- Returns synthesis + dissenting views + reasoning trail
- Has MCP — callable programmatically

**The nervous system** (building now)
- Watches signals continuously
- Processes routine signals with single model (fast, cheap)
- Escalates complex decisions to Roundtable via MCP
- Owns the activity feed, context memory, approval flows, Goal Vector output
- Feeds Roundtable the right question with full context pre-assembled

**Why this is better than either alone:**

Roundtable without a nervous system is reactive — the founder has to remember to ask it something. The nervous system without Roundtable is a single point of view on every decision. Together: the system watches everything, knows when something is hard enough to deserve a council, and convenes one automatically.

A competitor building a nervous system from scratch would also have to build the multi-model reasoning layer. You already have it.

---

## 16. Competitive Position

### Why others failed at this
Zapier, Segment, Databox — they built plumbing without intelligence. The integration was the product. Here, the integration is infrastructure. The intelligence is the product.

### Current competitors in the PM space
- Productboard — feedback → roadmap, no agentic layer, no signal watching
- Dovetail — qualitative research, no cross-source correlation, no execution
- BuildBetter — best at synthesis, still copilot not agent, no closed loop
- Linear (moving away from issues) — recognizes the problem, solving from wrong end

### The actual moat
Not the integrations. Not the AI model. The company-specific context that accumulates over time. Every correction a founder makes, every override, every "yes build this" / "no skip this" — that's a dataset about how *this company* makes decisions that no competitor can buy or replicate.

| Dimension | Productboard | Dovetail | BuildBetter | **This** |
|-----------|-------------|----------|-------------|----------|
| Watches signals continuously | No | No | No | Yes |
| Cross-source correlation | No | No | Partial | Yes |
| Agentic execution | No | No | No | Yes |
| Goal Vector output | No | No | No | Yes |
| Knows your company | No | No | No | Yes |
| Learns from corrections | No | No | No | Yes |
| Design quality | Medium | High | Medium | High |

---

## 18. Prototype Plan

### What we're building first

A functional, visually world-class prototype using seed data. Not a wireframe. Not a Figma mock. A working Next.js application that looks like a real product and can be demoed, iterated on, and eventually connected to real PostHog data.

### Design standard

See `design-brief.md` — the complete design language document. The short version:
- Study Linear (density, dark mode, restraint), Stripe (data clarity, hairline borders), Airbnb (warmth, breathing room)
- shadcn/ui + Tailwind v4 as the component foundation
- Inter font, semantic CSS color variables, 4px spacing base
- No AI slop — no purple gradients, no glowing cards, no "AI" written everywhere
- Color encodes meaning, never decoration
- Dark mode works from day one

### Seed data strategy

**Sample company:** Roundtable (Soheil's own product) — not "Acme Corp"

Using Roundtable as the demo company means:
- Signals feel real and specific (onboarding drop-off, retention curves, unused features)
- The founder can demo it authentically — it's his actual company
- Replacing seed with real PostHog data is a clean swap, not a rebuild

All seed data carries `seed: true` flag. A banner at the top of the app clearly marks it as demo data. When PostHog is connected, seed data is archived and real data takes over.

### Build order for prototype

```
Week 1 — Shell and activity feed
  □ Next.js 15 project setup (TypeScript, Tailwind v4, shadcn)
  □ Design system: CSS variables, typography scale, color tokens
  □ App shell: sidebar, header, main content layout
  □ Activity feed screen with seed inbox items
  □ Approval flow: approve / dismiss / view details
  □ Seed data loaded from /data/seed/*.json

Week 2 — Opportunities table and detail panel
  □ Opportunities table with all 26 columns (toggleable)
  □ Sort, filter, search
  □ Detail panel (drawer) with 5 tabs
  □ All tab content seeded with Roundtable data
  □ Decision recommendation badges
  □ Metric cards (Business Value, Customer Demand, Priority Score)

Week 3 — AI agents and Goal Vector
  □ AI Agents tab with 6 agent cards
  □ Feature Roadmap Generator output (seeded)
  □ Developer Handoff Docs — Goal Vector format
  □ Risk Assessor output
  □ Resource Optimizer with 3 scenarios

Week 4 — Polish and PostHog connection
  □ Dark mode polish
  □ Loading states and empty states
  □ Company context / onboarding form
  □ PostHog API connection (replace seed data)
  □ First real signal detection and display
```

### File structure

```
/app
  /layout.tsx          ← shell: sidebar + header
  /page.tsx            ← redirects to /feed
  /feed/page.tsx       ← activity feed (primary view)
  /opportunities/
    /page.tsx          ← opportunities table
    /[id]/page.tsx     ← detail panel (or use drawer)
  /settings/
    /page.tsx          ← integrations, company context

/components
  /shell/
    Sidebar.tsx
    Header.tsx
  /feed/
    InboxItem.tsx
    ActivityItem.tsx
    SeedBanner.tsx
  /opportunities/
    OpportunitiesTable.tsx
    DetailPanel.tsx
    tabs/
      ExecutiveSummary.tsx
      ImpactPrioritization.tsx
      FeasibilityExecution.tsx
      StrategicMarketFit.tsx
      AIAgents.tsx
  /ui/                 ← shadcn components (auto-generated)

/data
  /seed/
    company.json       ← Roundtable company context
    signals.json       ← seed PostHog signals
    opportunities.json ← seed opportunities (pre-scored)
    activity.json      ← seed activity feed items

/lib
  /posthog.ts          ← PostHog API client
  /claude.ts           ← Anthropic API client
  /seed.ts             ← seed data loader + flag utilities

/styles
  globals.css          ← CSS variables, Inter font
```

---

## 19. Claude Code Prompt

Use this to start the Claude Code session:

```
Build a Next.js 15 application for an "autonomous company nervous system" — 
a tool that watches product signals and surfaces work items for founder approval.

Read these files before writing any code:
1. opportunity-engine-prd-v2.md — full product spec
2. design-brief.md — design system, components, seed data

Start with:
1. Project setup: Next.js 15, TypeScript strict, Tailwind v4, shadcn/ui
2. Design system: implement CSS variables from design-brief.md globals.css
3. Inter font loaded (Google Fonts or self-hosted)
4. App shell: sidebar (220px) + header (48px) + main content area
5. Seed data: load /data/seed/*.json (Roundtable company context)
6. Activity feed: inbox items with approve/dismiss, activity log below
7. Seed data banner at top

The design must look world-class — study Linear, Stripe, and Airbnb. 
No gradients. No glow effects. Color only to encode meaning.
Dark mode works from day one.
Every component uses the design tokens defined in design-brief.md.

After shell and feed are working, move to the opportunities table.
```


1. **Escalation threshold:** What's the rule that decides single model vs. Roundtable? Score above X? Involves strategic bet? Human explicitly requests council? Start with explicit — founder can always trigger "debate this" — then add auto-escalation.

2. **Onboarding:** What's the minimum context input to make the first PostHog analysis meaningful? How does the founder set strategy, OKRs, and team capacity without it feeling like homework?

3. **Trust calibration:** How does the system earn the right to execute autonomously vs. always asking? What's the progression from "ask everything" to "just do it"?

4. **The name:** "Opportunity Engine" was right for a PM tool. This is bigger. Something that captures signal → nervous system → council → action. Needs more thought. The Roundtable brand is already established — does the nervous system live under that umbrella, or beside it?

5. **Pricing:** Two products, potentially two revenue streams, or one bundle? Stage 1 (intelligence only) prices differently from Stage 2 (with execution). Roundtable already has usage-based pricing — does the nervous system layer on top?

6. **The demo moment:** PostHog funnel analysis → surfaces a real problem → system decides this is complex enough to convene Roundtable → three models debate it → founder sees the synthesis with full reasoning trail → approves the Goal Vector. That full loop, in under 10 minutes from signup, is the demo.

---

*End of PRD v2.0 — PostHog wedge, agentic architecture, loop system*
*Previous version: v1.0 (dashboard-first, PM tool framing)*
