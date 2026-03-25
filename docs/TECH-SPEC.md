# Technical Specification

**Product:** Autonomous company nervous system  
**Stack decision:** Next.js 15, TypeScript strict, PostgreSQL, Anthropic Claude API  
**Principle:** Build the simplest thing that proves the concept. Optimize later.

---

## Stack

```
Frontend     Next.js 15 (App Router), React 19, TypeScript strict
Styling      Tailwind CSS v4, shadcn/ui (copy-paste ownership)
State        Zustand (lightweight, no Redux overhead)
Data tables  TanStack Table v8
Charts       Recharts via shadcn chart components
Icons        Lucide React

Backend      Next.js API routes (co-located with frontend, Stage 0-2)
             Separate Node.js service when polling gets complex (Stage 3+)
Database     PostgreSQL (Supabase for Stage 0-1, self-hosted Stage 3+)
Cache        Redis (Bull/BullMQ for polling jobs, Stage 1+)
ORM          Prisma (type-safe, excellent DX)

AI           Anthropic Claude API (claude-sonnet-4-6)
             Structured output via tool use for all scoring
             Embeddings for deduplication (Stage 2+)

Auth         Clerk or NextAuth v5 (Stage 1 — not needed for Stage 0)
Email        Resend (micro-surveys, Stage 2)
Deploy       Vercel (frontend + API routes), Railway (background jobs)
```

---

## Project structure

```
/
├── app/                          Next.js App Router
│   ├── layout.tsx                Root layout — shell (sidebar + header)
│   ├── page.tsx                  Redirect → /feed
│   ├── feed/
│   │   └── page.tsx              Activity feed (primary view)
│   ├── opportunities/
│   │   └── page.tsx              Opportunities table
│   ├── settings/
│   │   ├── page.tsx              Settings hub
│   │   ├── integrations/page.tsx Connect PostHog, Stripe, etc.
│   │   └── company/page.tsx      Company context form
│   └── api/
│       ├── signals/route.ts      Signal ingestion endpoint
│       ├── opportunities/route.ts CRUD for opportunities
│       ├── posthog/
│       │   └── poll/route.ts     Manual poll trigger
│       └── survey/
│           └── respond/route.ts  Survey response webhook
│
├── components/
│   ├── shell/
│   │   ├── Sidebar.tsx
│   │   └── Header.tsx
│   ├── feed/
│   │   ├── ActivityFeed.tsx      Container — inbox + activity
│   │   ├── InboxItem.tsx         Single approval item
│   │   ├── ActivityItem.tsx      Single log item
│   │   └── SeedBanner.tsx        Demo data indicator
│   ├── opportunities/
│   │   ├── OpportunitiesTable.tsx TanStack Table wrapper
│   │   ├── columns.tsx           Column definitions
│   │   ├── DetailPanel.tsx       Drawer container
│   │   └── tabs/
│   │       ├── ExecutiveSummary.tsx
│   │       ├── ImpactPrioritization.tsx
│   │       ├── FeasibilityExecution.tsx
│   │       ├── StrategicMarketFit.tsx
│   │       └── AIAgents.tsx
│   └── ui/                      shadcn components (auto-generated)
│
├── lib/
│   ├── db/
│   │   ├── schema.ts             Prisma schema (also see below)
│   │   └── client.ts             Prisma client singleton
│   ├── ai/
│   │   ├── claude.ts             Anthropic client + scoring functions
│   │   ├── signal-extract.ts     Signal → intent extraction
│   │   ├── opportunity-score.ts  Scoring across 8 dimensions
│   │   └── goal-vector.ts        Goal Vector generation
│   ├── integrations/
│   │   ├── posthog.ts            PostHog API client
│   │   ├── stripe.ts             Stripe API client (Stage 2)
│   │   └── intercom.ts           Intercom API client (Stage 3)
│   ├── jobs/
│   │   └── poll-posthog.ts       Background polling job
│   ├── seed/
│   │   └── loader.ts             Loads seed data from JSON files
│   └── utils.ts                  Shared utilities
│
├── data/
│   └── seed/
│       ├── company.json          Roundtable company context
│       ├── signals.json          Seed PostHog signals
│       ├── opportunities.json    Seed opportunities (pre-scored)
│       └── activity.json         Seed activity feed items
│
├── styles/
│   └── globals.css               CSS variables, Inter font, base styles
│
└── prisma/
    └── schema.prisma             Database schema
```

