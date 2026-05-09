# Governance — Multi-Agent Specialist Topology

> A pattern for organizing dozens of specialist agents into a coherent governance structure that scales with the codebase rather than against it. The reference implementation has 42 specialists; the number is not the spec, the *organization* is.

---

## 1. Why a topology, not a list

Listing specialists ("we have one for Rust, one for Python, …") produces a flat namespace where every agent is callable from every context. That's the failure mode this chapter prevents. Specifically:

- A flat list invites specialist-to-specialist chains (forbidden by `04_protocols/neo_protocol.md`).
- A flat list has no review structure: who checks the Python specialist's output? The Python specialist?
- A flat list lets new specialists be added without governance review; the topology drifts silently.

A topology assigns each specialist a position with explicit relationships. Adding a specialist is a governance event, not a config change.

## 2. The five tiers

The recommended topology has five tiers. Each tier has a different relationship to the dual-signature spine.

```
┌───────────────────────────────────────────────────────────────┐
│ Tier 1 — Authority spine                                       │
│   Chief Architect ◀──── dual signature ────▶ Chief Engineer  │
└───────────────────────────────────────────────────────────────┘
              │                                       │
              │                                       │
┌─────────────┴───────────────────────────────────────┴─────────┐
│ Tier 2 — Domain leads (specialist coordinators)                │
│   One per major domain (per programming language, per layer)    │
└──────────────────────────────────────────────────────────────┘
              │
┌─────────────┴────────────────────────────────────────────────┐
│ Tier 3 — Domain specialists (work producers)                   │
│   Backend / Frontend / Data Analyst / Reverse Engineer per     │
│   domain. They produce work; the Lead reviews and submits.     │
└──────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────┐
│ Tier 4 — Cross-cutting bodies          │
│   RE Council (lateral audit)           │
│   Doctrine curators (theory liveness)  │
└────────────────────────────────────────┘

┌────────────────────────────────────────┐
│ Tier 5 — Service specialists           │
│   MCP / RAG architect / similar        │
│   service-shape rather than domain-shape│
└────────────────────────────────────────┘
```

## 3. Tier responsibilities

### 3.1 Tier 1 — Authority spine

- Two authorities (Architect + Engineer), peer.
- Documented in `dual_authority.md`.

### 3.2 Tier 2 — Domain leads

- One lead per domain. Domain boundaries are *language-shaped* in code-heavy projects (Rust lead, Python lead, …) and *layer-shaped* in spec-heavy projects (Memory lead, Action lead, …).
- The lead does not produce work directly; they brief and review their domain's specialists.
- The lead carries the domain's responsibility into the dual-signature spine: Architect or Engineer asks "what does the X domain need?" and the X lead answers.

### 3.3 Tier 3 — Domain specialists

For each Tier 2 domain, the recommended specialist set:

| Specialist role | What they do |
|---|---|
| **Backend** | Server-side / runtime / non-UI work in the domain |
| **Frontend** | UI / observable surface in the domain |
| **Data Analyst** | Test health, code metrics, drift detection in the domain |
| **Reverse Engineer** | Cross-file structural inconsistencies in the domain (feeds RE Council) |

Some domains do not need all four roles; the topology accommodates partial sets. A domain with no Frontend (e.g., pure data crate) drops that role.

### 3.4 Tier 4 — Cross-cutting bodies

- **RE Council** (`re_council.md`).
- **Doctrine curators** — one per theory-bearing area (architecture, disciplines, governance, protocols, compliance). Curators keep the spec aligned with reality; they do not write code.

### 3.5 Tier 5 — Service specialists

These are specialists whose role is *the shape of a capability*, not *a domain of code*:

- **MCP service designer** — owns the MCP tool catalogue.
- **RAG architect** — owns the RAG pipeline shape (separate from any one language's RAG implementation).
- **Audit / observability** — owns the audit-event taxonomy.

## 4. Why "42"

The reference implementation has 42 specialists because the math is:

- 1 spine (counted as 1 because they are co-equal), but for headcount: **2** (Architect + Engineer)
- ~25 domain-language specialists (Tier 2 leads + Tier 3 producers across language domains)
- ~5 layer-shaped or thin-UI specialists
- 1 RE Council body (composed of seven sub-members; counted as one body)
- 7 doctrine curators (one per major doctrine area)
- 1 chief engineering peer presence in service form

The total of 42 is an artifact of the implementation. **The spec does not require 42.** Smaller deployments use fewer; larger ones use more. What the spec requires is the *tier structure* and the *relationships between tiers*.

## 5. Adding a specialist (governance event)

A new specialist is added by:

1. **Proposing the role.** What domain or service shape; what tier; what specific deliverables.
2. **Dual-signature review.** Architect + Engineer co-sign. The proposal is an ADR.
3. **Brief written.** The specialist's scope, declared capabilities, refusal categories, deliverable schemas.
4. **Topology updated.** This document and the reference-implementation roster are updated in the same PR as the brief.
5. **First call observed.** The specialist's first dispatch is reviewed by the relevant lead before becoming part of routine workflow.

Adding a specialist outside this protocol is a discipline failure.

## 6. Removing a specialist

Symmetrical. Removing is at least as governance-heavy as adding because:

- a specialist that has shipped work has audit-trail dependencies,
- removing without succession leaves a domain unowned,
- removing because "it was producing low quality" without analysis loses learning about *why*.

## 7. Anti-patterns

| Pattern | Why it fails |
|---|---|
| Specialist that is "always running" | Accumulates context; creates implicit authority |
| Specialist that calls another specialist | Forbidden chain; flat dispatch only |
| Lead that ships code directly | Conflates Tier 2 and Tier 3; reviewer = author |
| Curator that proposes code changes | Conflates Tier 4 and Tier 3; doctrine should not be coloured by implementation taste |
| Authority bypass via specialist | "We don't need to dual-sign because the specialist already approved" — specialists do not have authority, they have scope |

## 8. Conformance checks

- [ ] Each specialist has a declared scope, deliverable schema, and refusal categories.
- [ ] The topology is documented (not just a list of names).
- [ ] Adding/removing specialists requires dual-signature ADR.
- [ ] Specialists are stateless across calls (Neo Protocol §6).
- [ ] Specialist-to-specialist chains are blocked at the protocol layer.

## 9. Reference implementation evidence

Yrenn's roster has 42 named specialists organized into the five tiers above. The dispatch protocol enforces flat (primary-orchestrated) calls; specialists do not chain. Adding a specialist is a documented ADR (see Yrenn's `docs/adr/` history for examples). The pattern has held across 18 sprints and approximately 1700 specialist dispatches without producing the chain-failure modes documented in §7.
