# Organ — RAG (Retrieval-Augmented Generation)

> RAG is **one organ inside Layer 2 (Memory)**. It is the retrieval mechanism for the Semantic sub-organ. It is not the system. This chapter defines what the organ does, what it does *not* do, and how it composes with the other Memory sub-organs.

---

## 1. Where it sits

```
Layer 2 — Memory
├── Episodic     (events that happened, in order)
├── Semantic ◄── RAG operates here
└── Working      (current run's context, budget-bounded)
```

The other two Memory sub-organs are **not** RAG-shaped. Treating them as RAG produces the failure modes documented in `02_architecture.md` §4.

## 2. What the organ does

The RAG organ has two pipelines, indexing and query, and they are kept distinct.

### 2.1 Indexing pipeline

```
source → chunk → embed → upsert
```

- **source** — a document, conversation transcript, code snippet, structured record. The organ does not care about source type beyond "does it have stable text content?".
- **chunk** — split into retrievable units. Chunk boundary policy (sentence / paragraph / semantic) is a deployment decision, not a spec one.
- **embed** — produce a vector. The embedding model is itself under ModelEvolve discipline (see `docs/05_disciplines/modelevolve.md`); a static embedding-model identifier in code is a non-conformance.
- **upsert** — write to the vector store. Idempotent on `(source_id, chunk_index)` so re-indexing a source produces the same store state.

### 2.2 Query pipeline

```
query → retrieve → rerank → context_merge → citation → answer
```

- **query** — a typed query record from the Reasoning layer. Free-text inputs are normalized at Layer 1 (Perception); the RAG organ does not see raw user text.
- **retrieve** — top-K nearest neighbours by vector distance. K is a budget knob, not a constant.
- **rerank** — secondary scoring, typically by a cross-encoder or a learned ranker. This stage exists because raw vector similarity over-rewards lexical similarity.
- **context_merge** — assemble the retrieved chunks into a context window with deterministic ordering and explicit budget cap.
- **citation** — produce a structured map from claims in the answer to retrieved chunks. **Without citation, the organ is non-conformant.**
- **answer** — pass the merged context + query to the LLM and return its output, *with* the citation map.

## 3. What the organ does NOT do

- **It does not decide what to do with the answer.** That is Reasoning's job (Layer 3).
- **It does not act on the answer.** That is Action's job (Layer 4).
- **It does not store events.** That is Episodic memory.
- **It does not manage the working-context budget across the entire run.** The CoreSync (or equivalent) budget keeper at Layer 3 owns that; the RAG organ has its own per-query budget.
- **It does not summarize the entire corpus on demand.** Summarization is a Reasoning capability that *uses* RAG retrieval; the organ itself returns retrieved chunks, not summaries.

## 4. Citation: the load-bearing output

A RAG organ that returns answers without citations is decorative. The citation map is the audit-trail link between "what the model said" and "what was retrieved". Without it, hallucinations are unattributable, and the Action layer's `evidence_summary` cannot reference back to source material.

A compliant citation map answers, for every assertion in the answer:
- which chunk(s) supported it,
- their `(source_id, chunk_index, score)` tuples,
- and which assertions had **no supporting retrieval** (these are flagged as `unattributed`, not silently passed through).

`unattributed` assertions are not failures of the organ; they are signals to the Reasoning layer that the answer contains generation beyond the retrieved evidence. Reasoning may decide to surface, suppress, or re-retrieve based on policy.

## 5. Budget contract

The RAG organ accepts and respects a per-query budget:

```
QueryBudget {
  max_chunks:       int   // top-K cap after rerank
  max_tokens:       int   // context window cap on merged result
  max_latency_ms:   int   // organ must return within this
  max_cost_usd:     float // optional; embedding/LLM costs
}
```

If any cap is hit, the organ returns *what it has so far* with a `truncated: true` flag, plus `truncation_reason` enum. **Silent truncation is forbidden** — the truncation is itself an audit event.

## 6. Failure modes

| Failure | Cause | Symptom | Discipline check |
|---|---|---|---|
| Stale retrieval | Indexing didn't run after source update | Answer cites old version | Re-index trigger is event-driven (D14: not periodic) |
| Citation drift | Reranker reordered without updating citation map | Citations point to wrong chunks | Citation regenerated *after* rerank, never before |
| Index collision | Two sources upsert to overlapping `(source_id, chunk_index)` | One source silently overwrites the other | Source-unique IDs (D17 spirit) |
| Budget overflow | Caller doesn't pass budget; organ uses unbounded defaults | Cost spikes; latency P99 explodes | Budget required; no defaults outside `ops/deployment.md` |
| Embedding model drift | Embedding model upgraded; old vectors and new queries are in different spaces | Retrieval quality silently degrades | Promote-and-Retry on embedding upgrade re-embeds the corpus before querying with new vectors |

## 7. Conformance checks

- [ ] Indexing and query pipelines are separately addressable APIs (or equivalent), not a single conflated function.
- [ ] Every answer carries a citation map; assertions without retrieval support are flagged `unattributed`.
- [ ] Every query carries a `QueryBudget`; budget-exceeded states are audit events, not silent truncation.
- [ ] Embedding model selection runs through the ModelEvolve dispatcher (no hardcoded embedder identifier in business logic).
- [ ] Re-indexing is event-driven (a source-change event triggers it; periodic timers are forbidden).

## 8. Reference implementation evidence

Yrenn's RAG organ uses a node-graph topology where each pipeline stage (chunk, embed, upsert; retrieve, rerank, context_merge, citation, answer) is a typed node with an explicit input/output contract. The contract is part of the frozen `coregraph.io.v1`; pipelines composed against it can be replayed against historical events.