---

## Database schema (Prisma)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── Company ──────────────────────────────────────────

model Company {
  id          String   @id @default(cuid())
  name        String
  url         String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  teamConfig     Json?   // headcount, engineers, velocity
  strategyConfig Json?   // bets, OKRs, north star
  customerConfig Json?   // segments, ARR ranges
  productConfig  Json?   // stack, integrations, tech debt

  integrations  Integration[]
  signals       Signal[]
  workItems     WorkItem[]
  decisions     Decision[]

  isSeed Boolean @default(false)
}

// ─── Integration ──────────────────────────────────────

model Integration {
  id          String            @id @default(cuid())
  companyId   String
  type        IntegrationType
  credentials Json              // encrypted at rest
  scopes      String[]
  status      IntegrationStatus @default(ACTIVE)
  errorMessage String?
  lastSyncedAt DateTime?
  createdAt   DateTime          @default(now())
  updatedAt   DateTime          @updatedAt

  company Company @relation(fields: [companyId], references: [id])
  signals Signal[]

  @@index([companyId, type])
}

enum IntegrationType {
  POSTHOG
  STRIPE
  INTERCOM
  ZENDESK
  GITHUB
  SENTRY
  HUBSPOT
  SALESFORCE
  FATHOM
  FIREFLIES
  GOOGLE_ADS
}

enum IntegrationStatus {
  ACTIVE
  ERROR
  PAUSED
  DISCONNECTED
}

// ─── Signal ───────────────────────────────────────────

model Signal {
  id            String       @id @default(cuid())
  companyId     String
  integrationId String?
  type          SignalType
  source        String       // "posthog", "intercom", "survey", etc.
  title         String
  description   String
  severity      Severity     @default(MEDIUM)
  rawData       Json?        // original API response
  extractedIntent String?   // Claude's interpretation
  arrAtRisk     Float?       // estimated ARR impacted
  usersAffected Int?
  customerIds   String[]     // CRM customer IDs
  status        SignalStatus @default(PENDING)
  confirmedAt   DateTime?    // when survey/interview confirmed this
  detectedAt    DateTime     @default(now())
  createdAt     DateTime     @default(now())

  company     Company      @relation(fields: [companyId], references: [id])
  integration Integration? @relation(fields: [integrationId], references: [id])
  workItems   WorkItemSignal[]

  isSeed Boolean @default(false)

  @@index([companyId, status])
  @@index([companyId, type])
  @@index([detectedAt])
}

enum SignalType {
  FUNNEL_DROP
  RETENTION_DROP
  FEATURE_UNUSED
  ERROR_SPIKE
  CHURN_SIGNAL
  PAYMENT_FAILED
  SUPPORT_PATTERN
  FEATURE_REQUEST
  COMPETITIVE_MOVE
  PR_STALE
  SURVEY_RESPONSE
  INTERVIEW_EXTRACT
  CUSTOM
}

enum Severity {
  CRITICAL
  HIGH
  MEDIUM
  LOW
}

enum SignalStatus {
  PENDING
  CONFIRMED    // verified by survey or interview
  REFUTED      // customer said this isn't a real problem
  PROCESSED    // turned into a work item
  IGNORED
}

// ─── WorkItem ─────────────────────────────────────────

model WorkItem {
  id          String         @id @default(cuid())
  companyId   String
  title       String
  description String
  type        WorkItemType   @default(OPPORTUNITY)
  status      WorkItemStatus @default(PENDING_APPROVAL)
  priority    Priority       @default(MEDIUM)
  urgency     Urgency        @default(MEDIUM)

  // Scores (0–100 each)
  generalScore       Int?
  riskScore          Int?
  businessValueScore Int?
  feasibilityScore   Int?
  strategicScore     Int?
  competitiveScore   Int?
  demandScore        Int?
  urgencyScore       Int?

  // Computed values
  recommendation  Recommendation?
  businessValue   Float?           // estimated ARR impact
  devTimeHours    Int?
  customerDemand  Int?             // total mentions
  priorityDelta   Int?             // change vs last scoring

  // AI metadata
  aiConfidence    Int?             // 0–100
  aiReasoning     String?
  lastScoredAt    DateTime?

  // Human actions
  approvedBy    String?
  approvedAt    DateTime?
  dismissedAt   DateTime?
  dismissReason String?

  // Goal Vector
  goalVector    Json?    // structured output for coding agents

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  company  Company         @relation(fields: [companyId], references: [id])
  signals  WorkItemSignal[]

  isSeed Boolean @default(false)

  @@index([companyId, status])
  @@index([companyId, generalScore])
}

