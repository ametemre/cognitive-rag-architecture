# Ops — Compromise Drill (<60-second revocation playbook)

> When a token is suspected compromised, the system must revoke within 60 seconds and produce an audit trail of the revocation. This is the playbook. Rehearse it.

---

## 1. Triggers

Suspect a compromise when:

- A bridge audit event shows authenticated access from an unexpected origin.
- A peer instance reports a token they should not have.
- An internal review surfaces a key checked into a code path that should not hold raw keys.
- Allowlist-drift detection fires (`whitebunny_mcp.md` §5).
- A monitoring system signals abnormal traffic against the cognitive organ or bridge proxy.

Not all triggers are real compromises. The drill assumes "compromise until cleared" — false positives are tolerated; false negatives are not.

## 2. The 60-second clock

The clock starts when the operator initiates the drill. The clock stops when the compromised token is provably unable to authenticate any new request. The window must be ≤60 seconds.

The discipline isn't a marketing number — it is the time during which an attacker holding a leaked token can extract data or trigger actions. Above 60 seconds, the blast radius depends on the organ's read surface; below 60 seconds, the blast radius is bounded by what the attacker did *before* you noticed.

## 3. The drill steps

```
T+0s  ────  Operator declares COMPROMISE-SUSPECTED on a token-id (HMAC prefix)
            ↓
T+5s  ────  Cognitive organ marks BOTH slots (current + previous) as REVOKED
            (in-memory; persistent store updated immediately after)
            ↓
T+10s ────  Bridge proxy reads revocation; subsequent requests with revoked
            token return 401 + audit event "bridge.token.revoked_after_compromise"
            ↓
T+15s ────  Persistent audit record written; revocation propagates to any
            replicas (read-only mirrors)
            ↓
T+30s ────  Operator confirms revocation by sending a probe request with the
            revoked token; expects 401 + audit. If 200 returns, the drill failed.
            ↓
T+45s ────  Operator generates fresh tokens (≥32 bytes random) and writes them
            into the new "current" slot. Previous slot remains REVOKED, not
            populated, until the post-drill review.
            ↓
T+60s ────  Drill closure: operator records (a) original token id (HMAC),
            (b) revocation timestamp, (c) probe-confirmation timestamp,
            (d) the new token id. All in append-only audit.
```

Steps 1-3 are automated. Steps 4-6 are operator-driven but follow the script verbatim.

## 4. What the drill does NOT do

- **It does not decide whether the compromise was real.** The drill assumes compromise; the post-mortem decides.
- **It does not preserve the suspect token "for forensics".** The token is revoked; what the operator preserves is the *audit record* of the token's history, which is sufficient.
- **It does not gracefully degrade.** Revocation is binary; there is no "downgrade-to-read-only". A compromised token is suspect, full stop.
- **It does not cascade.** Revoking one token does not auto-revoke others. Cascading is a post-mortem decision, not a drill step.

## 5. Post-drill review

Within 24 hours of the drill:

1. **Audit replay.** Reconstruct what the suspect token did between its issuance and its revocation. The HMAC token-id makes correlation tractable.
2. **Blast radius assessment.** What read paths were exercised? What write paths (in deployments where write paths exist)? What audit events were produced?
3. **Containment check.** Are other tokens issued at the same time / on the same channel / for the same actor potentially compromised? Cascade if yes.
4. **Root cause.** Where did the leak originate? Code path that should not have held a raw key (`cognitive_organ.md` §1)? Configuration error (`deployment.md` §6 multi-replica)? Exfiltration via an audit egress mirror (`audit_event_taxonomy.md` §6 redaction failure)?
5. **Discipline correction.** Update the relevant discipline (D14 / D17 / ModelEvolve / dual authority / cross-instance) if the root cause exposed a gap.
6. **Doctrine review.** If multiple drills have rehearsed the same root cause, the discipline itself needs a structural fix, not another drill.

The post-mortem is itself an artifact (a versioned report); it is not a Slack message.

## 6. Drill failure modes

| Failure | Cause | Recovery |
|---|---|---|
| Probe still returns 200 at T+30s | Revocation didn't propagate; e.g., multi-replica organ | Hard: scale to 1; re-issue all tokens; investigate why |
| New token created but old one still valid | Slot logic swapped instead of revoked | Code fix; rerun drill |
| Audit record missing for revocation | Audit-store was unavailable during drill | Critical: the drill produced no record; treat as full compromise; rebuild audit chain |
| Drill takes >60s | Clock wasn't started, or operator hesitated | Practice. The drill is a muscle-memory protocol, not a thoughtful exercise. |

## 7. Practice cadence

Drill in non-production at least monthly. Drill in production at least quarterly with a coordinated test token (not a real one). A team that has not drilled in six months should assume their drill works, and accept the consequence when it doesn't.

## 8. Conformance checks

- [ ] Revocation can complete within 60 seconds end-to-end.
- [ ] Probe-confirmation is part of the drill (revocation is *verified*, not assumed).
- [ ] Audit records exist for every step.
- [ ] Post-drill review is durable artifact, not transient communication.
- [ ] Drill cadence is documented and adhered to.

## 9. Worked example (anonymized)

A reference deployment surfaces an audit anomaly: a bridge token with HMAC-id `0123456789abcdef` is making requests from an origin not in the expected set. Operator initiates drill at T+0. By T+5 both slots are revoked. By T+10 the bridge proxy returns 401 for that token. By T+30 the operator probes and confirms. By T+45 a new token is issued under a new HMAC prefix. The drill closes at T+58.

Post-mortem at T+24h reveals the original token had been pasted into a chat transcript by an automation tool that was supposed to log only the HMAC prefix. Discipline correction: the chat-log redactor's regex was widened to catch the literal token format. No further compromise; the system continues operating.

The drill worked. The discipline gap that allowed the leak in the first place is what the post-mortem fixes.
