# Spec — coregraph.io.v1 (Frozen Inter-Layer Contract)

> The reference implementation's frozen inter-layer contract. Documented here as a worked example of the **frozen-contract discipline** (`docs/05_disciplines/frozen_contract.md`); other deployments may freeze their own contract under any name. The shape, not the literal field names, is what this spec endorses.

| Field | Value |
|---|---|
| Contract version string | `coregraph.io.v1` |
| Freeze date | 2026-04-21 |
| Freeze authority | Chief Architect + Chief Engineer (dual signature) |
| Allowed changes | Additive only |
| Successor | (none yet; v2 would run in parallel if cut) |

---

## 1. Purpose

This contract defines the canonical shape of every flow execution that crosses the layered architecture's boundaries. Any agent topology composed against this contract can be:

- **Replayed** against historical events.
- **Composed** with other contract-conformant flows without integration coding.
- **Audited** by recording only the inputs and outputs at contract boundaries.

The contract is the load-bearing artifact of the system. Implementation details *under* the contract evolve freely; the contract itself does not.

## 2. Top-level shape

A flow execution is a function with this signature:

```
execute(input: FlowInput) -> FlowOutput
```

### 2.1 FlowInput (canonical)

```
FlowInput {
  trigger_event:   Event           // required; from Layer 1 (Perception)
  context:         object          // session, user, environment
  policy:          PolicyConfig    // budgets, compaction targets
}

Event {
  id:              UUID            // required, unique
  type:            string          // e.g. "chat.message.received", "signal.candle.closed"
  source:          string          // who/what produced it
  ts:              ISO8601 UTC
  payload:         object          // event-type-specific
}

PolicyConfig {
  line_budget_max: int   // hard upper bound; flow halts above this
  compaction_target_min: int  // CoreSync triggers below this
  compaction_target_max: int  // CoreSync triggers above this
}
```

### 2.2 FlowOutput (canonical)

```
FlowOutput {
  events:        [DomainEvent]   // produced during execution
  response:      string?         // user-visible response (if any)
  state_delta:   StateDelta      // persistence intents
  sync_intents:  [SyncIntent]    // CoreSync queue
  telemetry:     Telemetry       // observability
}

DomainEvent {
  key:           string          // namespaced; "<group>.<event>"
  level:         enum            // debug | info | warn | error
  detail:        object
  ts:            ISO8601 UTC
}

StateDelta {
  appends:       [Entry]
  trims:         [Selector]
  compactions:   [CompactionOp]
}

Telemetry {
  budget_used:   {tokens: int, latency_ms: int, cost_usd: float}
  retrieval:     {chunks_returned: int, rerank_applied: bool}
  arbitration:   {outcome: enum, ref: UUID}
}
```

## 3. Required field semantics

### 3.1 `trigger_event.id`

UUID v4 or v5; deterministic generation acceptable for replay scenarios. **No reuse**: receiving an event with an id seen before is a duplicate-event audit signal, not a no-op.

### 3.2 `trigger_event.type`

Namespaced enum (string). The enum is **open**; new types may be added. Consumers that don't recognize a type must default-pass it (forward to a fallback handler), not fail.

### 3.3 `trigger_event.ts`

ISO 8601 UTC. Local-time strings are non-conformant.

### 3.4 `policy.line_budget_max`

Hard ceiling on working-memory size. The flow halts (with telemetry) above this; it does not silently truncate.

### 3.5 `events[].key`

`<group>.<event>` — both segments lowercase, alphanumeric + underscore. Examples: `arbitration.pass`, `bridge.unauthorized`, `model.dispatch.fallback`.

### 3.6 `sync_intents`

The CoreSync (or equivalent budget keeper) processes these *after* the flow returns; they are **declarative intents**, not actions. Persistence happens outside the flow boundary.

## 4. What the contract forbids

- Renaming any field listed in §2.
- Changing any field's type.
- Removing any field.
- Tightening optionality (an optional field becoming required is a breaking change).
- Reordering fields where order is meaningful (the array fields preserve order).
- Reusing `trigger_event.id` for distinct events.

A change in any of the above is breakage. The discipline says: don't. If you must, cut a v2 and run both in parallel.

## 5. What the contract permits

- Adding a new optional field with a documented default.
- Adding a new value to an *output* enum (consumers default-pass unknowns).
- Adding a new event type.
- Documentation clarification that does not change behaviour.

Each additive change is itself an ADR. There are no "small" additive changes.

## 6. Hybrid execution modes

A consumer of this contract may run in any of:

| Mode | Description |
|---|---|
| `core_native` | The contract host runs the flow directly |
| `delegate` | The contract host calls a subordinate runner; subordinate honours contract end-to-end |
| `shadow_compare` | Two runners execute in parallel; primary's result wins; diff is captured |
| `validate_only` | No execution; schema and contract validation only |

Mode selection is per-flow metadata (`policy.dispatch_mode` if present; else default `core_native`). All modes are conformant; the contract does not require any specific runner topology.

## 7. CoreSync (budget keeper) responsibilities

Whichever node performs the budget-keeper role:

- Tracks `line_budget_max` across the flow's lifetime.
- Triggers compaction in `[compaction_target_min, compaction_target_max]`.
- Consumes `sync_intents` and emits persistence-side audit events.
- Refuses to execute if `line_budget_max` is missing from policy.

Multiple budget keepers in one flow is a non-conformance.

## 8. Test gates

A consumer claiming conformance to this contract must pass:

- **Smoke**: a flow with all required fields completes and returns a valid `FlowOutput`.
- **Replay**: an audit-recorded `(FlowInput, FlowOutput)` pair, when re-executed, produces an equivalent `FlowOutput` modulo declared non-determinism (LLM sampling, real-time clocks).
- **Schema**: every input is rejected at validation when a required field is missing or mistyped, with a typed error (not a 500).
- **Compaction**: under controlled budget pressure, compaction triggers in the documented range and audit events are produced.

## 9. Conformance checks

- [ ] The contract version string is declared and matches across all flows in the deployment.
- [ ] The freeze date is recorded in the spec, the changelog, and the ADR that froze it.
- [ ] All §2 fields are present in every flow's I/O.
- [ ] The §4 forbidden changes are blocked at code-review time, not at runtime.
- [ ] Audit-replay tests pass (§8).

## 10. Reference implementation evidence

Yrenn's `coregraph.io.v1` was frozen 2026-04-21. Through 18 sprints (≈9 weeks of intensive development), zero breaking changes have landed. Several "obvious" small changes were proposed and rewritten as additive changes plus deprecations. The replay test suite has confirmed that historical flow records remain executable on the current runner.
