# SemWeaver

**A Programmable Semantic Layer and Composable Hybrid Reasoning Engine for AI Agents**  
*Programmable Semantics for AI Agents*

> **Status: architecture proposal / planned open-source project.** This README describes intended features and proposed APIs. Code examples are **illustrative, not a released or runnable SDK**. `SemWeaver` is a working name; repository, package, and trademark availability must be checked before launch.
>
> English: [README.md](README.md) · 简体中文: [README.zh-CN.md](README.zh-CN.md)

## Why SemWeaver?

Enterprise knowledge is scattered across tables, metrics, APIs, time-series tags, documents, and human expertise. Traditional semantic layers help agents generate accurate SQL but rarely turn complex business logic into reusable programs. Classical ontologies and expert systems offer formal logic at a high knowledge-engineering cost. Fully LLM-driven reasoning is flexible but harder to reproduce, test, or audit.

**SemWeaver turns semantics into composable, executable, and verifiable assets:**

- **Dual representation: natural language + code.** Natural language remains a first-class specification used for discovery, generation, testing, validation, and explanation. Prolog and TypeScript provide executable implementations.
- **One Predicate abstraction.** A predicate can be implemented by Prolog, JS/TS FaaS, SQL/metrics, enterprise APIs, or an LLM agent.
- **Composable Prolog reasoning.** Unification, backtracking, recursion, and rule composition turn small semantic building blocks into new business logic.
- **Runtime program synthesis.** When a rule has no formal implementation, the agent may evaluate it directly or synthesize temporary Prolog from existing predicates, then persist a validated version for reuse.
- **Evidence-aware explanations.** Capture rule dependencies, data provenance, external function results, and agent-generated `reason`, with a clear distinction between formal derivation and model assessment.
- **Bring your existing data.** Keep records in PostgreSQL, DuckDB, time-series systems, and APIs; migrating everything to an RDF store is not required.

## Example: from a natural-language rule to composable code

Assume we already have two TypeScript capabilities: read a device's current temperature and fetch temperature history. A domain expert says:

> “A device is continuously overheated if every one-second reading during the last ten minutes is above 100°C. If a required reading is missing, the condition must not be classified as either normal or abnormal.”

An agent discovers existing capabilities and synthesizes a **candidate** Prolog rule:

```prolog
% temperature_history/4 returns timestamped, quality-tagged readings.
% complete_second_samples/3 validates coverage of [Start, End).
continuous_temperature_above(Device, Start, End, Threshold) :-
    temperature_history(Device, Start, End, Samples),
    complete_second_samples(Samples, Start, End),
    forall(member(sample(_, Temp, valid), Samples), Temp > Threshold).

temperature_too_high(Device, Now) :-
    Start is Now - 600,
    continuous_temperature_above(Device, Start, Now, 100).
```

The production implementation must specify interval boundaries, timestamp alignment, late data, and unknown/error behavior. This snippet demonstrates the **positive success path only**; missing samples, timeouts, and poor-quality readings must not silently become `false`.

A subsequent agent can compose another rule:

```prolog
potentially_affected_order(Order, Now) :-
    temperature_too_high(Device, Now),
    task_uses_equipment(Task, Device),
    task_belongs_to_order(Task, Order).
```

This identifies **orders potentially affected under the stated rules**, not proven delivery delays. A successful temporary query may be saved as a candidate and promoted only after validation.

## Architecture

```mermaid
flowchart TB
    U[Users / apps / monitoring events] --> A[Reasoning Agent]
    DOC[Documents / expert rules] --> C[Semantic Compiler Agent]
    C --> REG[Semantic & Predicate Registry]
    A --> FIND[Semantic search + composable discovery]
    REG <--> FIND
    FIND --> SYN[Temporary Prolog synthesis / tests]
    SYN --> R[Hybrid Reasoning Runtime]
    A --> R
    REG --> R
    R --> P[SWI-Prolog]
    R --> N[Node.js JS/TS FaaS]
    R --> D[Data / SQL / Metric Adapters]
    R --> L[LLM-backed Agent Predicate]
    N --> SERVICES[Data services / APIs / custom compute]
    D --> SERVICES
    L --> SERVICES
    P --> E[Proof & Evidence DAG]
    N --> E
    D --> E
    L --> E
    E --> A
    SYN --> V[Validation / review / versioned release]
    V --> REG
```

### Three cooperating layers

