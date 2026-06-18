# Axiom Runtime — LLM-Powered Backend Orchestration Framework

> **Architecture Document v1.0**
>
> A framework that lets backend teams expose their services to natural language, without rebuilding the wheel. Built on top of Mastra.

---

## Table of Contents

1. [Philosophy & Design Goals](#philosophy--design-goals)
2. [Mastra Integration Map](#mastra-integration-map)
3. [Architecture Overview](#architecture-overview)
4. [Core Primitives](#core-primitives)
5. [Execution Flow](#execution-flow)
6. [Protocol Integration](#protocol-integration)
7. [Streaming & Observability](#streaming--observability)
8. [Memory Strategy](#memory-strategy)
9. [Verification & Quality](#verification--quality)
10. [Roadmap](#roadmap)

---

## Philosophy & Design Goals

**The Goal:** Let end-users talk to backend systems in natural language. The developer registers their backend services once. The framework handles the orchestration, disambiguation, and optimization.

**Design Principles:**
1. **Mastra-first.** We build on top of Mastra, not around it. We use its agents, workflows, memory, streaming, observability, scorers, and supervisor pattern as-is.
2. **Developer explains, framework orchestrates.** The developer provides skills, tools, and schema discovery endpoints. The framework handles the LLM loop, lookups, and model allocation.
3. **Human-in-the-loop is a feature, not a bug.** When the system is uncertain, it asks. It learns from the answer.
4. **Never dump raw data to an LLM.** Fetcher → Aggregator → Analyzer is the mandatory data pipeline.
5. **Schema is discoverable, not static.** Admin-configured fields are resolved at runtime via developer-provided schema endpoints.
6. **User-created subagents are first-class.** Users can define custom subagents with their own tools, models, and goals.
7. **Verification is not optional.** Every agent and workflow step has scorers for quality assurance.

---

## Mastra Integration Map

### What Mastra Provides (We Use Directly)

| Mastra Feature | What It Does | How We Use It |
|---|---|---|
| **Agent** | LLM loop with tool calling, streaming, `.generate()`, `.stream()` | The Supervisor is a Mastra Agent. Sub-agents are Mastra Agents. User-created subagents are Mastra Agents. |
| **Supervisor Pattern** | `agents` property on Agent. Mastra auto-converts subagents to tools named `agent-<key>`. Uses subagent `description` to decide delegation. | Our framework is built around this. Supervisor delegates to backend subagents based on their descriptions. |
| **Delegation Hooks** | `onDelegationStart`, `onDelegationComplete`, `messageFilter`, `onIterationComplete` | We use these for: model allocation, context injection, error handling, iteration limits. |
| **Workflow** | Graph execution: `.then()`, `.branch()`, `.parallel()`, `.foreach()`, `.loop()`, `.suspend()`, `.resume()` | Compound execution paths, background tasks, human-in-the-loop gates. |
| **Scorers** | `scorers` property on agents and workflow steps. Built-in + custom. LLM-as-a-judge + code-based. | Every subagent has scorers for quality. Task completion scorers prevent premature finishing. |
| **Suspend/Resume** | Pause execution for human input, resume later | Lookup human-in-the-loop uses this. Approval gates use this. |
| **Memory** | Threaded conversations, working memory, semantic recall, observational memory | Hermes preferences, conversation history, schema caching, user aliases. |
| **Streaming** | `.stream()` for tokens, tool calls, and state events | Every execution streams progress back to the caller. |
| **Observability** | OpenTelemetry traces, evals, token usage tracking | Every supervisor decision, tool call, and lookup is traced. |
| **MCP** | Model Context Protocol for tool interoperability | Skills can expose themselves as MCP servers. |
| **Dynamic Configuration** | Swap instructions or models based on request context | Model tier allocation per subagent call. |
| **Guardrails** | Input/output validation, safety checks | Prevent destructive actions, validate mutations. |
| **Processors** | Intercept or transform messages before/after generation | Schema injection, preference augmentation, audit logging. |

### What Mastra Does NOT Provide (We Add)

| Gap | What We Add | Why It Matters |
|---|---|---|
| **Backend-native subagent roles** | `fetcher`, `aggregator`, `analyzer`, `mutator`, `validator`, `discoverer` | Mastra's agents are general-purpose. We add data-oriented roles with predefined scorers. |
| **Lookup primitive** | `createLookup()` with search, presentation, Hermes integration | Mastra has suspend/resume. We add the disambiguation UX layer with preference learning. |
| **Schema discovery** | `describeSchema()` / `searchSchema()` recovery protocol | Mastra assumes static schemas. We add dynamic field discovery for admin-configured backends. |
| **Model tier allocation** | `modelTiers` with dynamic per-subagent selection | Mastra has model routing. We add intelligent tier selection based on subagent role and Hermes learning. |
| **Hermes layer** | Preference learning from execution traces | Mastra has memory. We add structured preference learning for lookup optimization. |
| **Data volume guardrails** | Auto-aggregation threshold enforcement | Not a Mastra primitive. Critical for backend safety. |
| **Tool-to-subagent assignment** | Rules for which tools go to which subagents | Mastra subagents have their own tools. We add the framework logic for assigning developer tools to the right subagent role. |

---

## Architecture Overview

```
USER INTERFACE (Chat, Slack, API, WebSocket)
    |
    v
SUPERVISOR AGENT (Mastra Agent)
    - System prompt: generated dynamically from cached + discovered schema
    - agents: { fetcher, aggregator, analyzer, mutator, validator, discoverer, ...userSubagents }
    - Mastra auto-converts subagents to tools: agent-fetcher, agent-aggregator, etc.
    - Supervisor uses subagent descriptions to decide delegation
    - Delegation hooks: onDelegationStart (model allocation), onDelegationComplete (error handling)
    - Scorers: task-completion, plan-quality, cost-efficiency
    - Tool calling loop with streaming
    |
    v
SUB-AGENT LAYER (Mastra Agents with specific roles + user-created subagents)
    |
    ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ fetcher  │  │aggregator│  │ analyzer │  │  mutator │  │ validator│
    │          │  │          │  │          │  │          │  │          │
    │ API/DB   │  │ SQL/Code │  │ LLM      │  │ Create   │  │ Rules    │
    │ calls    │  │ reduce   │  │ reason   │  │ Update   │  │ Check    │
    │          │  │          │  │          │  │ Delete   │  │          │
    └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘
    ┌──────────┐  ┌──────────────────────────────────────┐
    │ discoverer│  │ User-Created Subagents (custom)    │
    │ Schema   │  │ - Developer can register custom    │
    │ Search   │  │   subagents with their own tools   │
    │          │  │ - User can create subagents at     │
    │          │  │   runtime with specific goals      │
    └──────────┘  └──────────────────────────────────────┘
    |
    v
LOOKUP PRIMITIVE (Framework-managed, not a tool)
    - Search backend for ambiguous references
    - Present results to user (or Hermes pre-select)
    - Uses Mastra suspend/resume for human-in-the-loop
    - Auto-generates lookup tools from skill metadata
    |
    v
SCHEMA DISCOVERY LAYER (Four-tier cache)
    L1: Hermes Cache (learned mappings, persistent)
    L2: Conversation Cache (schema discovered this session)
    L3: Static Schema (developer registration, core fields)
    L4: Runtime Schema (developer's backend: /schema/search)
    |
    Recovery Protocol:
    If LLM uses unknown field -> backend returns error -> schema search ->
    discover field -> inject into LLM context -> LLM re-plans -> execute
    |
    v
HERMES (Preference Learning Engine)
    - Stores: user preferences, aliases, model allocation patterns
    - Learns from: explicit selections, implicit acceptances, corrections
    - Scope: per-user, per-tenant, per-context
    - Uses Mastra Memory (resource-scoped working memory) for persistence
    |
    v
MODEL TIER ALLOCATION (Dynamic per subagent call)
    - Developer configures: fast, balanced, powerful tiers
    - Supervisor decides tier per subagent via onDelegationStart
    - Hermes optimizes tier selection over time
    |
    v
SKILL REGISTRY (Developer-Provided + User-Created)
    - Skills: groups of related tools (billing, support, inventory)
    - Tools: Zod-typed functions that call the backend
    - Lookups: search functions for reference resolution
    - Schema: describe/search endpoints for dynamic field discovery
    - User subagents: custom agents with their own tools, models, goals
    |
    v
DEVELOPER'S BACKEND (Service Layer)
    - Business tools: REST APIs, gRPC, database queries
    - Schema endpoints: /schema/:entity, /schema/search
    - Auth/RBAC: enforced here, framework passes context through
    - The framework is a dumb but smart caller
```

---

## Core Primitives

### 1. Skills & Tools

The developer registers their backend as a **skill** with typed tools and optional schema discovery endpoints.

```typescript
import { createSkill, createTool } from '@axiom/runtime';
import { z } from 'zod';

const billingSkill = createSkill({
  name: 'billing',
  description: 'Handles invoices, payments, and billing queries',
  domain: 'finance',
  
  tools: {
    createInvoice: createTool({
      name: 'createInvoice',
      description: 'Create a new invoice for a customer',
      inputSchema: z.object({
        customerId: z.string().describe('Customer ID (resolved via lookup)'),
        amount: z.number().positive(),
        currency: z.enum(['USD', 'EUR'])
      }),
      outputSchema: z.object({ invoiceId: z.string(), status: z.string() }),
      execute: async (input, context) => {
        return await billingApi.createInvoice(input, context.token);
      }
    }),
    
    getInvoiceStatus: createTool({
      name: 'getInvoiceStatus',
      description: 'Get payment status of an invoice',
      inputSchema: z.object({ invoiceId: z.string() }),
      outputSchema: z.object({ paid: z.boolean(), paidAt: z.date().optional() }),
      execute: async (input, context) => {
        return await billingApi.getStatus(input.invoiceId, context.token);
      }
    })
  },
  
  // Schema discovery is OPTIONAL but required for dynamic fields
  schema: {
    describe: async (context) => {
      return await billingApi.getSchema(context.token);
    },
    search: async (query, context) => {
      return await billingApi.searchSchema(query, context.token);
    }
  }
});
```

### 2. Lookup (Human-in-the-Loop Disambiguation)

The **Lookup** is a first-class framework primitive, not a regular tool. It handles reference resolution when the system is uncertain.

```typescript
import { createLookup } from '@axiom/runtime';

const customerLookup = createLookup({
  name: 'customer',
  description: 'Search for customers by name, email, or company',
  
  search: async (query, context) => {
    return await api.get(`/customers/search?q=${query}`, {
      headers: { 'tenant-id': context.tenantId }
    });
  },
  
  presentation: {
    maxResults: 5,
    fields: ['id', 'name', 'email', 'company'],
    disambiguationTemplate: 'I found {count} customers matching '{query}':'
  },
  
  humanInLoop: {
    autoSelectThreshold: 0.95,
    alwaysShowDisclaimer: true,
    useHermesPreference: true,
    disclaimerTemplate: `Based on your previous conversations, I prioritized '{selected}'.
'{other}' {count} other options are also available.`
  }
});
```

**Lookup uses Mastra's `suspend/resume` internally:** When the framework needs to ask the user, it suspends the workflow, serializes state, and resumes when the user responds.

### 3. Sub-Agent Types (Mastra Native with Added Roles)

The framework defines **backend-native sub-agents** as Mastra Agents with specific roles, scorers, and model tiers. Each subagent has its own tools assigned from the skill registry.

```typescript
// Framework defines the subagent roles
const fetcher = new Agent({
  id: 'fetcher',
  name: 'Data Fetcher',
  description: 'Retrieves data from APIs, databases, and files. Handles pagination, streaming, and auth.',
  model: 'openai/gpt-5-mini', // fast tier
  tools: { getTickets, getOrders, getCustomers }, // assigned from skills
  scorers: {
    dataCompleteness: {
      scorer: createDataCompletenessScorer(),
      sampling: { type: 'ratio', rate: 0.5 }
    }
  }
});

const aggregator = new Agent({
  id: 'aggregator',
  name: 'Data Aggregator',
  description: 'Reduces large datasets via SQL, pandas, or code execution. Never sends raw data to LLM.',
  model: 'openai/gpt-5-mini', // fast tier
  tools: { sqlAggregate, groupBy, count },
  scorers: {
    accuracy: {
      scorer: createAccuracyScorer(),
      sampling: { type: 'ratio', rate: 1 }
    }
  }
});

const analyzer = new Agent({
  id: 'analyzer',
  name: 'Data Analyzer',
  description: 'Performs LLM reasoning on clean, small, aggregated data. Identifies trends, anomalies, and insights.',
  model: 'openai/gpt-5', // balanced tier
  tools: { summarize, identifyTrends },
  scorers: {
    relevancy: {
      scorer: createAnswerRelevancyScorer({ model: 'openai/gpt-5-mini' }),
      sampling: { type: 'ratio', rate: 0.5 }
    }
  }
});

const mutator = new Agent({
  id: 'mutator',
  name: 'Data Mutator',
  description: 'Creates, updates, and deletes records. Must be preceded by validator.',
  model: 'openai/gpt-5', // balanced tier
  tools: { createInvoice, updateOrder, deleteTicket },
  guardrails: { // Mastra guardrails
    preventDestructive: true,
    requireConfirmation: true
  },
  scorers: {
    mutationCorrectness: {
      scorer: createMutationScorer(),
      sampling: { type: 'ratio', rate: 1 }
    }
  }
});

const validator = new Agent({
  id: 'validator',
  name: 'Data Validator',
  description: 'Checks business rules, constraints, and permissions before any mutation.',
  model: 'openai/gpt-5-mini', // fast tier
  tools: { checkPermissions, validateRules },
  scorers: {
    ruleCoverage: {
      scorer: createRuleCoverageScorer(),
      sampling: { type: 'ratio', rate: 1 }
    }
  }
});

const discoverer = new Agent({
  id: 'discoverer',
  name: 'Schema Discoverer',
  description: 'Searches schema, fields, and valid values for dynamic resolution.',
  model: 'openai/gpt-5-mini', // fast tier
  tools: { schemaSearch, fieldLookup },
  scorers: {
    discoveryAccuracy: {
      scorer: createDiscoveryScorer(),
      sampling: { type: 'ratio', rate: 0.5 }
    }
  }
});
```

**The Supervisor Agent registers all subagents:**

```typescript
const supervisor = new Agent({
  id: 'supervisor',
  name: 'Backend Supervisor',
  instructions: `You coordinate backend operations using specialized subagents.

Available subagents:
- fetcher: Retrieves data from APIs/databases. Use for any data retrieval.
- aggregator: Processes large datasets. Use when fetcher returns >100 rows.
- analyzer: Interprets clean, aggregated data. Use when reasoning is needed.
- validator: Checks business rules before mutations. ALWAYS use before mutator.
- mutator: Creates, updates, deletes records. NEVER use without validator first.
- discoverer: Resolves unknown fields or ambiguous references.

Delegation strategy:
1. Understand user intent
2. Identify which subagent(s) are needed
3. For data queries: fetcher -> aggregator (if needed) -> analyzer
4. For mutations: validator -> mutator
5. For unknown fields: discoverer -> fetcher
6. Always respect the data pipeline: never pass raw data >100 rows to analyzer`,
  model: 'openai/gpt-5.4', // powerful tier for planning
  
  // Subagents are registered here. Mastra auto-converts them to tools.
  agents: {
    fetcher,
    aggregator,
    analyzer,
    validator,
    mutator,
    discoverer
  },
  
  // Delegation hooks for model allocation and control
  defaultOptions: {
    maxSteps: 20,
    
    onIterationComplete: async context => {
      console.log(`Iteration ${context.iteration} complete. Finish reason: ${context.finishReason}`);
      return { continue: true };
    },
    
    delegation: {
      // Model allocation happens here
      onDelegationStart: async context => {
        const subagentId = context.primitiveId;
        const tier = getModelTier(subagentId); // fast, balanced, powerful
        console.log(`Delegating to ${subagentId} with tier ${tier}`);
        
        // Inject context for specific subagents
        if (subagentId === 'fetcher') {
          return {
            proceed: true,
            modifiedPrompt: `${context.prompt}

Use pagination if needed. Respect row limits.`
          };
        }
        
        return { proceed: true };
      },
      
      onDelegationComplete: async context => {
        console.log(`Completed: ${context.primitiveId}`);
        
        if (context.error) {
          console.error('Delegation failed:', context.error);
          context.bail();
          return {
            feedback: `Delegation to ${context.primitiveId} failed: ${context.error}. Try a different approach.`
          };
        }
      },
      
      // Limit context passed to subagents for efficiency
      messageFilter: ({ messages }) => messages.slice(-10)
    }
  },
  
  // Task completion scorer prevents premature finishing
  scorers: {
    taskComplete: {
      scorer: createTaskCompletionScorer(),
      sampling: { type: 'ratio', rate: 1 }
    }
  }
});
```

### 4. User-Created Subagents

Users can define custom subagents at runtime with their own tools, models, and goals.

```typescript
// User creates a custom subagent
const customReportAgent = new Agent({
  id: 'custom-report-agent',
  name: 'Custom Report Generator',
  description: 'Generates monthly sales reports with custom formatting and KPIs.',
  instructions: 'You are a specialized report generator. Use the provided tools to fetch sales data, calculate KPIs, and format the output as a markdown report.',
  model: 'openai/gpt-5',
  tools: { getSalesData, calculateKPIs, formatReport },
  metadata: { // Mastra metadata for filtering/discovery
    category: 'reporting',
    domain: 'sales',
    author: 'user-123'
  },
  scorers: {
    reportQuality: {
      scorer: createReportQualityScorer(),
      sampling: { type: 'ratio', rate: 1 }
    }
  }
});

// Register with the supervisor
supervisor.agents.customReportAgent = customReportAgent;
// Now supervisor can delegate to agent-custom-report-agent
```

### 5. Schema Discovery

The framework handles dynamic fields through a **four-tier cache** and a **recovery protocol**:

```
TIER 1: Hermes Cache
"custom_field_47 = Sustainability Score"
Persistent across sessions

TIER 2: Conversation Cache
Schema discovered in this conversation
Evicted when conversation ends

TIER 3: Static Schema (Developer)
Core fields registered at setup time
Never changes without code deployment

TIER 4: Runtime Schema (Backend)
Live endpoint: /schema/search
Always fresh, always authoritative
```

**Unknown Field Recovery Protocol:**

```
User: "Show tickets with sustainability score > 80"

Step 1: LLM plans with static schema
  getTickets({ sustainability_score: { gt: 80 } })

Step 2: Backend returns error
  { error: "UNKNOWN_FIELD", field: "sustainability_score" }

Step 3: Framework triggers SCHEMA RECOVERY
  a. Call schema.search("sustainability score")
  b. Backend returns: { key: "custom_field_47", label: "Sustainability Score", type: "number" }

Step 4: Framework injects discovered field into LLM context
  "Ticket entity has a dynamically discovered field: 
   custom_field_47 (Sustainability Score, number 0-100)"

Step 5: LLM re-plans with correct field name
  getTickets({ custom_field_47: { gt: 80 } })

Step 6: Success. Hermes caches the mapping.
  "sustainability score" -> "custom_field_47"
```

### 6. Hermes (Preference Learning Engine)

Hermes is an **internal optimization engine** that observes execution traces and improves the framework's behavior over time. It does not modify the developer's code.

**What Hermes Learns:**

```typescript
interface HermesPreference {
  userId: string;
  tenantId: string;
  query: string;
  normalizedQuery: string;
  context: string;
  entity: string;
  selected: string;
  selectedName: string;
  confidence: number;
  lastUsed: Date;
  correctionCount: number;
}
```

**Hermes uses Mastra Memory for persistence:**
```typescript
// Hermes stores preferences in Mastra's working memory (resource-scoped)
const preference = await mastra.memory.save({
  resource: 'user-123',
  thread: 'hermes-preferences',
  content: JSON.stringify(preferenceRecord)
});
```

### 7. Dynamic Model Allocation

The supervisor explicitly chooses the model tier for each subagent call via delegation hooks.

```typescript
const modelTiers = {
  fast: 'openai/gpt-5-mini',      // Simple tasks, lookups, fetches
  balanced: 'openai/gpt-5',       // Moderate analysis, aggregation
  powerful: 'anthropic/claude-sonnet-4' // Complex reasoning, critical decisions
};

const allocationRules = {
  fetcher: 'fast',
  aggregator: 'fast',
  analyzer: 'balanced',
  mutator: 'balanced',
  validator: 'fast',
  discoverer: 'fast'
};

function getModelTier(subagentId: string): string {
  // Hermes may override based on learned patterns
  const hermesOverride = hermes.getOptimalTier(subagentId);
  if (hermesOverride) return hermesOverride;
  return allocationRules[subagentId] || 'balanced';
}
```

---

## Execution Flow

### Complete Example: "Show me critical tickets for Acme Corp"

```
PHASE 1: INTENT CLASSIFICATION
Supervisor LLM: "fetch tickets, filter by priority, filter by customer.
Need to resolve 'Acme Corp' and 'critical'."

PHASE 2: LOOKUP RESOLUTION
lookup.customer.search("Acme Corp")
-> Returns: [Acme Corp (cus_123), Acme Inc (cus_456)]
Hermes: User has selected Acme Corp 5 times before -> pre-select
Framework: "Based on your previous conversations, I prioritized 'Acme Corp'.
I also found 'Acme Inc'. Proceeding with Acme Corp."
User: "That's fine"

PHASE 3: SCHEMA DISCOVERY (for "critical")
LLM checks static schema: no "priority" field known
-> Triggers schema.search("critical")
-> Returns: { key: "custom_field_12", label: "Priority", type: "enum",
             values: ["P0-Critical", "P1-High", "P2-Normal", "P3-Low"] }
LLM resolves: "critical" -> "P0-Critical"
Hermes caches: "critical" -> "P0-Critical" (priority field)

PHASE 4: DATA FETCHING
Subagent: fetcher (model: gpt-5-mini)
getTickets({ customerId: "cus_123", priority: "P0-Critical" })
-> Returns 50,000 raw rows (too large for LLM)
Threshold exceeded -> triggers aggregator

Subagent: aggregator (model: gpt-5-mini)
SQL: COUNT, GROUP BY month
-> Returns 12 clean rows (month, count)

PHASE 5: ANALYSIS (if needed)
Subagent: analyzer (model: gpt-5)
"12 rows, clean data. Identify trends: spike in Q4, dip in Feb."
-> Returns insight text
Scorer: relevancy scorer validates output quality

PHASE 6: RESPONSE
Supervisor combines results into natural language response
Task completion scorer verifies all requirements are met
Streaming tokens back to user throughout the process
```

---

## Protocol Integration

### MCP (Model Context Protocol)

Skills expose themselves as MCP servers. External tools (Cursor, Claude Desktop) can discover and use the backend services.

```typescript
const billingMcpServer = billingSkill.toMcpServer();
```

### A2A (Agent-to-Agent Protocol)

Remote agents are wrapped as `A2AAgent` and registered as subagents in the supervisor.

```typescript
const remoteWeatherAgent = new A2AAgent({
  url: 'https://weather.example.com/api/.well-known/weather-agent/agent-card.json',
  headers: { Authorization: `Bearer ${process.env.WEATHER_AGENT_TOKEN}` }
});

const supervisor = new Agent({
  id: 'supervisor',
  agents: { remoteWeatherAgent, fetcher, aggregator }
});
```

### ACP (Agent Communication Protocol)

As of Mastra v1.34.0, ACP agents are `SubAgent`-compatible natively.

```typescript
import { createACPTool, AcpAgent } from '@mastra/acp';

const codingAgent = new AcpAgent({
  id: 'coding-agent',
  command: 'my-acp-agent'
});

const supervisor = new Agent({
  id: 'supervisor',
  agents: { codingAgent, fetcher, analyzer }
});
```

---

## Streaming & Observability

### Streaming Strategy

Every execution supports streaming via Mastra's `.stream()`:

```typescript
const stream = await supervisor.stream({
  query: "Show me critical tickets for Acme Corp"
});

// Stream emits structured events:
// { type: "thinking", content: "I need to find tickets..." }
// { type: "lookup", content: "Searching for Acme Corp..." }
// { type: "lookup_result", content: "Found 2 customers, pre-selected Acme Corp" }
// { type: "schema_discovery", content: "Discovering priority field..." }
// { type: "delegation_start", content: "Delegating to fetcher..." }
// { type: "tool_call", content: "getTickets({ customerId: 'cus_123', priority: 'P0-Critical' })" }
// { type: "delegation_complete", content: "Fetcher returned 50,000 rows" }
// { type: "delegation_start", content: "Delegating to aggregator..." }
// { type: "aggregation", content: "50,000 rows reduced to 12 summary rows" }
// { type: "analysis", content: "Q4 spike, Feb dip detected" }
// { type: "score", content: "Task completion: 1.0" }
// { type: "response", content: "You have 47 critical tickets for Acme Corp..." }
```

### Observability

Every action is a trace span via Mastra's OpenTelemetry integration:

| Span | Attributes |
|---|---|
| `supervisor.plan` | intent, model, token usage |
| `lookup.search` | query, result_count, hermes_hit, latency |
| `schema.discover` | field, source, latency |
| `delegation.start` | subagent_id, model_tier, context_size |
| `subagent.fetcher` | tool, model_tier, row_count, latency |
| `subagent.aggregator` | input_rows, output_rows, method, latency |
| `subagent.analyzer` | model_tier, token_usage, latency |
| `score.result` | scorer_name, score, reason |
| `validation.check` | rules_checked, passed, errors |
| `mutation.execute` | tool, success, rollback_needed |

---

## Memory Strategy

The framework uses **four Mastra memory layers** simultaneously:

### 1. Conversation History (Thread-scoped)

```typescript
const response = await supervisorAgent.generate(query, {
  memory: {
    thread: 'conversation-123',
    resource: 'user-123'
  }
});
```

**What it stores:** Raw messages, tool calls, results, user corrections.
**Used for:** Multi-turn context, tracking what the user asked earlier.

### 2. Working Memory (Resource-scoped)

```typescript
const memory = new Memory({
  options: {
    workingMemory: {
      enabled: true,
      scope: 'resource',
      template: `
# User Preferences
- Name:
- Preferred Customer Aliases:
- Preferred Field Names:
- Model Tier Preferences:
      `
    }
  }
});
```

**What it stores:** Structured user preferences, learned aliases, frequently used entities.
**Used for:** Hermes preferences, cross-conversation continuity.

### 3. Observational Memory (Compression)

```typescript
const memory = new Memory({
  options: {
    observationalMemory: true
  }
});
```

**What it does:** Background agent compresses old conversations into dense observations.
**Used for:** Long-term context without context window overflow.

### 4. Schema Cache (Custom, Framework-managed)

- **Per-conversation:** Schema discovered in this session (TTL: conversation lifetime)
- **Per-tenant:** Hermes-learned mappings (TTL: 24 hours, refreshed on hit)
- **Per-system:** Static schema (TTL: infinite, refreshed on deployment)

---

## Verification & Quality

### Scorers (Mastra Native)

Every subagent has scorers for quality assurance:

```typescript
const fetcher = new Agent({
  id: 'fetcher',
  scorers: {
    dataCompleteness: {
      scorer: createDataCompletenessScorer(),
      sampling: { type: 'ratio', rate: 0.5 }
    }
  }
});
```

**Built-in scorers we use:**
- `AnswerRelevancyScorer` — Did the analyzer answer the user's question?
- `FaithfulnessScorer` — Did the analyzer stick to the facts from the data?
- `ToxicityScorer` — Is the output safe?
- `TaskCompletionScorer` — Did the supervisor finish all required steps?

**Custom scorers we add:**
- `DataCompletenessScorer` — Did the fetcher return all expected fields?
- `AggregationAccuracyScorer` — Did the aggregator compute correctly?
- `MutationCorrectnessScorer` — Did the mutator produce the expected state change?
- `RuleCoverageScorer` — Did the validator check all applicable rules?
- `DiscoveryAccuracyScorer` — Did the discoverer find the correct field?
- `CostEfficiencyScorer` — Was the model tier appropriate for the task?

### Rubric Scorer (Mastra Native)

Mastra's rubric scorer is used for complex multi-criteria evaluation:

```typescript
const rubricScorer = createRubricScorer({
  criteria: {
    accuracy: { weight: 0.4, description: 'Data is factually correct' },
    completeness: { weight: 0.3, description: 'All required fields are present' },
    clarity: { weight: 0.3, description: 'Response is easy to understand' }
  }
});
```

### Goals

Each subagent can have goals that the task completion scorer validates:

```typescript
const analyzer = new Agent({
  id: 'analyzer',
  goals: {
    mustIdentifyTrends: true,
    mustHighlightAnomalies: true,
    mustProvideActionableInsight: true
  }
});
```

### Agent Approval (Human-in-the-Loop)

For destructive operations, the framework uses Mastra's approval mechanism:

```typescript
const mutator = new Agent({
  id: 'mutator',
  approval: {
    required: true,
    message: 'This will delete 3 records. Approve?'
  }
});
```

---

## Roadmap

### Phase 1: Core Runtime (Weeks 1-4)
- [ ] `createSkill()` with tool registration + optional schema discovery hooks
- [ ] Supervisor agent with Mastra native `agents` property and delegation hooks
- [ ] Built-in subagents: `fetcher`, `aggregator`, `analyzer` with scorers
- [ ] Built-in `lookup` primitive with search, presentation, and Hermes integration
- [ ] "Unknown field" recovery protocol
- [ ] Dynamic model allocation via `onDelegationStart`
- [ ] Mastra integration (Agent, Workflow, Memory, Streaming, Scorers)

### Phase 2: Dynamic Intelligence (Weeks 5-8)
- [ ] Schema caching (conversation-level + tenant-level)
- [ ] Disambiguation protocol with Mastra suspend/resume
- [ ] Hermes preference engine (resource-scoped working memory)
- [ ] Alias and synonym learning
- [ ] Model allocation optimization from traces
- [ ] User-created subagents with custom tools, models, goals
- [ ] MCP server exposure for skills

### Phase 3: Verification & Protocols (Weeks 9-12)
- [ ] A2A integration for cross-process sub-agent delegation
- [ ] ACP integration for Linux Foundation-compatible agents
- [ ] Custom scorers for each subagent role
- [ ] Rubric scorer for complex multi-criteria evaluation
- [ ] Background task lifecycle with durable execution
- [ ] Evals integration (plan quality, cost tracking, accuracy)
- [ ] Multi-tenant workspace isolation

### Phase 4: Developer Experience (Weeks 13-14)
- [ ] CLI boilerplate: `npx create-axiom-runtime`
- [ ] Skill template with schema discovery examples
- [ ] Documentation on the backend contract
- [ ] Studio integration (visual trace viewer)

---

## The Honest Contract

**What the developer provides:**
1. Backend tools with Zod schemas (even if schema is partial, the tool must exist)
2. Schema introspection endpoints (optional but required for dynamic fields)
3. Lookup search endpoints (for reference resolution)
4. Auth context propagation (the framework passes user tokens, the backend enforces)
5. Error format that signals `UNKNOWN_FIELD` for schema recovery

**What the framework provides:**
1. Supervisor agent with native Mastra subagent delegation
2. Dynamic schema discovery and recovery
3. Lookup primitive with human-in-the-loop and Hermes learning
4. Sub-agent allocation with model tier selection via delegation hooks
5. Data volume guardrails (auto-aggregation)
6. Hermes preference learning
7. Scorers and rubric scorers for every subagent
8. User-created subagent support
9. A2A and ACP protocol integration
10. Observability and tracing

**What the framework CANNOT do:**
1. Discover a schema the backend refuses to expose
2. Handle backends with zero introspection capability
3. Replace the developer's business logic, RBAC, or validation
4. Guarantee transactional correctness across multiple tool calls
5. Handle constantly changing schemas (changes every minute break the cache)

---

*This is the architecture. The implementation is the next step.*
