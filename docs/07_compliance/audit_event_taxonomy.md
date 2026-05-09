# Compliance — Audit Event Taxonomy

> Audit is load-bearing. If the taxonomy is loose, the audit is decorative; if it is rigid, the audit is queryable. This chapter defines the minimum vocabulary a compliant system must support.

---

## 1. Universal record envelope

Every audit event, regardless of category, carries this envelope:

```
AuditEvent {
  event_id:      UUID            // unique per record
  event_type:    enum<string>    // see §2
  ts_iso:        ISO8601 UTC
  actor:         string          // who/what produced the action being audited
  bridge_origin: string          // for cross-instance events; "internal" otherwise
  hmac_token_id: string          // HMAC(audit_key, bearer_token)[:16] hex, or "anon"
  payload_size:  uint64          // bytes; payload contents are NOT logged
  schema_version: string         // e.g. "audit.v1"
}
```

**HMAC token IDs only.** Token *values* never appear in audit. The 16-char hex prefix is enough for rainbow-defended correlation, not enough for replay.

**Payload size, not payload.** The auditor needs to know "a 4KB body went out", not "this is what was in the body". Logging the body creates an IP leak surface as wide as the audit itself.

## 2. Event-type taxonomy (minimum set)

| Category | Event types | Rationale |
|---|---|---|
| **Recommendation** | `recommendation.proposed`, `recommendation.budget_overrun` | Layer 3 → Layer 4 boundary |
| **Arbitration** | `arbitration.pass`, `arbitration.block` | Layer 4 internal; one per Recommendation |
| **Action** | `action.dispatched`, `action.failed`, `action.refused` | Layer 4 → external |
| **Drift / model** | `model.dispatch.primary`, `model.dispatch.fallback`, `model.upgrade.promote_and_retry` | Layer 5 (Meta-cognition) |
| **Bridge / cross-instance** | `bridge.request`, `bridge.unauthorized`, `bridge.rate_limit`, `bridge.allowlist_drift`, `bridge.remote_disabled` | Cross-instance discipline |
| **Memory** | `memory.budget.exceeded`, `memory.compaction.triggered` | Layer 2 (Working memory budget) |
| **Discipline** | `discipline.d14.violation`, `discipline.d17.violation`, `discipline.frozen_contract.breach_attempt` | Surfaced by static checks; never silently fixed |

A system may **add** event types (the enum is open). It may not **remove** the minimum set above and still claim conformance.

## 3. Append-only contract

- Every record is written exactly once.
- In-place mutation is forbidden (no UPDATEs).
- Soft-delete via tombstone is allowed *if* the tombstone is itself an append-only record referencing the original `event_id`.
- The store's clock is monotone; if upstream provides a non-monotone timestamp, the auditor records both `received_ts` and the upstream `ts_iso`.

## 4. Tamper evidence

Append-only is necessary; it is not sufficient. A compliant audit store also provides at least one of:

| Mechanism | What it gives | Cost |
|---|---|---|
| **Per-record HMAC chain** (each record's HMAC includes the previous record's HMAC) | O(n) replay verifies the chain; tamper detection on any single record | Read amplification on verification |
| **Periodic Merkle root** (snapshot every N records, root signed) | Cheaper verification; coarser tamper detection | Snapshot cadence is a tunable; mis-tuning lets short-window tampering hide |
| **External witness** (e.g., transparency log, blockchain anchor, signed root in a separate store) | Tamper detection survives store compromise | Operational dependency on external system |

The choice is deployment-specific. The conformance requirement is that *one* of them is in place; "we trust our database" is not a compliant posture.

## 5. Rotation behaviour

When a token rotates (per `ops/rotation_runbook.md`):

- The HMAC token ID computed against the **new** key changes for events written after the rotation.
- The HMAC for events written before the rotation is preserved as written; do not retroactively recompute.
- The rotation itself is an audit event: `bridge.token.rotation`. It carries the old token ID and the new token ID (both HMAC prefixes; never the token values themselves).

## 6. Redaction in transit

Audit records may flow across instance boundaries (e.g., a public-surface bridge forwarding a redacted view of recent audit to an external observability system). When they do:

- **Heimdal-domain fields** (`evidence_summary`, `arbitration_reason`) are replaced with `[REDACTED:heimdal]` before egress.
- **Broker-account patterns** (`mt[45]_yrenn_account_*`, login fields, server fields) are stripped.
- **Secret-substring keys** (`secret`, `key`, `token`, `password`, `bearer`, `api_key`) on dict keys produce value redaction.
- **URL query secrets** (`?token=`, `?api_key=`) are stripped from query strings.
- **Embedded base64** that decodes to secret-indicators is replaced with `[REDACTED:embedded_encoded_secret]`.

The internal record stays intact; only the egress copy is redacted. See `ops/deployment.md` §"Cross-instance bridge proxy" for the implementation pattern.

## 7. Retention

- Internal audit: retain at least 1 year. Shorter retention loses the ability to investigate slow-emerging compromise patterns.
- Egress / observability mirror: retain only as long as needed for the observability use case; never the long-term store.
- Deletion: tombstone, not erase. A compliant store can answer "this record existed but was deleted" with the deletion timestamp.

## 8. Forbidden in audit

- Token values (use HMAC prefix only)
- Raw memory contents
- Raw event payload (size only)
- User-identifiable strings beyond what the event semantics require
- Implementation-internal stack traces (those belong in error logs, not audit)

## 9. Conformance checks

- [ ] Every event carries the §1 envelope, including `hmac_token_id` and `schema_version`.
- [ ] The minimum event-type set (§2) is implemented and surfaced.
- [ ] Append-only is enforced at the storage layer, not just by convention.
- [ ] At least one tamper-evidence mechanism (§4) is operational.
- [ ] Egress redaction (§6) is applied before audit records leave the trust boundary.
- [ ] Token rotation events (§5) are themselves audit events.
- [ ] Retention policy is documented and enforced.
