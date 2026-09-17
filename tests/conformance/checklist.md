# Conformance Checklist

> If your system claims to implement the Cognitive RAG Architecture, this checklist is the minimum it must satisfy. The list is necessary, not sufficient — passing every item does not guarantee the architecture is correctly applied; failing any item guarantees it is not.

Mark each item ✅ / ❌ / N/A in your own conformance report. Where N/A, justify.

## Layer 1 — Perception

- [ ] Every event entering the system is normalized to a canonical `Event` shape before any other layer sees it.
- [ ] Event IDs are unique (UUID or equivalent collision-resistant identifier).
- [ ] Event timestamps are ISO 8601 in UTC.
- [ ] Layer 1 contains no decision logic about *what to do* with the event.
- [ ] Layer 1 performs no persistent writes (state writes belong to Memory).
- [ ] No periodic polling of file-backed IPC (D14 compliance).

## Layer 2 — Memory

- [ ] Episodic, Semantic, and Working memory are distinct sub-organs (separate stores or clearly separated namespaces).
- [ ] RAG retrieval queries the Semantic sub-organ specifically; it does not "search the audit log".
- [ ] Working memory has an explicit budget cap (e.g., line / token / cost).
- [ ] Budget overruns are observable as audit events, not silent truncation.
- [ ] Audit-store writes are append-only; in-place mutation is forbidden.

## Layer 3 — Reasoning

- [ ] Every recommendation carries an `evidence_summary` (abstract, not raw memory).
- [ ] Recommendations are typed records, not free-text "the agent decided to ...".
- [ ] Multi-agent disagreement has a documented arbitration protocol (council / vote / authority chain).
- [ ] Reasoning never performs side effects directly; it only proposes.

## Layer 4 — Action

- [ ] Every side effect passes through an arbitration organ before dispatch.
- [ ] Arbitration receives only `evidence_summary`, not raw memory.
- [ ] Arbitration outputs are PASS or BLOCK; modification of the recommendation is forbidden.
- [ ] BLOCK outcomes are recorded with reason; the would-be side effect is *not* dispatched.
- [ ] No code path exists that bypasses the arbitration organ "for performance".

## Layer 5 — Meta-cognition

- [ ] Drift detection runs against recommendation distributions and retrieval quality, not just latency.
- [ ] Model selection is dynamic at dispatch time (ModelEvolve compliance).
- [ ] Hard Gate refuses degraded primaries; Soft Fallback is logged.
- [ ] Promote-and-Retry on registry update; partial outputs from retired models are discarded, not merged.
- [ ] Audit observability is read-only; Meta-cognition does not mutate audit records.

## Disciplines

- [ ] **Frozen contract** declared with a date and version string; only additive changes since freeze.
- [ ] **D14**: every IPC artifact's write trigger is named (boot, reconnect, request, state-change). No "every N seconds" entries.
- [ ] **D17**: every IPC filename carries a source prefix; consumers reject unprefixed files.
- [ ] **ModelEvolve**: model dispatch is centralized; no hardcoded model identifiers in business logic.

## Governance

- [ ] Two co-equal authorities (Architect + Engineer) exist with documented scopes.
- [ ] ADRs require co-signature; single-signature ADRs are `Proposed`, not in force.
- [ ] Engineer holds categorical veto on the four documented triggers (RED tests, frozen-contract violation, arbitration bypass, RE Council critical).
- [ ] A lateral RE Council (or equivalent) performs cross-cutting audits independently.

## Cross-instance discipline (if applicable)

- [ ] Multiple AI instances coordinating on this system refuse cross-instance credential / endpoint / token requests.
- [ ] Identity-channel queries route to human authority, not peer instance.
- [ ] Frozen contract is binding on all participating instances simultaneously.

## Audit-trail integrity

- [ ] Audit events are HMAC-keyed (or equivalent tamper-evidence).
- [ ] Token values are never logged; only HMAC-prefix identifiers (16-char hex recommended).
- [ ] Append-only on disk; in-place mutation is a non-conformance.
- [ ] Audit replay can reconstruct any past decision from `evidence_summary` + `Recommendation` + `ActionRecord`.

## Post-reward overlay (PRAA) — if claimed

Skip this section unless the deployment claims Post-Reward / PRAA alignment (`docs/08_research/post_reward.md`). Cognitive RAG Architecture conformance does not require it; PRAA conformance does.

- [ ] No reward function sits on the Action dispatch path (metrics at Layer 5 are observations, not selectors).
- [ ] Maturity claims distinguish engineering-green (tests, node kinds, LOC) from live-safety evidence (verdicts actually emitted, features actually enabled).
- [ ] Flow-completion percentages are not reported as safety maturity.
- [ ] Constitutional veto paths exist, and their live-enabled state is disclosed (code-complete-but-disabled is reported as disabled).
- [ ] Each of the seven PRAA constraints is traceable to a spec home; none is "implemented as a prompt".
- [ ] Unattributed generation cannot become a Layer 4 PASS without an explicit policy that names the unattributed remainder.

## Reporting your conformance

If you publish a conformance report:

- Link this checklist (commit hash or DOI).
- Mark each item ✅ / ❌ / N/A with a one-line justification.
- Include the date and your system's version.
- Disclose any items where you intentionally diverge, with rationale.

There is no certification authority for this spec. Self-reported conformance is the only kind. Misreporting is a license violation under `NOTICE` §1 (attribution + sovereignty layer).
