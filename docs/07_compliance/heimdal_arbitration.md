# Compliance — Arbitration Organ ("Heimdal" pattern)

> The arbitration organ is the **last** authority before any side effect leaves the system. This chapter defines its inputs, outputs, posture, and the public-surface variant.

---

## 1. Where it sits

The arbitration organ lives at Layer 4 (Action), between a Reasoning-layer `Recommendation` and the actual side-effect dispatch. It does not sit at Layer 1 (input gating) — input gating is a different concern with different failure modes (see `02_architecture.md` §10).

```
Reasoning (Layer 3)              Action (Layer 4)
                                 ┌──────────────────────┐
  Recommendation ────────────────│  Arbitration Organ   │
  (with evidence_summary)        │   PASS │ BLOCK       │
                                 └──────────┬───────────┘
                                            │
                                  PASS ─────┴──────► dispatch side effect
                                  BLOCK ───────────► record + halt
```

## 2. What it receives

The arbitration organ receives **only**:

- `Recommendation.intent` (string — what the system wants to do)
- `Recommendation.evidence_summary` (abstract, not raw memory)
- `Recommendation.confidence` (float [0,1])
- `Recommendation.budget_used` (tokens / latency / cost)

It does **not** receive:

- Raw memory contents
- Raw event payload
- The agent topology that produced the recommendation
- User identity (unless explicitly summarized into evidence)

This minimal interface is non-negotiable. Giving the arbitration organ raw memory creates a sink for IP leak and a blast radius the organ cannot reason about.

## 3. What it returns

```
ArbitrationDecision {
  outcome:         "PASS" | "BLOCK"
  reason:          string  (machine-readable category + human-readable note)
  audit_ref:       UUID    (links to audit-store record)
}
```

It cannot:
- Modify the recommendation
- Return a "PASS-with-edits" outcome
- Return more than one outcome per recommendation
- Re-decide after the dispatch starts

If the arbitration organ thinks the recommendation is wrong but recoverable, the answer is **BLOCK with reason = "needs_revision"**, returning control to Reasoning. Silent edit is forbidden.

## 4. Internal posture (sovereign organ surface)

The full arbitration capability operates inside the sovereign organ surface (the seven-path gate in the reference implementation: `strategy/run`, `strategy/from-gcp`, `execute`, `flow_dispatch`, `white_rabbit_second_run`, `manual_order`, `position_protection`). On these paths:

- Default = **whitelist-driven**. A path not whitelisted is BLOCK.
- Every PASS produces an audit record with the evidence summary.
- BLOCK records carry the rejection category for trend analysis.

This posture is the strict form. It exists because side effects on these paths are financially or operationally consequential.

## 5. Public surface posture

The public-facing surface (a published spec, a published artifact, a token-gated observability endpoint) carries a different posture, because the trade-offs are different:

- An empty repo (default-BLOCK on all paths) looks dead and discourages legitimate readers.
- A fully-permissive repo invites adversarial probing of paths that should not exist.

The recommended public-surface posture is **hybrid**:

| Surface | Posture | Rationale |
|---|---|---|
| Read paths (clone, view spec, fetch tag, download release) | **Permissive + audited** | Legitimate readers need frictionless access; audit captures who/when |
| Write paths (PR merge, issue label, secret rotate, branch protection change) | **BLOCK + explicit whitelist** | High consequence; explicit admit per path |
| Initial release | **Write surface = ∅** | Zero write paths admitted on day one; expand by sprint |

This hybrid keeps the early-exposure risk at zero while keeping the read surface alive enough that the project does not appear abandoned.

## 6. Expansion rule (post-release)

The write surface is expanded **one path per sprint**, each path requiring its own ADR and dual signature. The expansion sequence (recommended):

1. **Issue / discussion creation.** Lowest write consequence; spam risk visible.
2. **PR submission (without merge).** Allows external visibility of contribution intent; merge still admitted.
3. **PR merge under sovereign organ review.** First real external contribution path; activates the dual-signature governance for non-internal authors.

Each expansion is reversible — the path can be re-BLOCKed if abuse emerges. None of them is reversible *retroactively* against contributions that already landed; treat each merge as committed.

## 7. Audit interaction

Every arbitration decision (PASS or BLOCK) writes to the append-only audit store with:

- `arbitration_decision_id`
- `recommendation_id` (forward link)
- `outcome` and `reason`
- `evidence_summary` snapshot (the abstract, not raw memory)
- `ts_iso`, `bridge_origin`, `path`, `actor`

Audit records are **HMAC-keyed**. Token values are never logged; only HMAC-SHA256(audit_key, token)[:16] hex prefixes. This protects against rainbow-table reconstruction if the audit log itself leaks.

See [audit_event_taxonomy.md](audit_event_taxonomy.md) for the full event shape.

## 8. What this organ is *not*

- **Not a content filter.** Content safety on input belongs at Layer 1 (Perception). The arbitration organ evaluates *proposed actions*, not raw text.
- **Not a feature flag.** A feature flag controls *which code path runs*. The arbitration organ evaluates *whether a chosen action should occur*. Conflating the two produces undebuggable outcomes.
- **Not the only authority.** It is the *last* authority on a specific recommendation. Architectural authority belongs to the dual-signature governance ([dual_authority.md](../06_governance/dual_authority.md)); the arbitration organ enforces the policy authority sets.

## 9. Reference implementation evidence

Yrenn implements this organ as the "Heimdal" gate. It currently operates only on the seven internal paths (sovereign organ surface). The public-surface variant described in §5 is in design under D4 ADR (`docs/adr/D4_heimdal_public_posture.md` in the implementation repo). The public release is expected to launch with hybrid posture and write surface = ∅.

## 10. Conformance checks

A system implementing this organ should satisfy:

- [ ] Arbitration receives only the abstract recommendation interface (§2), never raw memory.
- [ ] PASS/BLOCK is binary; no "PASS-with-edits" path exists in code.
- [ ] Every decision produces an audit record with HMAC-keyed token IDs.
- [ ] Write paths on the public surface (if any) are explicitly whitelisted; default is BLOCK.
- [ ] No code path bypasses the organ "for performance" or "for the legacy flow".

A failure on any of the above is a non-conformance, not a deferred improvement.
