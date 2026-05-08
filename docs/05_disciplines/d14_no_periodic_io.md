# Discipline — D14: No Periodic File IO

> Time-based polling of file-backed IPC is forbidden. State changes propagate **only** on event triggers (boot, reconnect, explicit upstream request, or upstream state-change).

## What it forbids

- `OnTimer()` / `EventSetTimer()` / cron / `setInterval()` writing or reading shared IPC files on a schedule.
- Periodic ping/pong heartbeats over a file channel.
- Polling a file's mtime to detect "fresh data".
- Background workers that "refresh" a JSON file every N seconds.

## What it permits

- Writing on **boot** (initial state publication).
- Writing on **reconnect** (gateway recovery after disconnect).
- Writing on **explicit upstream request** (event-driven, request/response).
- Writing on **upstream state-change** (the upstream system observed a change and pushed).

## Why this exists

Periodic file IO has three failure modes that are surprisingly hard to detect:

1. **Masking real failures.** If a process re-writes its state every second, downstream consumers get fresh data even when the upstream is silently broken — because the IO timer is alive while the data pipeline is dead. Failures become visible only when the timer itself dies.

2. **Cascade load.** N polling loops at 1s each produce N reads/sec on the file system. Under load, this mixes with real traffic; latency profiling becomes a forensic exercise.

3. **D17 violation pressure.** Periodic writers tend to use generic filenames (`status.json`) because the writer is the same code each tick. This collides with D17 (broker-unique naming). The two disciplines have to be enforced together.

Event-driven IO does not have these failure modes. A silent broken upstream is silent — which is what you want, because it triggers monitoring rather than masking the failure with stale-but-fresh-looking data.

## How to apply

1. **Identify every IPC file** the system reads or writes. Make a table.
2. **For each file, name the trigger.** If the answer includes "every N seconds", D14 says rewrite.
3. **Replace timers with explicit request/response.** Upstream emits on state-change; downstream subscribes or queries on demand.
4. **Watch for D14 regressions.** Add a CI grep gate: any new `OnTimer`, `EventSetTimer`, `setInterval` in IPC code is a build failure unless explicitly justified in a PR comment.

## Edge cases

- **Boot ping.** Permitted; one-shot, not periodic.
- **Reconnect handshake.** Permitted; one event, not a heartbeat.
- **Watchdog "I am alive" events.** Acceptable *if* they fire on state change, not on a clock. A watchdog that fires every 60s regardless of state is forbidden; one that fires when liveness flips is allowed.
- **External monitoring (Prometheus scrape).** Out of scope — that is a separate observability channel, not IPC.

## Reference implementation evidence

Yrenn implemented D14 across MT4 EA, MT5 EA, and the gateway service (Sprint 16 W1 → W4). Storm rate dropped from 122 broker-register events / 5min to 2 / boot — a 61× reduction — without losing any failure-detection capability.
