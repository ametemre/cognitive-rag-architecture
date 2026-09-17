# Architecture — The Five-Layer Cognitive Organism

> This is the load-bearing chapter. Everything else in the spec follows from it. Read it before reading any of the disciplines, governance, or protocol chapters.

---

## 1. The claim

A production AI system serving a non-trivial user is not a "RAG pipeline" plus glue. It is a **cognitive organism** with five layers, and *RAG is one organ inside one of those layers*. Treating RAG as the system produces fragile deployments; treating it as an organ produces deployments that survive contact with reality.

This chapter defines the five layers, the responsibilities of each, the failure modes that emerge when a layer is missing or weak, and the contract each layer presents to its neighbours.

## 2. The five layers

```
┌─────────────────────────────────────────────────────────┐
│ 5. META-COGNITION                                       │
│    Self-monitoring · drift detection · model evolution  │
│    Owns: ModelEvolve, audit-trail observability         │
├─────────────────────────────────────────────────────────┤
│ 4. ACTION                                               │
│    Externally observable effects · arbitration gate     │
│    Owns: order intents, side-effect dispatch, Heimdal   │
├─────────────────────────────────────────────────────────┤
│ 3. REASONING                                            │
│    Retrieval · ranking · synthesis under budget         │
│    Owns: agent topology, tool selection, context merge  │
├─────────────────────────────────────────────────────────┤
│ 2. MEMORY                                               │
│    Episodic + Semantic + Working                        │
│    Owns: RAG pipeline, audit store, run history         │
├─────────────────────────────────────────────────────────┤
│ 1. PERCEPTION                                           │
│    Event/input ingestion · normalization                │
│    Owns: triggers, broker feeds, user input             │
└─────────────────────────────────────────────────────────┘
```

Layers communicate **only** through their immediate neighbours (downward via queries, upward via events). A layer reaching past its neighbour is a violation; it produces the kind of fragile deployment this spec is written to prevent.

## 3. Layer 1 — Perception

**Responsibility.** Ingest events from the outside world, normalize them into a canonical event shape, hand the canonical event upward to Memory.

**Inputs.**
- User messages (chat, voice, structured forms)
- External feeds (market data, sensor streams, webhooks)
- Internal triggers (scheduler, file-system events, IPC)
- System-state observations (process health, connection state)

**Output (contract).**
```
Event {
  id:        UUID
  type:      string  (e.g. "chat.message.received", "signal.candle.closed")
  source:    string  (who/what produced it)
  ts:        ISO8601
  payload:   object  (event-type-specific)
  context:   object  (session, user, environment)
}
```