| Layer | Core resources | Responsibility |
|---|---|---|
| **Data semantics & querying** | Dataset, Field, Dimension, Metric, DataRelationship, Grain | Mappings, join paths, cardinality, aggregation semantics, correct SQL and metric queries |
| **Programmable business semantics** | EntityType, Knowledge, Predicate, Implementation | Lightweight entity/relationship types, dual representations, executable rules and dependencies |
| **Agent–Prolog hybrid reasoning** | Compiler, Resolver, Session, Proof DAG | Predicate discovery, dynamic synthesis, logical evaluation, agent assessments, explanation and promotion |

**Data relationships are not reasoning relationships.** `order.id = order_item.order_id` is a SQL join relation and belongs in the data semantic layer, where join cardinality and metric duplication can be managed correctly. “An equipment anomaly may affect an order” is a business inference represented through Prolog rules. The data model draws on relevant Apache Ossie semantic-layer ideas, but SemWeaver is **not an official Apache Ossie implementation or a claim of standards conformance**. Rather than introduce a second `derived_by` / `requires` rule DSL, complex derivations and constraints primarily use Prolog.

## One semantic identity, multiple predicate implementations

Each Predicate has a stable ID, natural-language specification, signature, types, argument modes, provenance, version, dependencies, applicability, and validation status.

| Implementation | Good for | Important constraints |
|---|---|---|
| `prolog` | Rule composition, recursion, relational queries, derived knowledge | Termination, tabling, execution budgets |
| `javascript` / `typescript` | APIs, computations, npm ecosystem, business functions | Isolation, timeouts, backtracking side effects |
| `sql` / `metric` | Data facts, metrics, aggregations | Join correctness, temporal semantics, snapshots, missing values |
| `agent` | Natural-language judgments not yet formalized | Evidence, unknown/conflict states, reliability |
| `hybrid` | Combinations of the above | Provenance, dispatch policy, semantic boundaries |

### Proposed predicate contract

```yaml
id: equipment.temperature_high
name: temperature_high
description: Check whether device temperature stays above a threshold in a time window
parameters:
  - {name: device, type: Equipment, mode: in}
  - {name: start, type: Timestamp, mode: in}
  - {name: end, type: Timestamp, mode: in}
  - {name: threshold, type: Celsius, mode: in}
result: {kind: verdict, values: [true, false, unknown, conflict]}
semantics:
  interval: "[start,end)"
  missing_data: unknown
  comparison: strict_greater_than
implementation:
  kind: prolog
  entry: temperature_high/4
validation: candidate
```

`unknown` must not be equated with ordinary Prolog goal failure. It needs an explicit result representation, error branch, or state-bearing predicate. `conflict` means contradictory evidence and does not necessarily imply a formal logical inconsistency.

## Lightweight Node.js / TypeScript FaaS

To make the project approachable to developers unfamiliar with Prolog, SemWeaver plans a **persistent Node.js function runtime** for authoring basic predicates and business computations in JavaScript or TypeScript.

### TypeScript business functions (proposed API)

```typescript
// functions/temperature.ts
import type { FunctionContext } from "@semweave/sdk";

export async function temperatureHistory(
  device: string,
  start: number,
  end: number,
  ctx: FunctionContext
) {
  return ctx.timeseries.history({
    entity: device,
    metric: "bearing_temperature",
    start,
    end
  });
}

export async function currentTemperature(
  device: string,
  ctx: FunctionContext
): Promise<number> {
  const reading = await ctx.metrics.latest({
    entity: device,
    metric: "bearing_temperature"
  });
  return reading.value;
}
```

Proposed registration metadata:

```yaml
name: temperature_history
implementation:
  kind: typescript
  entry: functions/temperature.ts#temperatureHistory
arguments:
  - {name: device, type: Equipment, mode: in}
  - {name: start, type: Timestamp, mode: in}
  - {name: end, type: Timestamp, mode: in}
returns: {type: TemperatureSamples}
effects: readonly
```

### A Prolog helper for calling JS functions

Proposed predicate:

```prolog
js_call(+FunctionId, +Arguments, -Result).
```

Example:

```prolog
temperature_history(Device, Start, End, Samples) :-
    js_call(temperature_history, [Device, Start, End], Samples).

vibration_abnormal(Device) :-
    js_call(analyze_vibration, [Device], Result),
    get_dict(status, Result, abnormal).
```

`js_call/3` is a **planned SemWeaver adapter**, **not a built-in SWI-Prolog predicate**. The first implementation can use RPC between persistent SWI-Prolog processes and a persistent Node.js worker pool (for example over local sockets or HTTP). **It will not spawn Node.js for each predicate call.**

### Functions are not automatically relational predicates

