# Ops — Token Rotation Runbook (7-day, 2-slot)

> Routine token rotation. Distinct from compromise revocation (`compromise_drill.md`). The two are **different operations** — rotation is calm, scheduled, and auditable; revocation is urgent and absorbed into a 60-second drill.

---

## 1. The two-slot model

The cognitive organ holds, per token-id:

| Slot | Role |
|---|---|
| **current** | The active token; new requests authenticate against this |
| **previous** | Grace-window token; existing in-flight requests authenticate against this |

Both slots are valid during the grace window. After the window closes, only `current` is valid; `previous` is cleared.

The two-slot model exists because:

- A clean rotation requires a window during which old and new tokens both work.
- A "switch atomically and pray nothing was in flight" rotation produces sporadic 401s during the swap.
- The grace slot is *not* a "fallback" — it is a transitional artifact, cleared on schedule.

## 2. The 7-day cadence

Rotation occurs every **7 days**. The cadence is:

| Day | Action |
|---|---|
| Day 0 | Generate new token; promote it to `current`; demote old to `previous` |
| Day 0 → +24h | Grace window; both slots valid |
| Day +24h | Clear `previous` slot |
| Day 7 | Repeat |

The 7-day interval is short enough that a leaked token has bounded value (a leaked Day-0 token is invalid by Day 7), and long enough that the operational overhead is tolerable.

The 24-hour grace window is short enough that an attacker holding the previous token has bounded action time, and long enough that legitimate long-running operations clear cleanly.

## 3. The runbook steps

```
T+0    ────  Generate new token: ≥32 bytes from secure random source
              (the cognitive organ exposes an `keys.rotate` tool that does this)
              ↓
T+1s   ────  Write new token to `current` slot
              Old `current` becomes `previous`
              Old `previous` (if present) is OVERWRITTEN, not preserved
              ↓
T+2s   ────  Audit event "bridge.token.rotation" emitted with:
              - old_hmac_id (16-char HMAC prefix; never the token value)
              - new_hmac_id (16-char HMAC prefix; never the token value)
              - rotation_reason: "scheduled"
              - ts_iso
              ↓
T+0…+24h ─── Grace window
              Both slots valid; bridge logs "rotation_in_grace" warning when
              previous slot is exercised (visibility into late clients)
              ↓
T+24h  ────  Scheduler clears `previous` slot (atomic)
              Audit event "bridge.token.rotation_grace_closed" emitted
              ↓
T+7d   ────  Repeat from T+0
```

## 4. The "previous" slot is not a fallback

A common misuse: leaving the previous slot populated indefinitely as a "fallback for clients that haven't updated yet". This is wrong:

- It defeats the bounded-value property of rotation (an attacker holding the previous token has indefinite action time).
- It hides client breakage (a client still using the previous token after the grace window is broken; surfacing the breakage is the point).
- It complicates audit (which token is "real" at any moment?).

The previous slot is cleared on schedule. Clients that miss the rotation get 401 and re-authenticate. That is the design.

## 5. Coordination with downstream

If the deployment has external clients (peer instances, cookbook examples, CI systems), rotation requires:

1. **Pre-rotation broadcast.** 24h before T+0, notify clients that rotation will occur.
2. **Token delivery channel.** Each client has a documented channel for receiving the new token (typically: client requests it from the cognitive organ via an authenticated retrieval tool).
3. **Grace-window monitoring.** During the grace window, observe how many clients are still on previous; if many, investigate before next rotation.
4. **Post-grace cleanup.** Clients that did not transition within grace get 401; their operator is contacted; the rotation discipline is maintained, not relaxed.

## 6. What to do if rotation fails

| Failure | Recovery |
|---|---|
| New token generation fails (RNG unavailable) | Halt rotation; do not proceed with weak entropy; investigate; rotation can wait |
| Audit event not written | Critical: revocation is unverifiable; treat as compromise drill (see `compromise_drill.md`) |
| Multiple replicas of cognitive organ disagree on slots | The deployment is non-conformant (`deployment.md` §6); halt rotation; reduce to 1 replica before retrying |
| Grace window exceeds 24h | Investigate why scheduler didn't clear; manually clear; root-cause the scheduler |
| Client reports 401 after grace window | The client is broken; do not extend the grace window; fix the client |

## 7. Difference from compromise drill

| Property | Rotation | Compromise drill |
|---|---|---|
| Initiated by | Scheduler (Day 7 trigger) | Operator (suspicion trigger) |
| Time budget | Days (relaxed) | <60 seconds (urgent) |
| Audit reason | `scheduled` | `compromise_suspected` |
| Previous slot | Held for 24h grace | **Both slots revoked**; no grace |
| Post-event review | Optional metrics review | Mandatory post-mortem |

Treating a compromise as a rotation, or a rotation as a compromise, produces failure modes both directions:

- Treating compromise as rotation: attacker has the grace window. Bad.
- Treating rotation as compromise: every Day 7, the team triggers a 60-second emergency. Bad.

The two are different operations. The runbook for each is in its own file by design.

## 8. Conformance checks

- [ ] Rotation is automated; no manual step is required for the routine path.
- [ ] Both rotation events (start + grace-close) produce audit records.
- [ ] HMAC token IDs (not values) are logged.
- [ ] The grace window is a documented duration; "indefinite grace" is forbidden.
- [ ] Rotation and compromise drill are documented as distinct operations.
- [ ] Practice schedule: the team has rehearsed at least one rotation in the last sprint.

## 9. Reference implementation evidence

The reference implementation runs 7-day, 2-slot rotation against the cognitive organ's bearer tokens. Audit records show the rotation cadence held over multiple cycles; the grace window has not exceeded the documented 24h in production. Clients that missed the rotation produced visible 401s at the bridge proxy, were contacted, and were updated within the next cycle — confirming that the discipline (rather than a soft fallback) catches the breakage.
