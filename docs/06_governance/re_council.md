# Governance — Reverse Engineering Council

> A lateral audit body, parallel to the dual-signature spine. Its job is to surface structural problems that neither authority would catch from inside their own scope. Its output is *evidence*; the two authorities decide what to do with it.

---

## 1. Why this body exists

Dual signature catches policy disagreements between the two authorities. It does not catch:

- Code structure inconsistencies that have drifted across many merges.
- Disciplines that are nominally in place but have informal exceptions accumulating.
- Cross-cutting failure modes that span domains neither authority owns directly.
- "Things that should not be possible to happen" actually happening.

A body whose job is to look at the system *sideways*, without operational responsibility for shipping, catches these. The Council exists because perpendicular review is a different cognitive mode than line-of-authority review.

## 2. The lateral position

```
            [Chief Architect] ◀──── dual signature ────▶ [Chief Engineer]
                    │                                          │
                    │              (governance spine)           │
                    └──────────────┬──────────────────────────┘
                                   │
                                   │ evidence (not authority)
                                   │
                            ┌──────┴───────┐
                            │  RE Council  │
                            └──────────────┘
                                   │
                            (cross-cutting audit)
```

The Council is **not subordinate** to either authority. It is also not a tiebreaker between them. It produces *evidence*; the two authorities act on it.

## 3. Composition (recommended)

The Council has members covering different perpendicular slices:

| Slice | Member type | What they look at |
|---|---|---|
| Source-language specialists | One per primary language in the codebase | Cross-file consistency, dependency graph, dead code |
| Operational specialist | Deployment / system-administration | Boot order, service interaction, file-IPC patterns |
| Test specialist | Test coverage / test design | Where tests assert, where they are silent |
| Memory / state specialist | Persistence / state management | Mutable surfaces, consistency boundaries |
| Discipline curator | Doctrine reader | Whether the spec matches the code, with a bias toward "where does it not?" |

The exact roster is deployment-specific. The principle is **breadth across slices, not depth in any single slice** — depth is the line authorities' job.

## 4. The "critical" alarm

The Council can raise three alarm levels:

| Level | Meaning | Authority impact |
|---|---|---|
| **Note** | Observation worth recording; no action required | Logged in Council's report |
| **Concern** | Structural pattern that may produce a future failure | Authorities review at next sprint boundary |
| **Critical** | Live or imminent discipline failure (frozen contract, audit integrity, arbitration bypass) | Triggers Chief Engineer's categorical veto authority |

The "critical" alarm is the load-bearing one. It is the only Council output that can directly halt operations without going through the dual-signature spine. This is intentional: structural live failures cannot wait for a sprint review.

## 5. What the Council does NOT do

- **It does not ship code.** Council members may also be specialists who ship code; their Council role is read-only.
- **It does not arbitrate between Architect and Engineer.** Disagreements between the two authorities are resolved by them, possibly informed by Council evidence, but not adjudicated by the Council.
- **It does not own a backlog.** The authorities own backlogs; the Council surfaces inputs to backlogs.
- **It does not substitute for the test gates.** Tests run on every change; the Council surfaces patterns that tests don't catch.

## 6. Cadence

The Council is **always-on by event**. It does not run on a schedule (that would create polling-style behaviour, contrary to D14 in operational form). It runs:

- on a major refactor proposal,
- on cross-cutting failures (boot anomalies, audit gaps),
- on discipline drift suspicion (a discipline that has accumulated three or more nominal-exception cases),
- on a release candidate before public exposure,
- on request from either authority.

## 7. Output format

Each Council session produces:

```
ReverseEngineeringReport {
  session_id:        UUID
  trigger:           string             // what initiated this session
  members:           [member_id]
  findings:          [Finding]
  alarm_level:       "note" | "concern" | "critical"
  evidence_links:    [path-or-commit-hash]
}

Finding {
  finding_id:        UUID
  category:          "structure" | "discipline-drift" | "audit-gap" | "test-blindspot"
  description:       string
  evidence:          [path-or-commit-hash]
  proposed_action:   string  // optional; the authorities decide
}
```

The report is durable; the authorities reference it in subsequent ADRs.

## 8. The session protocol

A Council session:

1. **Trigger event recorded.** Why this session is convening.
2. **Members briefed.** Each member receives the trigger context and the slice they are looking at.
3. **Independent investigation.** Members do not coordinate during investigation. Coordination compresses findings; independence preserves blind-spot diversity.
4. **Findings consolidated.** A round-table (or asynchronous equivalent) merges findings. Duplicates are noted, not suppressed.
5. **Alarm level set.** Critical alarms require explicit consensus; Concern and Note can be set by any member.
6. **Report delivered.** To both authorities simultaneously; no preferential channel.

Step 3 is the most often violated step in practice. Coordinating early to "save time" is the discipline failure.

## 9. Conformance checks

- [ ] The Council exists as a named body with documented membership.
- [ ] Council reports are versioned and durable.
- [ ] Critical alarms can trigger the Chief Engineer's categorical veto.
- [ ] Council members do not coordinate during investigation (§8 step 3).
- [ ] Council does not own backlog or shipping authority.

## 10. Reference implementation evidence

Yrenn's RE Council has seven members (one per primary language layer plus one operational specialist). It has produced multiple "concern" findings that have led to subsequent ADRs and discipline hardening (D14, D17 both originated in Council findings before being canonicalized as disciplines). The "critical" alarm has been fired and acted upon a small number of times; in each case the system was paused, the finding was investigated, and the discipline was either confirmed or revised.