A JS function typically maps bound inputs to a result; it does not automatically support bidirectional unification or nondeterministic backtracking. To expose `equipment_of_line(Device, Line)`, the adapter must declare valid modes such as `(out, in)` and convert returned lists or cursors into enumerated solutions. Unsupported binding modes should fail validation, not be guessed.

### Minimal FaaS scope and boundaries

- **Developer workflow:** file-based function exports, TypeScript builds, candidate signature inference, local CLI debugging and tests.
- **Runtime:** persistent workers, function registration, deadlines/cancellation, concurrency quotas, structured errors and logging, with batching/streaming as later extensions.
- **Shared context:** `ctx.sql`, `ctx.metrics`, `ctx.timeseries`, `ctx.api`, `ctx.reason`, with tenant identity, permissions, snapshot and tracing propagated.
- **Bidirectional calls:** Prolog → `js_call/3` → JS; JS → `ctx.reason.query()` → Prolog, with call-stack tracking, recursion-depth limits and cycle detection.
- **Security:** reasoning-time functions are read-only by default. Untrusted code needs process/container isolation and restricted filesystem, network, and secret access. Node `vm` and Worker Threads are not security boundaries.

## Agent predicates: executable natural-language knowledge

If a registered rule lacks a trusted Prolog/JS implementation, the system can send its **natural-language specification, arguments and relevant evidence** to an LLM agent, requiring a contract-shaped assessment.

```json
{
  "predicate": "operating_unstable",
  "arguments": {"device": "A1"},
  "verdict": "true",
  "reason": "Vibration variability increased over 30 minutes, with repeated short alarms.",
  "evidence": ["timeseries:vibration:A1", "alarm:A1:latest"],
  "basis": "agent_assessment"
}
```

Agent predicates can return `true`, `false`, `unknown`, or `conflict`, together with `reason` and traceable `evidence`. These are **model assessments, not mathematical proofs**. An agent's explanation must not silently become a verified fact, and unknown/untrusted/conflicting results need explicit propagation policies.

## Progressive knowledge programmability

```mermaid
flowchart LR
    A[Natural-language knowledge] --> B[Agent assessment]
    A --> C[Discover existing predicates]
    C --> D[Runtime Prolog synthesis]
    D --> E[Sandbox execution + tests]
    E --> F[Candidate rule]
    F --> G[Review + release]
    G --> H[Reusable predicate]
    H --> C
    B --> I[Capture reason / evidence / feedback]
    I --> C
```

Two compilation triggers: **on ingestion**, and **on demand during business reasoning**. Any successful temporary program may be retained as a **candidate**; publication requires semantic checks, tests, historical case replay, and domain expert review when appropriate.

Natural-language specifications are retained even after a Prolog implementation exists. They remain useful for semantic search, synthesis, test-case generation, change-impact analysis, explanations, and semantic-drift detection.

### Discovering *composable* predicates

The objective is not merely to find similarly named functions, but to discover **a set of compatible dependencies capable of implementing a goal**:

1. Retrieve relevant knowledge, predicates, and functions using embeddings, full-text search, and fuzzy matching.
2. Check parameter types, input/output binding modes, units, temporal semantics, permissions, and domain scope.
3. Explore predicate dependency graphs to propose compositions and Prolog plans.
4. Refine synthesized programs through static checks, tests, execution, and failure feedback.

An initial implementation can combine PostgreSQL, pgvector, FTS, and pg_trgm, with dependency graphs stored as relations or specialized indexes.

## Execution, proof, and explanation

A reasoning session should pin rule versions, tenant permissions, read timestamps or snapshots, model configuration, and resource budgets. Prolog derivations may depend on SQL outputs, JS function returns, and agent assessments. The engine records a **Proof & Evidence DAG** rather than only a final boolean.

```json
{
  "goal": "equipment_risk(A1)",
  "verdict": "true",
  "derivation": {
    "rule": "equipment_risk/1",
    "premises": ["temperature_high(A1)", "operating_unstable(A1)"]
  },
  "assessments": [
    {
      "predicate": "operating_unstable(A1)",
      "basis": "agent_assessment",
      "reason": "Higher vibration variability and frequent alarms",
      "evidence": ["alarm:A1:latest"]
    }
  ],
  "provenance": {"rule_version": "1.0", "snapshot": "example-snapshot"}
}
```

The agent writes the final human explanation **from the actual derivation and evidence**, clearly separating formal derivations, externally retrieved facts, model judgments, and unverified diagnostic hypotheses. Standard Prolog does not automatically produce this complete explanation tree; SemWeaver needs dedicated tracing and proof-recording instrumentation.

## Proposed API surface

