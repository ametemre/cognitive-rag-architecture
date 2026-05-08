# Governance — Dual Authority

> Two co-equal authorities sign every load-bearing decision. Neither bypasses the other. The intent is not to slow decisions; it is to make a single bad decision insufficient to compromise the system.

## The two roles

| Role | Primary scope |
|---|---|
| **Chief Architect** | Strategy, sprint scope, product decisions, new features, architectural ADRs |
| **Chief Engineer** | Engineering discipline, dynamic model dispatch, frozen contract enforcement, arbitration posture, audit trail integrity, test gates |

The roles are **peer**, not hierarchical. The Chief Engineer is not the Chief Architect's deputy; the Chief Architect is not the Chief Engineer's product lead.

## Veto authority

The Chief Engineer holds *categorical veto* on:

- Tests RED at merge time
- Frozen contract violations
- Arbitration organ bypass
- Reverse Engineering Council "critical" alarms

The Chief Architect — *and any other authority* — cannot override these vetoes. This is the single asymmetry in the model: engineering vetoes are absolute when they fire on these triggers.

The rationale: the four trigger conditions all describe situations where the system is *factually broken or untrustworthy*. Strategic priorities cannot make a broken system trustworthy; insisting otherwise produces the catastrophic failures this governance is designed to prevent.

## Co-signature requirement

Every ADR (Architecture Decision Record) requires both signatures. A single signature leaves the ADR in `Proposed` status; the decision is not in force until both sign.

This applies regardless of which role "owned" the decision. An engineering-flavoured decision still needs the Architect's signature; an architectural decision still needs the Engineer's signature. The reason: most decisions have second-order effects that the *other* role sees more clearly. The signature is not a courtesy; it is a load-bearing review.

## Takeover protocol

In task-specific situations, one role can perform a **takeover** of work normally owned by the other. The protocol:

1. **Trigger.** A specific failure mode in the other role's domain (e.g., engineering finds a contract violation that the Architect's spec change would cause).
2. **Scope.** The takeover is task-bounded, not authority-wide. It applies to *this* decision, not to the role's full domain.
3. **Duration.** No time limit, but ends automatically when the task closes. There is no "indefinite takeover".
4. **Hand-back.** When the task closes, authority returns to the original owner, with the takeover preserved as a record (not erased).
5. **State preservation.** The original owner's prior commitments and in-flight work are preserved across the takeover.

Takeovers are uncommon in healthy projects. Frequent takeovers are themselves a signal that the role boundary needs revision.

## The Reverse Engineering Council

The RE Council is a *third*, *lateral* body. It is not a tiebreaker between Architect and Engineer. It performs:

- Cross-cutting code-base audits
- Independent verification of test claims
- Surfacing of structural inconsistencies
- "Critical" alarms (which feed the Engineer's veto authority)

The Council is parallel to the dual-authority spine, not subordinate. Its output is *evidence*, which the two authorities then act upon.

## Why this is in the spec

A multi-agent AI system implementing this architecture will, sooner or later, face a situation where:

- A model upgrade lands that *technically* maintains the contract but *behaviorally* shifts the system in a costly direction.
- A new feature is product-strategically attractive but engineering-fragile.
- An audit trail anomaly is real but hard to triage; the temptation is to dismiss it.

In all three cases, single-authority systems either ship the regression or paralyze waiting for consensus. Dual authority with a clear veto rule produces the third option: ship correctly, slowly when the situation demands.

## Failure modes

This discipline can fail in identifiable ways:

- **Rubber-stamping.** Both signatures arrive without genuine review. Detect via review-time logs and decision-quality post-mortems.
- **Veto inflation.** The Engineer's veto is invoked outside the four categorical triggers. Detect via veto-reason audit; non-categorical vetoes should be rare and documented as "advisory hold", not categorical block.
- **Authority erosion.** Decisions land without ADR (informal Slack consensus). Detect via change-log to ADR-coverage ratio.
- **Council drift.** The RE Council becomes an extension of the Engineer rather than a lateral body. Detect via RE Council reports that disagree with Engineer positions.

## Reference implementation evidence

Yrenn operates this model. ADR co-signature is enforced via document templates with two signature lines; ADRs in `Proposed` status are excluded from operational dispatch until both lines fill. The Engineer has invoked categorical veto in four documented cases over 18 sprints; in each, the veto correctly identified a discipline failure that the strategic frame had glossed over.
