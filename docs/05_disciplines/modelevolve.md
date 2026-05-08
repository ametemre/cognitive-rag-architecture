# Discipline — ModelEvolve

> All LLM model selection is **dynamic** at dispatch time, gated by a hard quality threshold and protected by a soft fallback. Static "we use model X" baked into config is forbidden.

## What it forbids

- Hardcoded model identifiers in business logic (`model = "claude-..."` outside a single dispatch table).
- Manual upgrade-by-PR ("we are switching to model Y across the codebase").
- Silent downgrade ("the new model is slower so we set the timeout higher").
- Mixing model dispatch with feature flags (one is about *which model*, the other is about *which feature path*; conflating them produces undebuggable behaviour).

## What it permits

- A central dispatch table that maps `(role, capability_required)` → `(primary_model, fallback_model)`.
- Hard Gate: a quality metric that must hold for the primary; if it fails, the call refuses (does not silently fall back).
- Soft Fallback: a quality metric that, if borderline, allows the fallback model with a logged warning and a follow-up task to investigate.
- Promote-and-Retry: when an upgrade lands, in-flight tasks on the old model are re-run on the new model; partial outputs from the old model are discarded.

## Why this exists

LLM models change. They get faster, slower, smarter, dumber, more expensive, retired. A system whose model selection is static in config will:

1. **Silently regress.** A model retirement forces an emergency PR. The replacement is "close enough" but not measured against the same quality bar.
2. **Underperform on cost.** The cheap-and-good-enough model for task A is wasted on task B; nobody re-evaluates because the table is buried.
3. **Drift undetected.** The system claims to be "the same" across a model upgrade because the model name is the only visible variable; the actual behaviour shift is invisible until users complain.

ModelEvolve makes model selection a first-class, observable, dynamic decision.

## Hard Gate vs Soft Fallback

**Hard Gate** — Refuses to dispatch if the quality predicate fails for the primary. Examples:
- "Primary must support tool use." → if the dispatcher detects the primary doesn't, the call fails closed.
- "Primary must be available." → if the API returns 5xx, the call fails closed (does not fall to the smaller model silently).

**Soft Fallback** — Permits the fallback if the primary is *available but degraded*. Examples:
- Primary latency > P99 threshold → fall back to faster model, log warning.
- Primary cost spike > N× → fall back to cheaper model for non-critical tasks, log warning.

The distinction matters: Hard Gate is a refusal, audited as such. Soft Fallback is a degraded success, audited as such. They are not interchangeable.

## Promote-and-Retry

When the dispatcher updates (a new primary model is registered, or an old one is retired):

1. In-flight tasks running against the old primary are **cancelled**.
2. Their inputs are re-dispatched against the new primary.
3. Partial outputs from the old primary are **discarded**, not merged.

This rule is non-negotiable. Merging partial outputs from two models produces hybrid artifacts whose behaviour cannot be attributed to either model — the worst possible audit posture.

## How to apply

1. **Centralize dispatch.** A single function `dispatch(role, capability) → model`.
2. **Define quality predicates per role.** A trading-decision role needs different guarantees than a documentation-summarization role.
3. **Implement Hard Gate at the dispatch boundary.** Return a typed error, not a default.
4. **Implement Soft Fallback with mandatory logging.** Every fallback fires an audit event.
5. **Promote-and-Retry on registry update.** Cancel + re-dispatch; never merge.

## Edge cases

- **Streaming responses.** A streamed response that crosses a model upgrade is an in-flight task; cancel it, retry the prompt on the new model, do not stitch.
- **Long-running batches.** Batch jobs declare their model at start; mid-batch upgrade triggers Promote-and-Retry on the *next* item, not the one in flight.
- **Cost-sensitive paths.** Soft Fallback can route to a cheaper model for low-stakes tasks; the audit log shows both the primary that would have been chosen and the fallback that was used.

## Reference implementation evidence

Yrenn implements ModelEvolve v1.2. The 2026-05-03 episode demonstrated the discipline: a static upgrade plan was rejected ("Statik Yükseltme ASKIDA") in favour of dynamic dispatch with Hard Gate / Soft Fallback. Subsequent task replays during model registry updates exercised Promote-and-Retry without producing hybrid artifacts.
