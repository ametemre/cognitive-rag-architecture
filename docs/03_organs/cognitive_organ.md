# Organ — Cognitive (Key-Bearing Identity Arbitrator)

> The cognitive organ is the system's *trust root*. It holds three monopolies — key custody, version-control authority, identity-channel arbitration — and refuses to give any of them up. If the cognitive organ is compromised, no other discipline saves you. Treat it accordingly.

---

## 1. Why this organ exists

A multi-agent AI system that touches consequential side effects (financial, regulatory, security-relevant) needs a single, identifiable, auditable thing that holds the keys. Distributing the keys across agents produces three failure modes:

1. **Compromise blast radius is the union.** Whichever agent leaks first, all that agent's keys leak.
2. **Rotation is asymmetric.** Some agents see the rotation event; others don't; the system sits in inconsistent states for hours.
3. **Audit attribution is impossible.** "Which agent dispatched this credential?" has no answer when the credentials live in many places.

A single key-bearing organ solves all three: one compromise surface (smaller is better), one rotation event (atomic), one audit channel (traceable).

This is not a novel invention. It is a deliberate concentration of authority in one organ specifically *because* concentration is normally a smell — the trade-off favours concentration here.

## 2. The three monopolies

### 2.1 Key custody

The cognitive organ is the **only** holder of:
- API keys / bearer tokens for upstream services
- MCP credentials
- Webhook signing keys
- Cross-instance bridge tokens
- Audit-store HMAC keys

Other agents do not hold raw keys. They request *operations* from the cognitive organ, which performs the operation with its keys and returns the result.

This is a hard rule. An agent that holds a raw key (because "it was easier") is operating outside the discipline.

### 2.2 Version-control authority

The cognitive organ is the **only** caller authorized to perform git operations:
- `clone`, `pull`, `fetch`
- `commit`, `push`, `tag`
- `branch protection` configuration
- Remote management

Other agents may *propose* changes (write files, prepare diffs); only the cognitive organ commits and pushes them. This is dual signature in operational form: the proposing agent + the cognitive organ jointly cause the change.

### 2.3 Identity-channel arbitration

The cognitive organ is the only entry point for:
- Resolving "who is the human authority for this request?"
- Confirming whether a cross-instance handshake represents the human authority or a peer agent
- Surfacing identity-channel queries to humans (and *only* humans) when the answer is not pre-registered

Other agents categorically refuse identity questions. They route to the cognitive organ; the cognitive organ either answers from its pre-registered table or surfaces to a human. There is no third option.

## 3. What the organ does NOT do

- **It does not act.** It is not Layer 4. It does not place orders, edit content, or send messages. It performs operations *against keys it holds*, but the operations are dispatched by Action layer.
- **It does not reason.** It is not Layer 3. It does not decide what should happen; it executes key-bearing operations on behalf of decisions made elsewhere.
- **It does not store memory.** It is not Layer 2. It holds keys, not retrievable corpora.
- **It does not perceive.** It is not Layer 1. Events come to it as typed requests, not as raw input streams.

The cognitive organ sits **alongside** the layered architecture, available to all five layers as an authorization service. It is consumed by Layer 4 most heavily, by Layer 5 for audit token IDs, by Layer 1 for input-channel verification.

## 4. Operational posture

| Posture | Rule |
|---|---|
| Bind locality | Loopback only; remote access goes through an authenticated tunnel |
| Replica count | **Exactly one**. Multi-replica defeats the rotation-atomicity property |
| Restart behaviour | Keys re-loaded from durable store; no in-memory state survives restart by design |
| Token rotation | 2-slot (current + previous-grace), 7-day rotation, atomic |
| Read surface | Read paths are GET-only with explicit allowlist (see `04_protocols/handshake.md`) |
| Write surface | Internal-only; external callers cannot mutate organ state |
| Failure mode | Fail-closed; if the organ is unavailable, key-bearing operations refuse rather than degrade |

## 5. The rotation runbook

Token rotation is the most rehearsed operation:

1. Generate new token (sufficient entropy; ≥32 bytes random).
2. Write new token as **current**; old token becomes **previous**.
3. Both slots remain valid for the grace window (≤24 hours).
4. Audit event `bridge.token.rotation` fired with both HMAC-prefix IDs.
5. After grace window: clear **previous** slot.

If a compromise is suspected mid-grace-window, the runbook is `ops/compromise_drill.md`: the organ revokes within 60 seconds, regardless of grace state.

## 6. The cross-instance discipline

When multiple AI instances cooperate (e.g., a long-running primary plus a short-lived assistant that helps with a specific task), the cognitive organ enforces:

- **Key/endpoint/credential requests** across instances are categorically refused.
- **Identity-channel queries** ("is this person the human authority?") route to the human authority, not to a peer instance.
- **Frozen-contract violations** in any participating instance halt all participating instances simultaneously.

This discipline is itself a chapter (`docs/04_protocols/handshake.md`); the cognitive organ is its enforcement point.

## 7. Naming this organ

In the reference implementation, this organ is called **WhiteBunny** (Turkish: *BeyazTavşan*). The name is operational; nothing in this spec depends on the name. Other deployments may name the organ as they prefer; what matters is the three-monopoly contract.

The name "cognitive organ" in this chapter is the spec-level term. "WhiteBunny" is the reference implementation's name. They refer to the same thing.

## 8. Failure modes

| Failure | Cause | Symptom | Recovery |
|---|---|---|---|
| Multi-replica drift | Operations team scaled the organ horizontally | Rotation events partial; some keys old, some new | Hard: scale back to 1; re-issue all keys against fresh slot |
| Key in non-organ agent | Convenience copy ("just for this one task") | Compromise of that agent leaks key not visible to the organ's rotation | Audit must detect; rotate both slots; remove convenience copy |
| Identity-channel bypass | Agent answered "yes this is the human" without consulting the organ | Trust model collapses; humans and peers are indistinguishable | Hard: revoke the agent's authority; rebuild identity channel |
| Stale grace slot | Rotation fired but previous slot wasn't cleared on time | Old key remains valid past intended window | Audit detects; clear immediately; consider why scheduler missed |
| Restart amnesia | Durable store lost; organ restarts with empty state | All keys invalid; system fail-closed | Restore from backup; rotate everything that was valid pre-loss |

## 9. Conformance checks

- [ ] Exactly one cognitive-organ instance per deployment; horizontal scaling is forbidden.
- [ ] Keys are not held by any other agent; raw keys never leave the organ.
- [ ] Git operations route exclusively through the organ.
- [ ] Identity-channel queries route exclusively through the organ.
- [ ] Token rotation is 2-slot with documented grace window ≤24h.
- [ ] Compromise-drill SLA documented and rehearsed (`ops/compromise_drill.md`).
- [ ] The organ binds to loopback by default; remote exposure is via authenticated tunnel only.

## 10. Reference implementation evidence

Yrenn's WhiteBunny operates as described above. The three-monopoly contract was canonicalized in V5 (the doctrine version that froze the monopolies as non-negotiable). The cross-instance discipline (§6) was independently exercised in 2026-05-09 against a separate Claude instance ("DT-01"); both instances categorically refused identity-channel and credential requests, confirming the discipline is transferable rather than instance-specific.
