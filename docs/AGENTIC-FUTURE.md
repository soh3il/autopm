# The Agentic Future — Research Brief
**Research date:** March 2026  
**Purpose:** Understand what "building for agents" actually means, and what it changes in our plan  
**Conclusion up front:** This is bigger than we framed it. We're not just building a tool that *produces* work for agents. We're building infrastructure that agents will *query*, *consume*, and *collaborate with*. The product is not a dashboard with an API. It's a node in the emerging agent internet.

---

## 1. The Protocol Stack Is Now Settled

This is the most important research finding. The agent communication infrastructure is no longer theoretical — it's standardized and in production.

**MCP (Model Context Protocol)** — Anthropic → donated to Linux Foundation (AAIF) December 2025  
- 97 million monthly SDK downloads by February 2026  
- Adopted by every major AI provider: Anthropic, OpenAI, Google, Microsoft, Amazon  
- Purpose: **agent ↔ tools and data** (vertical layer)  
- Think of it as: USB for agents — how an agent plugs into external capabilities

**A2A (Agent2Agent Protocol)** — Google → also donated to AAIF  
- 50+ launch partners: Salesforce, Atlassian, SAP, PayPal, Workday, plus Accenture, McKinsey, Deloitte  
- Purpose: **agent ↔ agent** (horizontal layer)  
- Think of it as: HTTP for agents — how agents discover and talk to each other

**The architecture is now clean:**
```
Agent
  │
  ├── MCP → tools, data, APIs (our product exposes itself here)
  │
  └── A2A → other agents (orchestrators call us, we call specialists)
```

Both protocols are now under the same foundation (AAIF), governed neutrally, with OpenAI, Google, Microsoft, and Anthropic all signed on. This almost never happens. When competing giants agree on infrastructure standards, you build on them — not around them.

**What this means for us:** Our product must be an MCP server AND have an agent card (A2A). Agents in the ecosystem need to discover us, understand our capabilities, and call us as part of their workflows — not just humans opening a browser.

---

## 2. The SaaS Model Is Being Reorganized

> *"The traditional Software-as-a-Service model might evolve as users interact with intelligent agents that seamlessly orchestrate various backend services through standardized agent interfaces, potentially reducing direct reliance on individual SaaS applications."*

This is the most profound macro-shift. SaaS products will stop being things humans click through and become services that agents call. The UI layer becomes secondary. The API layer becomes primary. The agent-card / capability-declaration layer becomes essential.

Specific evidence:
- Workday (a $60B company) bought an API integration platform specifically for AI agent strategy
- Postman completely redesigned itself for agentic consumption — APIs now need to be "discoverable by both humans and agents"
- The emerging "agentic commerce" layer (x402 by Coinbase, MPP by Stripe — launched March 18, 2026) means agents can autonomously *pay for* services. Agents will soon be purchasing API access without a human involved.

**What this means for us:** Our product has two distinct users from day one:
1. **The founder** (human) — uses the UI, approves decisions, manages the inbox
2. **Agents** (coding agents, orchestrators, other AI systems) — query our knowledge, pull Goal Vectors, check priority queues, log outcomes

We need to design for both simultaneously. The UI is the human interface. MCP is the agent interface. They expose the same underlying intelligence in different ways.

---

## 3. What Agents Actually Need (vs. What We Currently Output)

Research across agentic frameworks reveals what agents need to function reliably:

### What breaks agents in production (ranked by failure frequency):
1. **State persistence** — when an agent fails mid-task, does it resume or restart? No checkpointing = hours of work lost on a single timeout
2. **Scope creep** — agents with too many tools do the wrong thing; tool boundaries must be defined in code, not prompts
3. **Context passing** — when one agent hands work to another, incomplete context causes chain failures
4. **Unhandled retries** — external APIs fail; without retry/backoff, agents crash or get blocked