| API / capability | Purpose |
|---|---|
| `registry.search(query, filters)` | Hybrid discovery of knowledge, metrics, functions, and predicates |
| `registry.findComposable(goal, context)` | Discover sets of predicates that can compose a goal |
| `predicate.invoke(id, args, session)` | Uniform invocation of Prolog / JS / Data / Agent implementations |
| `reason.query(goal, options)` | Run an authorized reasoning session and return evidence |
| `compiler.synthesize(knowledge, context)` | Generate candidate Prolog and tests |
| `validation.run(candidate)` | Run type/mode checks, sandbox tests, regressions, and semantic review |
| `registry.promote(candidate, approval)` | Publish validated versioned predicates |

Arbitrary Prolog `consult/1` or unrestricted goals must not be exposed to end users. Temporary programs run only in capability-constrained sandboxes.

## Technology direction and roadmap

| Component | Candidate technology | Role |
|---|---|---|
| Logic runtime | SWI-Prolog | Goal solving, recursion, backtracking, tabling |
| JS/TS FaaS | Node.js + TypeScript + esbuild | Persistent workers, registry and RPC |
| Metadata store | PostgreSQL | Semantic resources, contracts, versions, evidence |
| Hybrid search | pgvector + FTS + pg_trgm | Semantic, exact, and fuzzy retrieval |
| Query execution | DuckDB + connectors | SQL, metrics, federated data access |
| Agent integration | Pluggable LLMs / MCP | Synthesis, agent predicates, explanation |
| Standards interoperability | Optional OWL / RDF / Ossie import/export | Not a mandatory reasoning dependency |

**Milestones**

- **M0 — Core prototype:** Predicate Registry, SWI-Prolog runtime, Node FaaS, `js_call/3`, end-to-end temperature example.
- **M1 — Complete data semantics:** Dataset/Metric/DataRelationship/Grain, DuckDB adapter, snapshot-aware evidence.
- **M2 — Agent synthesis & hybrid execution:** natural-language rules, agent predicates, hybrid discovery, temporary sandbox.
- **M3 — Knowledge governance:** proof DAG, semantic consistency, regression tests, candidate promotion, versions and permissions.
- **M4 — Performance & ecosystem:** query pushdown, batched predicates, relational multi-solution adapters, SDK and standards exchange.

## Proposed repository layout

```text
semweave/
├── packages/
│   ├── core/                 # Shared contracts / types / semantic resources
│   ├── registry/             # Predicate / knowledge / implementation registry
│   ├── semantic-query/       # Data semantics + SQL / metrics
│   ├── prolog-runtime/       # SWI-Prolog integration
│   ├── node-faas/            # Node.js / JS / TS workers
│   ├── predicate-runtime/    # Dispatch, resolution, verdict semantics
│   ├── agent-runtime/        # Agent predicates and program synthesis
│   ├── proof/                # Proof, evidence, provenance
│   ├── sdk/                  # JS / TS developer SDK
│   └── cli/                  # Development / test / deployment CLI
├── examples/
│   ├── temperature-monitoring/
│   ├── equipment-diagnosis/
│   └── order-impact/
├── docs/
├── README.md
└── README.zh-CN.md
```

## Correctness, security, and non-goals

- **Determinism is conditional.** With fixed rules, data snapshots, and predicate outputs, logical evaluation can be reproducible. LLMs, live APIs, and side effects change that guarantee.
- **Missing is not false.** External data failures must be represented as `unknown` or errors, not silently mapped to Prolog failure.
- **Avoid backtracking across side effects.** External predicates are read-only during reasoning; mutations belong to separately authorized transactional workflows.
- **Bound recursion and cross-runtime calls.** Apply common budgets, timeouts, cycle detection, concurrency quotas, cancellation, and scoped caching.
- **Correlation is not causation.** Keep `suspected_fault` separate from `confirmed_fault`; root-cause diagnosis needs domain mechanisms and possibly abductive/probabilistic models.
- **Not a complete OWL 2 DL reasoner.** OWL/RDF/Ossie are optional interoperability interfaces, not the core execution semantics.

## Open source, contributions, and licensing

This is an **architecture draft**. Runtime releases, CLI commands, npm packages, and the final license are not yet announced. APIs, directories, and snippets here are proposed designs. Before launch, verify project-name availability, review dependency licenses, and select an appropriate open-source license (for example Apache-2.0, subject to dependency compatibility and contribution policy).

Future contributions may cover predicate contracts, JS/TS integration, Prolog proof tracing, semantic querying, and agent-based program synthesis.

---

**SemWeaver: progressively turn natural-language knowledge into programs that agents can discover, compose, execute, and verify.**
