# Protocol — Team Call (the "Neo" pattern)

> A pattern for dispatching specialist agents from a primary coordinator without losing the audit trail or creating implicit chains of authority. Named for its reference-implementation alias; the name is not load-bearing.

---

## 1. The problem

A primary AI agent doing complex work cannot hold every specialist skill in a single context window — both because of context limits and because skill-mixing degrades quality. The natural response is "spawn specialists". The natural failure is:

- specialists inherit too much context (IP leak surface up);
- specialists inherit too little context (work fragments);
- specialists call other specialists (chains, no top-level authority);
- specialists drift off-task and the primary doesn't notice;
- the audit trail loses the link between the primary's decision and the specialist's action.

The Team Call protocol addresses these by treating specialist dispatch as a **typed, bounded, auditable event**, not a free-form delegation.

## 2. The shape of a call

```
TeamCall {
  caller:           "primary"
  callee:           "<specialist-id>"  // e.g. "rust-lead", "rag-architect"
  task_id:          UUID
  brief:            string          // what the specialist must produce
  context:          object          // minimum sufficient context
  budget:           {tokens, latency_ms, cost_usd}
  deliverable:      schema           // what shape the result must take
  refusal_allowed:  bool             // can the specialist refuse?
}
```

The brief is **not** "do whatever you think is right". It is a typed deliverable specification. If the specialist cannot produce the deliverable in the schema, it returns a typed refusal — not a free-form essay.

## 3. The specialist contract

A specialist agent dispatched via this protocol:

- **Reads the brief and only the brief.** Context outside the brief is unavailable.
- **Returns the deliverable in schema, or a typed refusal.** No "creative interpretation" of the deliverable.
- **Does not call other specialists.** A specialist that needs help returns a refusal with `reason: "needs_subordinate"` and the primary decides whether to spawn the subordinate. **Specialist-to-specialist chains are forbidden.**
- **Does not retain context across calls.** Each call is fresh; specialists do not accumulate authority over time.
- **Refuses category-violating asks.** A specialist asked to do something outside its declared scope returns `reason: "out_of_scope"`.

## 4. Why specialist-to-specialist chains are forbidden

If specialist A can call specialist B, the audit trail becomes:

```
primary → A → B → C → result
```

The primary cannot reason about whether C's authority was appropriate, because C was selected by B based on context the primary did not see. Audit replay is intractable.

The forbidden pattern produces a real failure mode in agent ecosystems: an "agent middle management" emerges where the primary loses operational visibility while still bearing the consequence of the chain's actions.

The protocol's answer: chains are flat. Primary calls A; primary calls B; primary calls C. If the work needs A→B sequencing, the primary orchestrates the sequence, not A.

## 5. Refusal as a first-class outcome

Specialists can refuse for the following reasons (the enum is open; deployments may extend):

| Reason | Meaning |
|---|---|
| `out_of_scope` | The brief asks for something outside this specialist's declared capabilities |
| `insufficient_context` | The brief is incomplete; the specialist names what is missing |
| `budget_violated` | The specialist would exceed the call's budget; primary must increase or split |
| `discipline_block` | Producing the deliverable would violate a discipline (D14, D17, frozen contract, etc.) |
| `needs_subordinate` | Subtask requires a different specialist; primary should orchestrate |
| `policy_block` | Producing the deliverable would violate a higher policy (e.g., the brief asks for forbidden content per `NOTICE` §4) |

Refusals are audit events, not failures. A primary that never sees refusals is probably operating outside the discipline.

## 6. The wake protocol

Specialists are dispatched (or "woken") on demand. Between calls, they hold no state. The wake call carries:

- The call envelope (§2).
- A reference to the relevant spec sections (so the specialist's behaviour is anchored to versioned doctrine).
- An expected deliverable schema.

A specialist that is "always running" violates the protocol — they accumulate context across calls. Stateless wake-on-demand is the conformant pattern.

## 7. Audit interaction

Every call produces:

- `team_call.dispatched` audit event (with brief, callee, budget).
- `team_call.completed` (with deliverable hash) **or** `team_call.refused` (with reason).
- HMAC token IDs for both sides; payload contents not logged.

Audit replay can reconstruct the call sequence without exposing brief content.

## 8. Conformance checks

- [ ] Specialist calls are typed envelopes (§2), not free-form delegation.
- [ ] Specialist-to-specialist chains are blocked at the protocol layer (not just convention).
- [ ] Specialists have no persistent state across calls.
- [ ] Refusal is a typed first-class outcome.
- [ ] Audit events are produced for dispatch, completion, and refusal.

## 9. Reference implementation evidence

Yrenn's specialist topology consists of approximately 42 named specialists (language teams, governance bodies, reverse-engineering council, doctrine curators, chief engineer). The primary coordinator dispatches them via this protocol; the audit trail records each dispatch. Specialist-to-specialist chains are forbidden in code (a specialist tool that attempts to spawn another specialist receives an error, not the spawn).