### What agents need from a system like ours:
- **Structured, typed outputs** — not prose, not markdown blobs. JSON with explicit schemas that agents can parse reliably
- **Semantic context** — not just data, but *why it matters*. An agent calling our API should understand not just "this funnel dropped 20%" but "this matters because it's blocking $1.8K ARR"
- **Capability discovery** — an agent card at `/.well-known/agent-card.json` that describes what we can do, so orchestrator agents can discover us and delegate
- **Task lifecycle management** — explicit states (pending, in_progress, completed, failed) so agents know whether to wait, retry, or escalate
- **Audit trail** — every action logged with intent, context, and outcome. Not optional in production
- **Human escalation protocol** — when an agent hits a decision that requires human judgment, there must be a standardized way to pause and request approval

### What our Goal Vectors currently are vs. what they need to become:
**Current:** A well-structured markdown document for humans to read and copy-paste  
**Needed:** A machine-consumable JSON object an agent can programmatically parse, validate, and execute

The Goal Vector needs a JSON schema that any agent (Claude Code, Cursor, Devin, custom agents) can ingest without manual interpretation.

---

## 4. The Two-Sided Product Redefinition

This research forces a reframe. We are not building:
- ~~A dashboard with an API~~
- ~~A PM tool that outputs docs~~
- ~~A signal aggregator with a pretty UI~~

We are building:

**A product intelligence service** that is simultaneously:
- A **human interface** (activity feed, inbox, opportunities table, approval flow)
- An **MCP server** (agents can query signals, pull Goal Vectors, check priority queues, log completions)
- An **A2A participant** (other agent systems can delegate product decisions to us and receive structured responses)

This isn't a feature addition. It's a fundamental architectural decision that affects everything:

| Concern | Human-first design | Agent-first design |
|---------|-------------------|-------------------|
| Output format | Readable markdown | Typed JSON with schemas |
| Discovery | URL in browser | Agent card at well-known URL |
| Auth | Session cookies | API keys + scoped tokens |
| Errors | User-friendly messages | Structured error objects |
| State | Page state | Persistent task lifecycle |
| Pricing | Per seat | Per execution / per query |

---

## 5. The Agent Card — What We Need to Publish

Every A2A-compatible system publishes an agent card at `/.well-known/agent-card.json`. This is how orchestrator agents discover our capabilities and decide to call us.

```json
{
  "name": "Nervous System",
  "description": "Product intelligence service. Watches your product signals, validates them against customer data, and produces prioritized work items ready for agent execution.",
  "url": "https://app.nervoussystem.ai",
  "version": "1.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": true,
    "stateTransitionHistory": true
  },
  "skills": [
    {
      "id": "get_priority_queue",
      "name": "Get Priority Work Queue",
      "description": "Returns the current priority-ordered list of approved work items ready for agent execution",
      "inputModes": ["text"],
      "outputModes": ["application/json"]
    },
    {
      "id": "get_goal_vector",
      "name": "Get Goal Vector",
      "description": "Returns a fully structured Goal Vector for a specific work item, including objective, constraints, tasks, and success metrics",
      "inputModes": ["text"],
      "outputModes": ["application/json"]
    },
    {
      "id": "log_outcome",
      "name": "Log Task Outcome",
      "description": "Records the result of an agent completing a work item, feeding back into signal scoring",
      "inputModes": ["application/json"],
      "outputModes": ["application/json"]
    },
    {
      "id": "query_signals",
      "name": "Query Product Signals",
      "description": "Returns current active signals, filterable by type, severity, and source",
      "inputModes": ["text"],
      "outputModes": ["application/json"]
    },
    {
      "id": "request_human_approval",
      "name": "Request Human Approval",
      "description": "Routes a decision to the human inbox when an agent requires approval before proceeding",
      "inputModes": ["application/json"],
      "outputModes": ["application/json"]
    }
  ],
  "authentication": {
    "schemes": ["bearer"]
  }
}
```

---

## 6. The MCP Server We Need to Expose

The nervous system exposes itself via MCP so that Claude Code, Cursor, and other coding agents can query it directly while working. This is the integration that makes the developer terminal PM layer real.

