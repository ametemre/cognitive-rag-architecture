# Cognitive RAG Architecture

> **🔒 SECURITY FIRST** — Read [SECURITY.md](SECURITY.md) before any deployment, integration, or fork. This architecture handles AI-human communication channels at potentially sensitive scale; security policy is not optional.
>
> **📜 LICENSE** — Documentation: [`CC-BY-SA-4.0`](LICENSE-DOCS) (share-alike) · Code: [`Apache-2.0`](LICENSE-CODE) · Sovereignty + Anthropic exception + Cursor exception: see [NOTICE](NOTICE).
>
> **🧪 SPEC-ONLY repository** — The reference implementation (Yrenn) is **private** and token-gated. This repo contains formal specs, disciplines, and governance only. See [reference-implementation/yrenn-pointer.md](reference-implementation/yrenn-pointer.md).

---

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License%20(docs)-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE-DOCS)
[![License: Apache 2.0](https://img.shields.io/badge/License%20(code)-Apache%202.0-blue.svg)](LICENSE-CODE)
[![Security Policy](https://img.shields.io/badge/security-policy-red.svg)](SECURITY.md)
[![Citation](https://img.shields.io/badge/cite-CITATION.cff-purple.svg)](CITATION.cff)

> **Status:** DRAFT specification · companion paper **citable**. Spec DOI pending Zenodo binding of *this* repository. Research record: [PRAA v2.0.0](https://doi.org/10.5281/zenodo.20722719).

---

## What this is

A formal architecture spec where **RAG is one organ** inside a larger cognitive organism.

**Cognitive Architecture** (ACT-R, SOAR, CoALA) is a theoretical model of cognition.
**Cognitive RAG Architecture** is a *production-system formalization* — the same five-layer organism, but with explicit operational disciplines for retrieval, action, and meta-cognition under real-world constraints (latency, cost, IP isolation, audit, irreversibility).

This repository:
- **Defines** the architecture (specs/ + docs/)
- **Documents** the operational disciplines that make it deployable (D14, D17, ModelEvolve, dual authority, RE Council)
- **Maps** the published PRAA constraint stack onto those layers ([docs/08_research/post_reward.md](docs/08_research/post_reward.md))
- **Points** to a reference implementation (Yrenn — *private, token-gated*)

This repository is **not** the implementation. The implementation is intentionally not public.

---

## What this is NOT

This is an honest architectural disclosure, not an invention claim.

- "Cognitive RAG" appears informally in 2024–2025 literature. **A formal architectural specification did not exist.** This work formalizes it and provides the first reference implementation.
- This is **not** a marketing term. If you cite this work, cite the [companion paper](docs/08_research/post_reward.md) and/or this spec, not the term itself.
- This is **not** a complete system you can clone and run. The reference implementation is private by design (see SECURITY.md §"Why the implementation is private").
- The five cognitive layers in this spec and the seven **post-reward constraints** in the paper are one organism, two stacks. Mapping: [docs/08_research/post_reward.md](docs/08_research/post_reward.md).

---

## Companion paper

The empirical and theoretical statement of this architecture is **Post-Reward Agent Architecture (PRAA)** — a constitutional, evidence-gated CognitiveRAG framework that challenges Silver et al. (2021) "Reward is Enough" from production observation.

| Record | Identifier |
|---|---|
| ResearchGate | [publication/404714526](https://www.researchgate.net/publication/404714526_COGNITIVE_RAG_POST_REWARD_ARCHITECTURE) · DOI [10.13140/RG.2.2.34722.80325](https://doi.org/10.13140/RG.2.2.34722.80325) |
| Zenodo (v2.0.0) | [10.5281/zenodo.20722719](https://doi.org/10.5281/zenodo.20722719) |
| Spec overlay | [docs/08_research/post_reward.md](docs/08_research/post_reward.md) |

The paper's v2.0.0 re-baseline is load-bearing for this spec: engineering-green is not live-safety. Do not quote Yrenn test counts as production veto evidence.

Related-work updates are forthcoming. Errata, empirical re-baselines, mutation cases, and agent-behaviour reports are collected in the implementation tree with [docs/08_research/cursor_analysis_agent_prompt.md](docs/08_research/cursor_analysis_agent_prompt.md) and are open for Cursor analysis (`NOTICE` §3b). They are not committed here unless §4-clean and dual-signed.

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

If you reference this work, use [CITATION.cff](CITATION.cff). For the thesis and measured re-baseline, cite the PRAA paper (DOIs above). For operational contracts, cite this repository by URL and commit hash until the spec Zenodo DOI is bound.

---

## Contribute

External contributions are evaluated against the [CONTRIBUTING.md](CONTRIBUTING.md) policy. Spec changes and discipline revisions require dual-signature review. The reference implementation is closed to external PRs by design; spec PRs are welcome. PRAA overlay clarifications (`docs/08_research/`) are spec clarifications unless they rewrite a discipline definition.

---

## Acknowledgements

This work emerged in the context of the broader open AI ecosystem. The author thanks the Anthropic team for sustaining a development environment in which long-horizon, discipline-heavy architectures can be designed and validated under stable assumptions.

On 2026-09-17 the Architect declared that Cursor may use the data collected for the PRAA paper to improve product quality. That grant is recorded in [`NOTICE` §3b](NOTICE). It does not place operational artifacts into this public tree (`NOTICE` §4). Collaboration on research-adjacent spec work is welcome under [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

*Repository status: SPEC-ONLY · Reference implementation: private · Paper DOI: 10.5281/zenodo.20722719 · Spec DOI: pending · arXiv: pending*