enum WorkItemType {
  OPPORTUNITY   // new feature or improvement
  BUG           // something broken
  INVESTIGATION // needs more research before deciding
  TASK          // clear action, low ambiguity
  CHURN_RISK    // customer at risk
}

enum WorkItemStatus {
  PENDING_APPROVAL    // waiting in inbox
  APPROVED            // human approved, ready for execution
  DISMISSED           // human dismissed
  EXECUTING           // agent working on it
  DONE                // completed
  ARCHIVED            // seed data or obsolete
}

enum Priority {
  CRITICAL
  HIGH
  MEDIUM
  LOW
}

enum Urgency {
  CRITICAL
  HIGH
  MEDIUM
  LOW
}

enum Recommendation {
  BUILD
  RESEARCH
  DELAY
  REJECT
}

// ─── WorkItemSignal (junction) ─────────────────────────

model WorkItemSignal {
  workItemId String
  signalId   String
  addedAt    DateTime @default(now())

  workItem WorkItem @relation(fields: [workItemId], references: [id])
  signal   Signal   @relation(fields: [signalId], references: [id])

  @@id([workItemId, signalId])
}

// ─── Decision ─────────────────────────────────────────

model Decision {
  id         String   @id @default(cuid())
  companyId  String
  workItemId String?
  summary    String
  outcome    String   // what was decided
  reasoning  String?  // why
  decidedBy  String?  // "human" or "ai"
  decidedAt  DateTime @default(now())

  company Company @relation(fields: [companyId], references: [id])

  @@index([companyId])
}

// ─── Survey ───────────────────────────────────────────

model Survey {
  id         String       @id @default(cuid())
  companyId  String
  signalId   String
  customerId String?      // CRM customer ID
  questions  Json         // array of {id, question, type}
  responses  Json?        // array of {questionId, answer}
  status     SurveyStatus @default(DRAFT)
  sentAt     DateTime?
  respondedAt DateTime?
  createdAt  DateTime     @default(now())

  @@index([companyId, status])
}

enum SurveyStatus {
  DRAFT           // generated, not sent yet
  PENDING_APPROVAL // waiting for human to approve send
  SENT
  RESPONDED
  EXPIRED
}

// ─── Customer ─────────────────────────────────────────

model Customer {
  id           String   @id @default(cuid())
  companyId    String
  externalId   String?  // CRM ID (HubSpot contact ID, etc.)
  email        String?
  name         String?
  arr          Float?   // annual recurring revenue
  plan         String?
  segment      String?
  healthScore  Int?     // 0–100
  churnRisk    Int?     // 0–100
  properties   Json?    // flexible — any CRM fields
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  @@unique([companyId, externalId])
  @@index([companyId, arr])
}
```

---

## AI layer

### Signal extraction (Claude prompt pattern)

```typescript
// lib/ai/signal-extract.ts

const SIGNAL_EXTRACTION_PROMPT = `
You are analyzing product analytics data to extract meaningful product signals.

Company context:
{company_context}

Raw data from {source}:
{raw_data}

Extract all meaningful signals. For each signal:
1. Classify the type (funnel_drop, retention_drop, feature_unused, error_spike, etc.)
2. Describe what's happening in plain language
3. Assess severity (critical/high/medium/low)
4. Estimate users affected and ARR at risk if known
5. State your confidence (0-100)

Return as JSON array. Only include real signals — not statistical noise.
Threshold: only flag if the pattern is meaningful enough to warrant founder attention.
`

export async function extractSignals(
  source: string,
  rawData: unknown,
  companyContext: CompanyContext
): Promise<ExtractedSignal[]> {
  const response = await claude.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 2000,
    tools: [signalExtractionTool],  // structured output
    messages: [{
      role: 'user',
      content: buildPrompt(SIGNAL_EXTRACTION_PROMPT, { source, rawData, companyContext })
    }]
  })
  return parseToolUseResponse(response)
}
```

### Opportunity scoring (8 dimensions for Stage 1)

```typescript
const SCORING_DIMENSIONS = {
  customer_demand:     { weight: 0.25, description: 'Mention volume × customer ARR' },
  business_value:      { weight: 0.20, description: 'Estimated ARR impact' },
  strategic_alignment: { weight: 0.20, description: 'Fit with OKRs and bets' },
  feasibility:         { weight: 0.15, description: 'Inverse of difficulty × dev time' },
  urgency:             { weight: 0.10, description: 'Time-sensitivity of signals' },
  competitive:         { weight: 0.05, description: 'Differentiation potential' },
  confidence:          { weight: 0.05, description: 'Signal validation strength' },
  risk:                { weight: -0.00, description: 'Risk score (separate, not in general)' },
}