```typescript
// The MCP tools our server exposes

tools: [
  {
    name: "get_priority_queue",
    description: "Get the current priority-ordered work queue. Returns approved work items ready for execution, sorted by Evidence Score × urgency.",
    inputSchema: {
      type: "object",
      properties: {
        limit: { type: "number", default: 10 },
        type: { type: "string", enum: ["opportunity", "bug", "task", "investigation"] }
      }
    }
  },
  {
    name: "get_goal_vector",
    description: "Get the complete Goal Vector for a work item. Returns all context an agent needs to execute: objective, constraints, constitution, tasks, success metrics.",
    inputSchema: {
      type: "object",
      properties: {
        work_item_id: { type: "string", required: true }
      }
    }
  },
  {
    name: "log_execution_start",
    description: "Notify the system that an agent has started working on a work item. Updates status to 'executing'.",
    inputSchema: {
      type: "object",
      properties: {
        work_item_id: { type: "string", required: true },
        agent_id: { type: "string" },
        session_context: { type: "string" }
      }
    }
  },
  {
    name: "log_execution_complete",
    description: "Log the outcome of a completed work item. Feeds back into signal scoring and opportunity tracking.",
    inputSchema: {
      type: "object",
      properties: {
        work_item_id: { type: "string", required: true },
        outcome: { type: "string", enum: ["completed", "partial", "failed", "blocked"] },
        summary: { type: "string" },
        metrics_delta: { type: "object" }
      }
    }
  },
  {
    name: "request_approval",
    description: "Route a decision to the human inbox for approval. Use when an agent encounters ambiguity, risk, or scope beyond the Goal Vector.",
    inputSchema: {
      type: "object",
      properties: {
        work_item_id: { type: "string", required: true },
        decision_required: { type: "string" },
        context: { type: "string" },
        options: { type: "array", items: { type: "string" } },
        risk_level: { type: "string", enum: ["low", "medium", "high"] }
      }
    }
  },
  {
    name: "get_company_context",
    description: "Get the current company context including OKRs, team capacity, strategic bets, and customer segments. Use to ground agent decisions in company reality.",
    inputSchema: {
      type: "object",
      properties: {
        sections: { 
          type: "array", 
          items: { type: "string", enum: ["okrs", "team", "customers", "strategy", "constraints"] }
        }
      }
    }
  }
]
```

---

## 7. The Goal Vector — Machine-Readable Format

The Goal Vector must be JSON-first, markdown second. Agents consume JSON. Humans read the rendered version.

```typescript
interface GoalVector {
  // ── Meta ─────────────────────────────────────────
  id: string                    // "gv_abc123"
  work_item_id: string
  schema_version: "1.0"
  created_at: string            // ISO 8601
  evidence_score: number        // 0-100
  
  // ── Constitution (non-negotiable agent constraints) ──
  constitution: {
    stack: string[]             // ["Next.js 15", "TypeScript strict", "Tailwind v4"]
    must_not: string[]          // ["modify auth", "change API contracts"]
    design_system: string       // URL or reference
    testing: string             // testing approach
    deploy_target: string       // "Vercel main branch"
  }

  // ── Specify (what + why) ─────────────────────────
  specify: {
    objective: string           // one sentence
    problem: string             // full description
    why_now: string             // urgency rationale
    evidence: {
      signals: string[]         // signal IDs
      arr_at_risk: number
      users_affected: number
      validation: "passive" | "survey_confirmed" | "interview_confirmed"
    }
    out_of_scope: string[]
  }

  // ── Plan (how) ───────────────────────────────────
  plan: {
    approach: string
    files_affected: string[]
    schema_changes: boolean
    api_changes: boolean
    effort_hours: {
      frontend: number
      backend: number
      qa: number
    }
    risks: string[]
  }

  // ── Tasks (agent execution units) ───────────────
  tasks: Array<{
    id: string
    title: string
    description: string
    acceptance_criteria: string[]
    order: number
    depends_on: string[]
    estimated_hours: number
  }>

  // ── Success ─────────────────────────────────────
  success_metrics: {
    primary: { metric: string; target: number; current: number; unit: string }
    secondary: Array<{ metric: string; target: number }>
    guardrails: Array<{ metric: string; must_not_exceed: number }>
  }

  // ── Boundaries ───────────────────────────────────
  do_not: string[]
  escalate_if: string[]         // conditions that require human approval
}
```