**Forbidden in Layer 1.**
- Decision-making about what to do with the event (that's Reasoning).
- Persistent state writes (that's Memory).
- Side effects (that's Action).
- Periodic polling of state (D14 forbids it).

**Failure mode if missing or weak.** The system reacts to the same event multiple times (no event-id deduplication), or misses events under load (no normalization queue), or leaks raw broker artifacts upstream (no canonical shape).

## 4. Layer 2 — Memory

**Responsibility.** Store and retrieve, across three sub-organs.

| Sub-organ | What it holds | Retrieval pattern |
|---|---|---|
| **Episodic** | Events that happened, in order, with timestamps | Time-window or causal-chain query |
| **Semantic** | Stable facts, learned patterns, document corpora | Embedding-similarity (this is RAG) |
| **Working** | The current run's context, budget-bounded | Append/trim within budget; evicted on run end |

**This is where RAG lives.** RAG is the retrieval mechanism for the Semantic sub-organ. It is *not* the system. A system that has RAG but no Episodic memory cannot answer "what happened last Thursday?". A system that has RAG but no Working memory cannot manage context budget. A system that conflates the three produces unpredictable behaviour under load.

**RAG pipeline (Semantic sub-organ).**

```
Indexing:  source → chunk → embed → upsert
Query:     query → retrieve → rerank → context_merge → citation → answer
```

**Output (contract).** Memory presents queries to Reasoning; Reasoning presents events to Memory. Both directions go through typed query/result records (see `specs/coregraph.io.v1.md`).

**Forbidden in Layer 2.**
- Acting on the data (that's Action).
- Self-evaluating model quality (that's Meta-cognition).
- Mixing the three sub-organs in a single index (each has different update / eviction / consistency requirements).

**Failure mode if missing or weak.** "Why did the model say that?" is unanswerable. Audit becomes performative rather than load-bearing. Working-memory budget overruns produce truncation that the user sees as the model "forgetting" mid-conversation.

## 5. Layer 3 — Reasoning

**Responsibility.** Given an event (from Memory's Episodic sub-organ) and a question (from the user or upstream agent), produce a *recommendation*. Reasoning **does not act**; it proposes.

**Sub-components.**
- **Agent topology.** A directed graph of typed nodes (in this spec's reference implementation: 100+ NodeKinds).
- **Tool selection.** Per agent, a list of available tools with input/output contracts.
- **Context merge.** Combining retrieved memory with the current event into a single prompt.
- **Council / consensus.** When multiple agents disagree, the spec defines a voting/arbitration protocol; the result is *one* recommendation.

**Output (contract).** A `Recommendation` record:
```
Recommendation {
  intent:        string  (e.g. "order.place", "answer.respond")
  payload:       object
  evidence_summary: string  (what memory was consulted, redacted)
  confidence:    float  [0, 1]
  alternatives:  array of {intent, reason_skipped}
  budget_used:   {tokens: int, latency_ms: int, cost_usd: float}
}
```

**Forbidden in Layer 3.**
- Performing the action (that's Action).
- Bypassing the budget contract (line_budget_max is enforced; CoreSync node is the budget keeper).
- Returning raw memory contents without the evidence_summary abstraction (this leaks IP through the recommendation surface).

**Failure mode if missing or weak.** The system "decides" by accident — the tool that returns first wins, no consensus, no audit-traceable rationale. Costs balloon because no budget keeper trims context. Hallucinations are unattributable because evidence is not summarized.

## 6. Layer 4 — Action

**Responsibility.** Take a `Recommendation`, gate it through arbitration, and either dispatch the side effect or refuse it. Refusal is a first-class outcome.

**Arbitration gate.** This spec calls it the **arbitration organ** (in the reference implementation: Heimdal). Its rules:
- It receives only `evidence_summary`, never raw memory or raw event payload.
- It can BLOCK or PASS; it cannot MODIFY the recommendation.
- If it BLOCKs, the audit trail records the block reason; no side effect occurs.
- It is the **last** authority. No layer above bypasses it.

**Output (contract).** An `ActionRecord`:
```
ActionRecord {
  recommendation_id: UUID
  arbitration:       "PASS" | "BLOCK"
  arbitration_reason: string
  dispatched_at:     ISO8601 | null
  side_effect:       object | null  (the actual external call)
  outcome:           "success" | "failure" | "blocked"
}
```

**Forbidden in Layer 4.**
- Modifying the recommendation. (If the system thinks the recommendation is wrong, the answer is BLOCK + return-to-Reasoning, not silent edit.)
- Acting on a recommendation whose arbitration field is missing.
- Bypassing the arbitration organ "for performance reasons". (See §10 below.)

**Failure mode if missing or weak.** Side effects happen that nobody can later explain. Compliance reviews fail. Roll-backs are impossible because the system has no record of *what* it did versus *what was approved*.

## 7. Layer 5 — Meta-cognition

**Responsibility.** Watch the four layers below, detect drift, propose model upgrades, surface anomalies to humans.

**Sub-components.**
- **Drift detection.** Statistical monitoring of recommendation distributions, retrieval quality, latency budgets.
- **ModelEvolve.** Dynamic dispatch of LLM model selection, with Hard Gate (refuse downgrade if quality metric drops) and Soft Fallback (allow temporary downgrade with logged warning).
- **Audit observability.** Read-only views over the audit store; SLO dashboards; anomaly alerts.
- **Promote-and-Retry.** When a model upgrade fires, prior in-flight tasks are re-run on the new model; partial outputs from the old model are discarded.

**Output (contract).** Meta-cognition produces *alerts* and *upgrade proposals*. It does not directly modify Reasoning, Memory, or Action; it surfaces a recommendation for a human (or a higher governance protocol) to apply.

**Forbidden in Layer 5.**
- Self-modifying the agent topology without dual-signature governance approval.
- Suppressing audit records to "clean up" the trail.
- Treating drift detection as a cosmetic dashboard. (Drift detection is load-bearing; if it is decorative, the system has no Meta-cognition layer in the sense of this spec.)

**Failure mode if missing or weak.** The system rots silently. New model versions land without compatibility checks. Retrieval quality degrades and nobody notices for months. The audit store fills with noise.

## 8. Inter-layer contracts (summary)

| From | To | Channel | Carries |
|---|---|---|---|
| Perception | Memory | upward event | canonical Event |
| Memory | Reasoning | downward query / upward result | typed query record / result record |
| Reasoning | Action | upward recommendation | Recommendation (with evidence_summary) |
| Action | Meta-cognition | upward audit | ActionRecord |
| Meta-cognition | (governance) | upward alert | UpgradeProposal / Anomaly |

The downward channel from Meta-cognition is **governance**, not direct mutation. This is deliberate. Self-modifying systems without an external governance loop produce the failure modes documented in fifty years of cognitive-systems literature; this spec does not repeat that mistake.

## 9. Why the layers exist (the failure-mode argument)

Each layer is justified by a concrete failure mode that emerges if it is collapsed into a neighbour:

| Collapse | Failure |
|---|---|
| Perception ⊕ Memory | Events stored before normalization → audit trail full of broker-shaped artifacts; D17 violations |
| Memory ⊕ Reasoning | Retrieval and decision tangled → unattributable hallucinations; cost-budget overruns |
| Reasoning ⊕ Action | "The model decided to send the order" — no arbitration → compliance failure |
| Action ⊕ Meta-cognition | Self-monitoring on the same path that takes side effects → blind spots correlate with traffic spikes |

These are not theoretical. The reference implementation (Yrenn) has engineering-layer evidence for each. That is not the same as live-safety proof: see `docs/08_research/post_reward.md` §6 (evidence-gated maturity). Do not report flow-completion as safety.

## 10. Why arbitration is last (and not first)

A common alternative architecture puts arbitration *before* Reasoning ("don't even think the bad thought"). That architecture is appropriate for some domains (content safety on input). It is **wrong for action arbitration**, because:

1. The system needs to know *what was almost done* in order to learn from it. Arbitration on input erases the proposal.
2. Reasoning's output (`evidence_summary`) is what arbitration needs. Without Reasoning, arbitration has nothing structured to evaluate.
3. Audit trails need both the proposal and the arbitration; pre-Reasoning arbitration produces logs of "blocked queries" without the would-be action.

The arbitration organ is therefore at Layer 4, between Reasoning and side effect. Input safety belongs at Layer 1 (Perception); they are different gates.

## 11. What this architecture is *not*

- **Not a microservice diagram.** Layers can collapse onto a single process; what matters is the contract, not the deployment topology.
- **Not a pipeline.** Information flows up *and* down; pipelines are unidirectional.
- **Not a replacement for ACT-R / SOAR / CoALA.** Those are theoretical models of cognition. This is an *operational* spec for production systems. They share the five-layer skeleton; they differ in what they take as load-bearing.
- **Not Yrenn.** Yrenn is *a* reference implementation; the architecture is independent of it.
- **Not a replacement for the PRAA constraint stack.** The five layers say what kind of work is happening. The seven post-reward constraints in `docs/08_research/post_reward.md` say what must still be true for that work to be trustworthy. They compose; they do not compete.

---

*This chapter is normative. Every other discipline, governance rule, and protocol in this spec is downstream of these five layers and their contracts. Post-reward claims (PRAA) are additionally downstream of `docs/08_research/post_reward.md`.*