// general_score = weighted average of first 7
// risk_score = separate computation, shown independently
```

### Goal Vector generation

Goal Vectors are the PM-side equivalent of Spec-Driven Development (SDD). They are structured to be directly compatible with GitHub's Spec Kit format and the emerging `/specify → /plan → /tasks` workflow. A founder should be able to paste a Goal Vector directly into Claude Code, Cursor, or any coding agent and have it work.

```typescript
// lib/ai/goal-vector.ts

interface GoalVector {
  // ── HEADER ──────────────────────────────────────────────
  id: string               // "gv_onboarding_wizard_001"
  title: string            // "Guided onboarding wizard"
  evidenceScore: number    // 0-100 — how validated this signal is
  createdAt: string

  // ── CONSTITUTION (maps to constitution.md in SDD) ───────
  // Non-negotiable principles the agent must follow
  constitution: {
    mustNot: string[]      // "Never change the auth flow"
    stack: string[]        // "Next.js 15, TypeScript strict, Tailwind v4"
    designSystem: string   // "shadcn/ui — see design-brief.md"
    testingApproach: string // "Vitest for unit, Playwright for e2e"
  }

  // ── SPECIFY (maps to /specify in SDD) ───────────────────
  // The WHAT and WHY — grounded in signal evidence
  specify: {
    objective: string      // "Reduce onboarding drop-off at model selection by 40%"
    problemStatement: string // plain language explanation
    whyNow: string         // urgency from signals
    evidence: {
      signals: SignalRef[] // links to source signals
      arrAtRisk: number    // validated ARR impact
      usersAffected: number
      confirmationMethod: string // "survey confirmed" | "interview" | "passive"
    }
    outOfScope: string[]   // explicit boundaries
  }

  // ── PLAN (maps to /plan in SDD) ──────────────────────────
  // The HOW — technical approach
  plan: {
    approach: string       // 2-3 sentence technical approach
    touchpoints: string[]  // files/components affected
    dataModelChanges?: string // schema changes if any
    apiChanges?: string    // new or modified endpoints
    estimatedEffort: {
      frontend: number     // hours
      backend: number
      qa: number
      total: number
    }
    risks: string[]        // known technical risks
  }

  // ── TASKS (maps to /tasks in SDD) ────────────────────────
  // Broken into implementable chunks for coding agents
  tasks: {
    id: string
    title: string
    description: string
    acceptanceCriteria: string[]
    order: number
    dependsOn?: string[]   // task IDs
  }[]

  // ── SUCCESS METRICS ──────────────────────────────────────
  successMetrics: {
    primary: Metric        // the number that matters most
    secondary: Metric[]    // supporting signals
    guardrail: Metric[]    // things that must NOT get worse
  }

  // ── DO NOT ───────────────────────────────────────────────
  doNot: string[]          // explicit agent prohibitions
}
```

**Output format for coding agents:**

When exported, Goal Vectors are rendered as a markdown document the agent can ingest:

```markdown
# Goal Vector: [title]
**Evidence Score:** 87/100 | **ARR at Risk:** $1,800 | **Effort:** ~32h

## Constitution (Non-Negotiable)
- Stack: Next.js 15, TypeScript strict, Tailwind v4, shadcn/ui
- Never modify: auth flow, existing API contracts, database schema outside this scope
- Testing: Vitest for unit, Playwright for e2e
- Design: Follow design-brief.md exactly

## Specify (What & Why)
**Objective:** Reduce onboarding drop-off at model selection by 40%

**Problem:** 58% of new users never complete their first council. PostHog shows
the drop happens at step 3 (model selection). Survey confirmed by 2 of 3 
customers contacted — they didn't understand which models to pick.

**Why now:** 31 users affected in last 30 days. Estimated $1,800 ARR at risk.

**Out of scope:** Payment flow, email notifications, mobile layout

