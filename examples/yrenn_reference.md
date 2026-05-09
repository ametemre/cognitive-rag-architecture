# Worked Example — A Cognitive RAG System in Operation

> A sanitized walkthrough of how the reference implementation (Yrenn) operates one cycle of the architecture. Concrete enough to be useful; abstract enough to leak no operational artifact (broker accounts, keys, hostnames, strategy parameters).

---

## 1. The scenario (abstract)

A system that:

- Receives market-event signals from upstream feeds (`trigger.signal.candle_closed`).
- Combines them with a long-running conversation in which a human operator collaborates with a primary AI agent.
- Produces an action proposal (e.g., `OrderIntent`) that goes through arbitration before any side effect.
- Audits every step.

Specific instrument names, broker identifiers, and account numbers are out of scope. The shape of the cycle is in scope.

## 2. One cycle, end to end

### 2.1 Layer 1 — Perception

A signal arrives. Layer 1 normalizes it to a canonical Event:

```
Event {
  id:      "<UUID>",
  type:    "signal.candle_closed",
  source:  "<upstream-feed-id>",
  ts:      "2026-05-09T14:00:00Z",
  payload: {
    instrument_class: "<asset-class-tag>",     // e.g. "fx_pair"
    timeframe:        "1h",
    ohlc:             {open, high, low, close, volume}
  }
}
```

The raw broker-shaped artifact (specific symbol code, account number, server name) is **not** in `payload`. Layer 1 has stripped those during normalization. They live in a separate session-scoped envelope that Reasoning can consult when it needs to, via a typed `data.episodic.query` node — never via raw payload.

### 2.2 Layer 2 — Memory

The Event is appended to Episodic memory, keyed by `id` and `ts`.

A `data.retrieve` query goes to Working memory: "what is the current state of the conversation that this signal might affect?". Returns a typed `ContextWindow`.

If the conversation has previously surfaced specs or strategy guidance, a `rag.retrieve → rag.rerank → rag.context_merge` chain pulls relevant chunks. The chunks are tagged by source; `mt5_yrenn_*` and `mt4_yrenn_*` prefixes ensure no cross-source mixing (D17 in operational form).

The Working memory budget is checked: `line_budget_max=6000` is the hard cap; compaction triggers if used budget exits the `[2500, 4200]` window.

### 2.3 Layer 3 — Reasoning

A council of agents (LLM, possibly more than one) receives:
- the Event,
- the retrieved memory,
- the merged context,
- the citation map.

They produce a `Recommendation`:

```
Recommendation {
  intent:           "order.place",
  payload:          { /* abstract; no specific account/strategy */ },
  evidence_summary: "Signal A in context B; precedent C cited in chunks [...]",
  confidence:       0.78,
  alternatives:     [{intent: "order.skip", reason_skipped: "confidence above threshold"}],
  budget_used:      {tokens: 3400, latency_ms: 2100, cost_usd: 0.018}
}
```

Note `evidence_summary` is **abstract**. It does not carry raw memory. This is the contract with the arbitration organ.

### 2.4 Layer 4 — Action

The `Recommendation` flows to the arbitration organ (`Heimdal` in the implementation). Heimdal sees only `evidence_summary`, never the raw memory.

Heimdal evaluates:
- Whitelist check: is this `intent` admissible on this path?
- Confidence check: does it clear the configured threshold?
- Budget check: did the Reasoning layer respect its budget?
- Recent-history check: are we within rate limits for this path?

Outcome: `PASS`. An audit event records the decision with the evidence_summary snapshot. The side effect dispatches.

If outcome had been `BLOCK`:
- The audit event would carry `reason: "needs_revision"` (or "policy_block", etc.).
- Control returns to Reasoning with the reason.
- The `Recommendation` would be discarded; Reasoning would produce a new one (or refuse).

Note: even on PASS, Heimdal does not modify the Recommendation. PASS means "dispatch as-is or refuse".

### 2.5 Layer 5 — Meta-cognition

Throughout the cycle:
- Drift detector compares this cycle's confidence distribution against historical baseline.
- ModelEvolve dispatcher logged the LLM model used at the agent step; if the dispatch table updated mid-cycle, Promote-and-Retry would have fired.
- Audit observability dashboard (read-only mirror) reflects the cycle's events with redaction.

If drift is detected over multiple cycles, Meta-cognition surfaces an alert to the dual-authority spine. The alert is *evidence*; the authorities decide whether to upgrade the model dispatch table, retune retrieval, or accept the drift.

## 3. The audit trail of this cycle

A compliant audit log for this cycle contains, in order:

```
event_id  ts_iso                    event_type                          actor       hmac_token_id
────────────────────────────────────────────────────────────────────────────────────────────────────
e1        2026-05-09T14:00:00Z      perception.event_received            <upstream>  anon
e2        2026-05-09T14:00:00.1Z    memory.episodic.append               core        0123456789abcdef
e3        2026-05-09T14:00:00.4Z    rag.retrieve                         core        0123456789abcdef
e4        2026-05-09T14:00:00.5Z    rag.rerank                           core        0123456789abcdef
e5        2026-05-09T14:00:00.6Z    rag.context_merge                    core        0123456789abcdef
e6        2026-05-09T14:00:00.7Z    rag.citation                         core        0123456789abcdef
e7        2026-05-09T14:00:02.8Z    agent.llm.dispatch.primary           core        0123456789abcdef
e8        2026-05-09T14:00:02.9Z    recommendation.proposed              core        0123456789abcdef
e9        2026-05-09T14:00:03.0Z    arbitration.pass                     heimdal     0123456789abcdef
e10       2026-05-09T14:00:03.1Z    action.dispatched                    core        0123456789abcdef
e11       2026-05-09T14:00:03.2Z    output.response                      core        0123456789abcdef
```

The HMAC token-id is the same across one cycle (one bearer token, one operator session). Token *values* are not in the log; only the 16-char HMAC prefix.

## 4. What this example deliberately does NOT show

- **Specific instrument symbols.** Stripped at Layer 1.
- **Account numbers, server names, login credentials.** Held in the cognitive organ; never appear in flow context.
- **Specific strategy thresholds.** A real `confidence: 0.78` is not a strategy parameter; it is a sample value for illustration.
- **Tool credentials.** API keys, MCP tokens, webhook signing keys. The cognitive organ holds them; the cycle does not see them.
- **Bridge / tunnel hostnames.** Operational details, not architectural.

This is the **Yrenn IP koruma sınırı** at work. The architecture is fully described; the *deployment* is opaque on purpose.

## 5. What you can do with this example

- **Map your own deployment** to the same shape and check conformance.
- **Construct test fixtures** that exercise the same cycle with synthetic events.
- **Review the audit-trail shape** against your own; if your audit doesn't reconstruct the cycle this cleanly, the audit needs work.
- **Compare to your favourite RAG-as-system architecture** and notice what is missing in that architecture: Episodic memory separate from Semantic; arbitration organ separate from Reasoning; budget contract on Working memory; HMAC-keyed audit.

## 6. A note on the boring property

A correctly-implemented cycle is *boring*. Nothing surprises. Each layer does its declared job. The audit reads cleanly. The arbitration's PASS or BLOCK is justifiable by the evidence_summary alone.

If the cycle is exciting, something is wrong: an agent reached past its layer, an arbitration was bypassed for a "fast path", a memory stage produced an inexplicable retrieval. Excitement in a Cognitive RAG system is the failure-mode signal — the discipline is to make boring the normal state.
