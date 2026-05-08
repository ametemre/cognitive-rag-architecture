# Discipline — D17: Source-Unique Naming

> Every IPC artifact (file, channel, queue) carries a prefix that uniquely identifies its **source**. Cross-source filename re-use is forbidden, even when the schemas are identical.

## What it forbids

- A generic filename like `status.json` shared between two upstreams.
- "Latest writer wins" patterns where two sources can clobber each other's file.
- Cross-broker filename re-use (the rule that gave this discipline its name in the reference implementation: `mt4_yrenn_*` vs `mt5_yrenn_*`).
- A consumer that reads `*.json` from a directory without verifying which source produced it.

## What it permits

- Source-prefixed artifacts: `<source>_<artifact>.json`.
- A consumer that reads only the prefix(es) it cares about.
- A monitoring tool that reads the union of prefixes (if it has a legitimate cross-source view).

## Why this exists

The failure mode is silent data substitution. A downstream consumer reads `status.json`. Last week, the writer was source A. This week, source B started writing to the same path because someone reused the filename "for symmetry". The consumer sees fresh data and processes it — but it is now mixing sources without realizing.

This failure is invisible in code review because each writer looks correct in isolation. It is invisible in tests because tests usually exercise one source. It surfaces in production as "intermittent wrong answers" with no traceable cause.

Source-unique naming makes the substitution impossible: the consumer literally cannot read source B's data because it does not match source A's prefix.

## How to apply

1. **Define a source taxonomy.** What are the distinct sources of IPC artifacts? Each gets a prefix.
2. **Make the prefix mandatory.** Schema-validate filenames. A file without a known prefix is rejected, not "best-guessed".
3. **Forbid the unprefixed form.** No `yrenn_status.json` — only `mt4_yrenn_status.json` or `mt5_yrenn_status.json`. The unprefixed name is reserved for "no source", which is itself a special case.
4. **Cross-source consumers are explicit.** A consumer that legitimately reads multiple sources reads them by name (`for prefix in ALLOWED_PREFIXES: ...`), not by glob.

## Naming convention (recommended)

```
<source-id>_<scope>_<artifact>.<ext>
```

- `<source-id>` — short, stable, kebab-case (e.g., `mt4`, `mt5`, `gw1`).
- `<scope>` — the domain the artifact belongs to (e.g., `account`, `marketwatch`, `chart`).
- `<artifact>` — the specific document type (e.g., `state`, `register`, `pong`).
- `<ext>` — `.json` for structured, `.txt` for human-readable, etc.

Example: `mt5_yrenn_chart_response.json`, `mt4_yrenn_account_state.json`.

## Edge cases

- **Single-source systems.** D17 still applies; the prefix is a future-proof against the eventual second source.
- **Symlinks.** A symlink that resolves to a different prefix is a violation; the resolved file is what the consumer sees.
- **Atomic writes.** Use `tmp/` and `rename`; the prefix lives in the final filename.

## Reference implementation evidence

Yrenn enforces D17 via `UI_MIMARI_SARTNAME §3.1 #9`. The discipline was hardened after Sprint 16 W4 Iter37 surfaced a cross-broker file collision that had been intermittent for weeks; once D17 was applied, the symptom disappeared and a CI grep gate prevents regression.