## Plan (How)
Build a 3-step guided wizard that replaces the model selection screen for
first-time users. Wizard asks 2 questions about use case, then auto-selects
a model combination with explanation. Existing model selector unchanged for
returning users.

Files affected: /components/council/ModelSelector.tsx, 
/app/council/new/page.tsx, /lib/models/recommended.ts (new)

Estimated: 20h frontend, 8h backend, 4h QA = 32h total

## Tasks
1. Create RecommendedModels API endpoint
   - [ ] Returns model combination based on use_case and experience params
   - [ ] Falls back to defaults if params missing
   - [ ] Unit tested

2. Build OnboardingWizard component
   - [ ] 3 screens: welcome, use case question, experience question
   - [ ] Auto-selects models on completion
   - [ ] Shows "why these models" explanation
   - [ ] Skip option available for returning users

3. Gate wizard behind first_council flag
   - [ ] Check user.councils_count === 0
   - [ ] Set flag after first completion
   - [ ] Flag stored in user preferences

## Success Metrics
- Primary: Funnel step 3 conversion rate (target: >60%, current: 42%)
- Secondary: First council completion rate (target: >50%)
- Guardrail: Returning user model selection time must not increase

## Do Not
- Do not remove the existing model selector (returning users need it)
- Do not add more than 3 wizard steps
- Do not change the council API contract
```
```

---

## PostHog integration (Stage 1)

```typescript
// lib/integrations/posthog.ts

export class PostHogClient {
  private baseUrl: string
  private apiKey: string
  private projectId: string

  constructor(credentials: PostHogCredentials) {
    this.baseUrl = credentials.host || 'https://us.posthog.com'
    this.apiKey = credentials.apiKey
    this.projectId = credentials.projectId
  }

  private async fetch<T>(path: string, options?: RequestInit): Promise<T> {
    const res = await fetch(`${this.baseUrl}${path}`, {
      ...options,
      headers: {
        'Authorization': `Bearer ${this.apiKey}`,
        'Content-Type': 'application/json',
        ...options?.headers,
      }
    })
    if (!res.ok) throw new PostHogError(res.status, await res.text())
    return res.json()
  }

  // Funnel analysis — primary signal source
  async getFunnelInsight(events: string[]): Promise<FunnelResult> {
    return this.fetch(`/api/projects/${this.projectId}/insights/funnel/`, {
      method: 'POST',
      body: JSON.stringify({
        insight: 'FUNNELS',
        events: events.map((id, order) => ({ id, order })),
        date_from: '-30d',
        funnel_window_days: 14
      })
    })
  }

  // Retention cohorts
  async getRetention(): Promise<RetentionResult> {
    return this.fetch(`/api/projects/${this.projectId}/insights/retention/`, {
      method: 'GET'
      // default params: last 8 weeks, weekly cohorts
    })
  }

  // Session recordings with rage clicks
  async getRageClickRecordings(): Promise<RecordingResult> {
    return this.fetch(
      `/api/projects/${this.projectId}/session_recordings/?` +
      new URLSearchParams({ limit: '50', order: '-rage_click_count' })
    )
  }

  // HogQL query — flexible signal extraction
  async query(sql: string): Promise<QueryResult> {
    return this.fetch(`/api/projects/${this.projectId}/query/`, {
      method: 'POST',
      body: JSON.stringify({
        query: { kind: 'HogQLQuery', query: sql }
      })
    })
  }

  // Test connection
  async validate(): Promise<{ valid: boolean; projectName?: string }> {
    try {
      const project = await this.fetch<{ name: string }>(
        `/api/projects/${this.projectId}/`
      )
      return { valid: true, projectName: project.name }
    } catch {
      return { valid: false }
    }
  }
}
```

---

## Polling job (Stage 1)

