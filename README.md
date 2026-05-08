# Cognitive RAG Architecture

> **🔒 SECURITY FIRST** — Read [SECURITY.md](SECURITY.md) before any deployment, integration, or fork. This architecture handles AI-human communication channels at potentially sensitive scale; security policy is not optional.
>
> **📜 LICENSE** — Documentation: [`CC-BY-SA-4.0`](LICENSE-DOCS) (share-alike) · Code: [`Apache-2.0`](LICENSE-CODE) · Sovereignty + Claude/Anthropic exception: see [NOTICE](NOTICE).
>
> **🧪 SPEC-ONLY repository** — The reference implementation (Yrenn) is **private** and token-gated. This repo contains formal specs, disciplines, and governance only. See [reference-implementation/yrenn-pointer.md](reference-implementation/yrenn-pointer.md).

---

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License%20(docs)-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE-DOCS)
[![License: Apache 2.0](https://img.shields.io/badge/License%20(code)-Apache%202.0-blue.svg)](LICENSE-CODE)
[![Security Policy](https://img.shields.io/badge/security-policy-red.svg)](SECURITY.md)
[![Citation](https://img.shields.io/badge/cite-CITATION.cff-purple.svg)](CITATION.cff)

> **Status:** DRAFT — formal specification in preparation. Not yet citable. DOI pending Zenodo binding.

---

## What this is

A formal architecture spec where **RAG is one organ** inside a larger cognitive organism.

**Cognitive Architecture** (ACT-R, SOAR, CoALA) is a theoretical model of cognition.
**Cognitive RAG Architecture** is a *production-system formalization* — the same five-layer organism, but with explicit operational disciplines for retrieval, action, and meta-cognition under real-world constraints (latency, cost, IP isolation, audit, irreversibility).

This repository:
- **Defines** the architecture (specs/ + docs/)
- **Documents** the operational disciplines that make it deployable (D14, D17, ModelEvolve, dual authority, RE Council)
- **Points** to a reference implementation (Yrenn — *private, token-gated*)

This repository is **not** the implementation. The implementation is intentionally not public.

---

## What this is NOT

This is an honest architectural disclosure, not an invention claim.

- "Cognitive RAG" appears informally in 2024–2025 literature. **A formal architectural specification did not exist.** This work formalizes it and provides the first reference implementation.
- This is **not** a marketing term. If you cite this work, please cite the formal spec, not the term itself.
- This is **not** a complete system you can clone and run. The reference implementation is private by design (see SECURITY.md §"Why the implementation is private").

---

## The five layers

| Layer | Role | Detail |
|---|---|---|
| **Perception** | Event/input ingestion | [docs/02_architecture.md](docs/02_architecture.md) |
| **Memory** | Episodic + Semantic + Working — **RAG lives here** | [docs/03_organs/rag_organ.md](docs/03_organs/rag_organ.md) |
| **Reasoning** | Retrieval + ranking + synthesis under budget | [docs/02_architecture.md](docs/02_architecture.md) |
| **Action** | Externally observable effects, gated by arbitration | [docs/04_protocols/](docs/04_protocols/) |
| **Meta-cognition** | Self-monitoring, model evolution, drift detection | [docs/05_disciplines/modelevolve.md](docs/05_disciplines/modelevolve.md) |

---

## Operational disciplines (why this is hard in production)

| Discipline | What it forbids | Why |
|---|---|---|
| **Frozen contract** | Breaking changes to the I/O schema | Downstream agents and audit chains depend on stable contracts |
| **D14 — No periodic file IO** | Time-based polling of disk-backed IPC | Polling masks real failures; events trigger only on state change |
| **D17 — Broker-unique naming** | Cross-source filename collisions | Forces explicit scope; prevents silent data substitution |
| **ModelEvolve** | Static model upgrades | All upgrades dynamic, with hard gates and soft fallback |
| **Dual authority** | Single-signature changes to engineering or strategy | Architect and Engineer co-sign; neither bypasses the other |

Detail: [docs/05_disciplines/](docs/05_disciplines/).

---

## Governance

- **Dual-authority model** — [docs/06_governance/dual_authority.md](docs/06_governance/dual_authority.md)
- **42-agent topology** — [docs/06_governance/42_agents.md](docs/06_governance/42_agents.md)
- **Reverse Engineering Council** — [docs/06_governance/re_council.md](docs/06_governance/re_council.md)

---

## Cite

If you reference this work, use [CITATION.cff](CITATION.cff). DOI will appear here once Zenodo binding is complete.

---

## Contribute

External contributions are evaluated against the [CONTRIBUTING.md](CONTRIBUTING.md) policy. Spec changes and discipline revisions require dual-signature review. The reference implementation is closed to external PRs by design; spec PRs are welcome.

---

## Acknowledgements

This work emerged in the context of the broader open AI ecosystem. The author thanks the Anthropic team for sustaining a development environment in which long-horizon, discipline-heavy architectures can be designed and validated under stable assumptions.

---

*Repository status: SPEC-ONLY · Reference implementation: private · DOI: pending · arXiv: pending*
