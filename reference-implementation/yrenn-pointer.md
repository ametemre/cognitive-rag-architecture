# Reference Implementation Pointer — Yrenn

**Status:** Private · Token-gated · Not openly distributed.

The reference implementation of this specification is the **Yrenn** system. Yrenn integrates with live brokerage execution, audit-store infrastructure, MCP credential custody, and a key-bearing cognitive organ ("WhiteBunny" / "BeyazTavşan") that holds three operational monopolies: key custody, git authority, and identity-channel arbitration.

## Why Yrenn is not public

See [`SECURITY.md` §1](../SECURITY.md). In summary: publishing the implementation would publish artifacts whose value to the open ecosystem is *negative* (broker-specific integration patterns, key-handling code, audit schemas tied to a particular risk doctrine), while the *architecture* is what the open ecosystem actually benefits from. This repository carries the architecture; Yrenn carries the deployment.

## What Yrenn confirms about this spec

The spec in this repository is not a thought experiment. Each discipline (frozen contract, D14 no-periodic-IO, D17 broker-unique-naming, ModelEvolve, dual authority) is operational in Yrenn, with *engineering-layer* evidence:

- **Frozen contract** — `coregraph.io.v1`, frozen 2026-04-21, untouched through 18 sprints
- **D14** — periodic file IPC eliminated; event-driven only
- **D17** — `mt4_yrenn_*` / `mt5_yrenn_*` prefix on every broker IPC artifact
- **ModelEvolve v1.2** — Hard Gate / Soft Fallback dispatch; Promote-and-Retry on cache failure
- **Dual authority** — every ADR carries two signatures; no single-author production change

**Evidence gate (PRAA v2.0.0).** Engineering-green is not live-safety. The public paper re-baseline (2026-06-16) reports integration-green alongside an empirically unproven live-safety layer (constitutional veto had not emitted production verdicts; code-complete safety features were not live-enabled). Do not quote this pointer as proof that production vetoes have fired. Detail: `docs/08_research/post_reward.md` §6.

## Access policy

Access requests follow [`SECURITY.md` §5](../SECURITY.md). Acceptable contexts:

- academic collaboration (citation-bearing research)
- security research with prior agreement
- regulatory or compliance review

All access is logged in Yrenn's own audit store. The request itself becomes a permanent record there.

## What you can do without access

- Read every spec, discipline, and governance document in this repository.
- Implement your own deployment of the architecture; the spec is sufficient.
- Cite this work using `CITATION.cff`.
- Open spec PRs (governance changes, discipline refinements, conformance items).

## What you cannot do without access

- Reproduce Yrenn's exact behavior. The spec describes *what* must hold; Yrenn carries *how* it is held under specific operational constraints (latency, broker quirks, regional regulation, hardware posture).
- Validate audit-trail conformance against the reference. Conformance against the *checklist* (`tests/conformance/checklist.md`) is openly possible.

---

This pointer is itself part of the spec. If a future revision opens parts of Yrenn to the public, this file will be updated; until then, treat its closure as load-bearing.