```typescript
// lib/jobs/poll-posthog.ts

export async function pollPostHog(integration: Integration): Promise<void> {
  const client = new PostHogClient(decrypt(integration.credentials))
  const company = await getCompany(integration.companyId)
  const signals: NewSignal[] = []

  try {
    // 1. Funnel analysis
    const funnels = await client.getFunnelInsight(company.productConfig?.keyFunnelEvents)
    signals.push(...extractFunnelSignals(funnels, integration.id))

    // 2. Retention
    const retention = await client.getRetention()
    signals.push(...extractRetentionSignals(retention, integration.id))

    // 3. Rage clicks
    const recordings = await client.getRageClickRecordings()
    signals.push(...extractRageClickSignals(recordings, integration.id))

    // 4. Error events (HogQL)
    const errors = await client.query(`
      SELECT event, count() as cnt, max(timestamp) as latest
      FROM events
      WHERE event LIKE '%error%' OR event LIKE '%exception%'
      AND timestamp > now() - interval 7 day
      GROUP BY event
      ORDER BY cnt DESC
      LIMIT 10
    `)
    signals.push(...extractErrorSignals(errors, integration.id))

    // 5. Process all signals
    for (const signal of signals) {
      await processSignal(signal, company)
    }

    // Update sync timestamp
    await updateIntegration(integration.id, { lastSyncedAt: new Date() })

  } catch (error) {
    await updateIntegration(integration.id, {
      status: 'ERROR',
      errorMessage: error.message
    })
  }
}

async function processSignal(signal: NewSignal, company: Company): Promise<void> {
  // 1. Check for duplicate (same type + source in last 7 days)
  const existing = await findSimilarSignal(signal, company.id, 7)
  if (existing) {
    await bumpSignalFrequency(existing.id)
    return
  }

  // 2. Attribute to customers if possible
  const customerIds = await attributeToCustomers(signal, company.id)
  const arrAtRisk = await computeArrAtRisk(customerIds)

  // 3. Save signal
  const saved = await createSignal({
    ...signal,
    companyId: company.id,
    customerIds,
    arrAtRisk
  })

  // 4. Score and generate work item
  const score = await scoreSignal(saved, company)
  if (score.generalScore >= 40) {  // threshold to create work item
    await createWorkItem(saved, score, company)
  }
}
```

---

## Environment variables

```bash
# .env.local

# Database
DATABASE_URL="postgresql://..."

# Anthropic
ANTHROPIC_API_KEY="sk-ant-..."

# Encryption (for storing integration credentials)
ENCRYPTION_KEY="32-char-random-string"

# App
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Stage 1: PostHog (stored per-company in DB, not env)
# Stage 2: Resend for surveys
RESEND_API_KEY="re_..."
```

---

## Seed data → real data migration

When PostHog is connected:

```typescript
// lib/seed/loader.ts

export async function activateSeedData(companyId: string): Promise<void> {
  // Load all seed JSON files
  const company = await loadJSON('seed/company.json')
  const signals = await loadJSON('seed/signals.json')
  const opportunities = await loadJSON('seed/opportunities.json')
  const activity = await loadJSON('seed/activity.json')

  // Insert with isSeed: true flag
  await prisma.company.create({ data: { ...company, id: companyId, isSeed: true } })
  await prisma.signal.createMany({ data: signals.map(s => ({ ...s, companyId, isSeed: true })) })
  await prisma.workItem.createMany({ data: opportunities.map(o => ({ ...o, companyId, isSeed: true })) })
}

export async function archiveSeedData(companyId: string): Promise<void> {
  // Hide seed data when real data arrives — don't delete
  await prisma.workItem.updateMany({
    where: { companyId, isSeed: true },
    data: { status: 'ARCHIVED' }
  })
  await prisma.signal.updateMany({
    where: { companyId, isSeed: true },
    data: { status: 'IGNORED' }
  })
}
```

---

## API routes (Stage 0–1)

```
GET  /api/opportunities          List work items (paginated, filtered)
GET  /api/opportunities/:id      Get single work item with full detail
POST /api/opportunities/:id/approve   Approve a work item
POST /api/opportunities/:id/dismiss   Dismiss with optional reason

GET  /api/signals                List signals
GET  /api/feed                   Activity feed items (inbox + log)

POST /api/integrations/posthog   Connect PostHog (validate + save)
POST /api/integrations/posthog/poll   Trigger manual poll
GET  /api/integrations           List connected integrations

GET  /api/company                Get company context
PUT  /api/company                Update company context

POST /api/goal-vector/:workItemId  Generate Goal Vector for approved item
```

---

## Performance targets

- Initial page load: < 2 seconds
- Poll job completion: < 30 seconds for PostHog
- Signal → work item creation: < 5 seconds
- Opportunity scoring: < 3 seconds per item
- Activity feed update: real-time via polling (5 second interval)

---

## Security considerations

- Integration credentials encrypted at rest (AES-256) before storing in DB
- API keys never exposed in frontend code or URLs
- All AI prompts inject company context — never raw API responses from other companies
- Rate limiting on all API routes (100 req/min per IP)
- Survey sending always requires human approval in Stage 1-2
