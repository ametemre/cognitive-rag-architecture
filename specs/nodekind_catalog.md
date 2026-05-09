# Spec — NodeKind Catalog (Reasoning-Layer Topology)

> The Reasoning layer (Layer 3) is composed of typed nodes. This spec defines the **categories** and the **discipline boundaries** between them. Specific NodeKinds are deployment-dependent; this catalogue is the shape, not the list.

---

## 1. Why categories, not a list

A flat list of nodes ("we have a retrieve node, a rerank node, a Heimdal node, …") gives no constraint on what is allowed where. The architecture's failure modes (`02_architecture.md` §9) all reduce to layers being collapsed because nothing prevented it.

A categorized catalogue prevents collapse: a node's category determines what inputs it can accept, what outputs it produces, and what side effects it may cause. A node that violates its category is a non-conformance, detectable at validation time.

## 2. Eight categories

| Category | Layer | Side effects | Example NodeKinds |
|---|---|---|---|
| **trigger** | 1 (Perception) | None — emits canonical Event | `trigger.chat.message_received`, `trigger.signal.candle_closed`, `trigger.scheduled` |
| **input** | 1 (Perception) | None — normalizes raw input to typed payload | `input.parse.json`, `input.parse.timeseries`, `input.assert.schema` |
| **data** | 2 (Memory) | Read-only on stores | `data.retrieve`, `data.episodic.query`, `data.working.fetch` |
| **rag** | 2 (Memory, Semantic sub-organ) | Read-only on vector store | `rag.chunk`, `rag.embed`, `rag.upsert`, `rag.retrieve`, `rag.rerank`, `rag.context_merge`, `rag.citation`, `rag.answer` |
| **agent** | 3 (Reasoning) | LLM call; produces Recommendation | `agent.llm`, `agent.council`, `agent.rag_agent` |
| **conditional** | 3 (Reasoning) | None — branches | `conditional.if`, `conditional.switch`, `conditional.confidence_gate` |
| **action** | 4 (Action) | External side effects, gated by arbitration | `action.order_intent`, `action.message_send`, `action.file_write` |
| **output** | 4 (Action, observable) | Produces user-facing or downstream-visible artifact | `output.response`, `output.audit_record`, `output.telemetry_emit` |

A ninth category, **system**, holds infrastructure nodes that don't fit the layered model directly:

| Category | Purpose | Example |
|---|---|---|
| **system** | Cross-cutting bookkeeping | `system.coresync` (budget keeper), `system.heimdal` (arbitration), `system.audit_emit` |

## 3. Routing rules

| From category | May feed into |
|---|---|
| `trigger` | `input`, `data`, `agent`, `conditional` |
| `input` | `data`, `agent`, `conditional` |
| `data` | `agent`, `conditional`, `system` |
| `rag` (within pipeline) | next-stage `rag` only; pipeline output goes to `agent` |
| `agent` | `conditional`, `action`, `system` |
| `conditional` | any |
| `action` | `system` (audit), `output` |
| `output` | terminal (or back to a downstream `trigger`) |
| `system` | terminal or any |

Routes outside this table are non-conformances. A `trigger → action` edge that bypasses Reasoning is the canonical failure mode (the system "decides by accident"); the catalogue forbids it at the topology level.

## 4. Schema requirements per category

Every NodeKind declares:

```
NodeKind {
  type:           enum<category>     // §2
  subtype:        string             // refines within the category
  label:          string             // human-readable
  description:    string
  inputs:         [Port]             // typed
  outputs:        [Port]             // typed
  config_schema:  JSONSchema
  tags:           [string]           // §5
}

Port {
  name:           string
  type:           enum<DataType>     // §6
  required:       bool
  description:    string
}
```

Categories impose constraints on this shape. For example:
- `trigger` nodes must have **zero** inputs (they emit, they do not receive).
- `rag` nodes must have a `tags` entry containing `"rag"`.
- `action` nodes must have an `inputs[]` entry of type `OrderIntent` or equivalent (the "thing to do").
- `agent` nodes must have a `tags` entry containing `"provider"` if they are LLM-backed.

## 5. Tag taxonomy

Tags are an open vocabulary. The minimum required tags by category:

| Category | Required tag |
|---|---|
| `rag` | `rag` |
| `agent` (LLM) | `provider`, `llm` |
| `input` | `data` |
| `data` | `data` |
| `output` | `data` |

Additional tags are deployment-specific (`broker:mt5`, `provider:anthropic`, etc.). Tags drive catalogue queries; an agent looking for "all LLM-shaped nodes" filters by `tag in {"llm"}`.

## 6. Static type system on ports

Ports carry one of:

| Type | Description |
|---|---|
| `String` | UTF-8 string |
| `Number` | Numeric (int or float; deployment chooses) |
| `Bool` | Boolean |
| `Json` | Arbitrary JSON-serializable structure |
| `Signal` | A typed event-shaped record |
| `TimeSeries` | An array of time-stamped numeric or structured values |
| `OrderIntent` | A structured pre-action proposal (Layer 3 → Layer 4) |
| `Any` | Escape hatch; reviewers should question its use |

`Any` ports are allowed but discouraged. A node graph composed entirely of `Any` ports has type-checked nothing.

## 7. Composition (RAG pipeline as a worked example)

```
                                                     ┌──────────────┐
trigger.chat.message_received                       │              │
        │                                           ▼              │
        ▼                                       agent.rag_agent ───┘
   input.parse.json                                  │
        │                              ┌─────────────┘
        ▼                              ▼
   conditional.if (route by intent) ──► rag.retrieve → rag.rerank
                                              │             │
                                              ▼             ▼
                                       rag.context_merge → rag.citation → rag.answer
                                                                              │
                                                                              ▼
                                                                     conditional.confidence_gate
                                                                              │
                                                                ┌─────────────┘
                                                                ▼
                                                         action.order_intent → system.heimdal
                                                                                      │
                                                                              ┌───────┴────────┐
                                                                              ▼                ▼
                                                                          output.audit_record  output.response
```

The shape is what the spec endorses. Specific node names are deployment-dependent.

## 8. Catalogue validation

A catalogue is *valid* if:

- Every NodeKind has the §4 fields.
- Every category constraint is satisfied (§4 examples).
- Every required tag is present (§5).
- Routes are §3-conformant.
- `Any` port usage is below a deployment-set threshold.

A catalogue file under version control should have a CI check enforcing the above. The reference implementation has such a check (`tools/check_workflow_node_catalog.py` in the implementation repo); a similar check is recommended for any compliant deployment.

## 9. Conformance checks

- [ ] Every node has a declared category.
- [ ] Routes are validated against §3 at flow-publish time.
- [ ] Tag requirements are checked at catalogue load.
- [ ] `Any` port usage is reviewed and bounded.
- [ ] The catalogue is version-controlled; changes are PR'd.

## 10. Reference implementation evidence

Yrenn's NodeKind catalogue contains approximately 100 distinct kinds across the eight (plus system) categories. The catalogue has a CI gate (`tools/check_workflow_node_catalog.py`) that blocks merges with malformed entries. The category and tag taxonomy in §2/§5 is the same one the implementation uses, abstracted from broker-specific subtypes.