---

## 8. What This Changes in the Build Plan

### What gets added to the architecture:

**Stage 1 (PostHog):** Add the MCP server skeleton from day one. Even if it only exposes `get_priority_queue` and `get_goal_vector`, the infrastructure is there. Agents can connect immediately.

**Stage 2 (Active signals):** Add `log_execution_start`, `log_execution_complete`. The agent session tracking becomes real.

**Stage 3 (Multi-source):** Add `request_approval` to the MCP server. Agents working autonomously can now escalate to the human inbox through a structured protocol, not just via the UI.

**Stage 4 (Agent execution):** Publish the agent card at `/.well-known/agent-card.json`. The nervous system is now discoverable by A2A orchestrators. Publish the MCP server URL in the settings. Tell users: "Add this URL to your Claude Code, Cursor, or any MCP-compatible agent."

### What changes in how we talk about the product:

**Before:** "A system that creates work items for agents to execute"  
**After:** "A product intelligence service that agents can query, consume, and collaborate with"

The human is the supervisor. The agents are the workers. We are the PM layer they all share.

---

## 9. The Garry Tan Signal

YC CEO Garry Tan shared his Claude Code setup publicly and called it "god mode." He's running 10 AI workers across 3 projects simultaneously.

**This is not a power user story. This is 2026 normal.**

The developer terminal PM gap we identified is already a lived reality for the most productive founders. 10 agents, no PM layer above them, no way to know what they're all doing, no priority queue they all pull from, no way to log outcomes systematically.

Our product is the PM layer above all of them. That's Stage 4 — but the demand is Stage 0 today.

---

## 10. The Pricing Model Implication

Research finding: most AI agent platforms moved from per-seat to credit-based or execution-based pricing.

> *"The pricing model shift matters: most platforms moved from per-seat to credit-based or execution-based pricing. This aligns better with bursty, unpredictable agent workloads."*

**Our pricing should have two modes:**
1. **Human subscription** — $149–349/month for the UI, the inbox, the dashboard
2. **Agent API** — per-query or per-execution pricing for MCP calls from agents

A founder pays the monthly subscription. Their 10 agents pay per API call. The more agents they run, the more value they get AND the more they pay. This is the right alignment.

At scale, agent API revenue could exceed subscription revenue. This is a second revenue line we haven't modeled yet.

---

## 11. The "Internet of Agents" Framing

> *"We could witness the emergence of a vast ecosystem of specialized AI agents offering diverse services, which can be discovered and utilized by other agents to perform complex tasks."*

The web was built for humans to discover content. The agent internet is being built for agents to discover capabilities. Agent cards are like web pages. MCP is like HTTP. A2A is like email.

In this framing, our product is a **specialized service node** in the agent internet. When an orchestrator agent (n8n, CrewAI, custom enterprise agent) needs to know "what should we work on next?", it calls us. When a coding agent (Claude Code, Cursor) needs context before starting work, it calls us. When an agent completes a task, it calls us to log the outcome.

We are not just a tool. We are a node. The distinction matters enormously for architecture, pricing, and moat.

---

## Summary: What Changes in Our Plan

| Area | Before this research | After |
|------|---------------------|-------|
| Primary user | Human founder | Human founder + agents |
| Output format | Markdown Goal Vector | JSON Goal Vector + rendered markdown |
| Integration method | REST API | MCP server (primary) + REST (secondary) |
| Discovery | Marketing site | Agent card at `/.well-known/agent-card.json` |
| Stage 0 scope | UI prototype only | UI + MCP server skeleton |
| Stage 4 | "agent execution layer" | Full A2A participant with agent card |
| Pricing | Monthly subscription | Subscription + per-execution agent API |
| Competitive moat | Signal correlation + active surveys | All of the above + network effects from being in the agent graph |
| Product category | PM tool | Product intelligence service node |

The vision is right. The architecture needs to be agent-native from day one, not retrofitted later. An MCP server is not hard to add to a Next.js app. An agent card is a JSON file. The work is small. The strategic position it creates is large.
