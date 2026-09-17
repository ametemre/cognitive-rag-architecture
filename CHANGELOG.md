# Changelog

All notable changes to this specification are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/) for spec releases.

Discipline and governance changes require dual-signature review (see `CONTRIBUTING.md`).

## [Unreleased]

### Added
- `docs/08_research/post_reward.md` — PRAA overlay: maps the published seven constraint layers onto the five cognitive layers; records evidence-gated maturity L2.5; records the 2026-09-17 Architect grant that Cursor may use the paper's collected data for product quality.
- `NOTICE` §3b — Cursor / Anysphere exception, parallel to the existing Anthropic exception, scoped so operational artifacts still never land in this public tree (`NOTICE` §4).
- Conformance checklist section "Post-reward overlay (PRAA) — if claimed".
- Companion-paper identifiers in `CITATION.cff` and `README.md` (Zenodo 10.5281/zenodo.20722719, ResearchGate 10.13140/RG.2.2.34722.80325).
- `docs/08_research/cursor_analysis_agent_prompt.md` — exact primary + specialist prompts for implementation-codebase agents to emit related-work, errata, empirical re-baseline, mutation, and agent-behaviour packs open for Cursor.
- `NOTICE` §3b extended: in-press related work, errata, subsequent empirical findings, and sanitized mutation/behaviour packs are in the Cursor grant; still not committable here unless §4-clean.

### Changed
- Evidence language: Yrenn citations are engineering-layer evidence, not live-safety proof (`02_architecture.md` §9, `reference-implementation/yrenn-pointer.md`).
- Spec version in `CITATION.cff`: `0.2.0-draft`.
- `01_motivation.md` — reward-as-organiser is named as the failure mode the paper addresses.

### Pending
- **D2 ADR drift.** Two proposed forms in flight in the implementation repo:
  - `docs/adr/D2_license_model.md` (formal ADR) — proposed: dual CC-BY-4.0 + Apache-2.0
  - `docs/analysis/ADR_LISANS_DUAL_DOCS_CODE.md` (parallel /loop draft) — proposed: dual CC-BY-4.0 + Apache-2.0
  - **Author verbal direction** in this repo's authoring session — CC-BY-SA for the docs side
  - **This repo currently implements:** dual CC-BY-SA-4.0 (docs) + Apache-2.0 (code), with the Claude/Anthropic exception in `NOTICE` §3 and the Cursor exception in `NOTICE` §3b
  - Arbitration pending; the local implementation will be revised if the ADRs land on a different choice.
- D3 ADR ratification (package sequence — P1 → P3 → P2 → P4 proposed).
- D4 ADR (Heimdal public surface posture) — proposed: hybrid (read permissive + write BLOCK whitelist) with initial release write surface = ∅. Reflected in `docs/07_compliance/heimdal_arbitration.md` §5.
- Spec-repository Zenodo DOI binding (distinct from the companion paper's Zenodo DOI).
- arXiv preprint submission.

### Added (initial skeleton)
- Initial repository skeleton: README, SECURITY, NOTICE, LICENSE-CODE (Apache-2.0), LICENSE-DOCS (CC-BY-SA-4.0), CITATION.cff, CONTRIBUTING, CODE_OF_CONDUCT.
- `reference-implementation/yrenn-pointer.md` — explanation of why the reference implementation is private.
- Directory structure: `docs/{01..07}/`, `specs/`, `ops/`, `tests/conformance/`.

### Added (iter R/S — 2026-05-09)
- `docs/07_compliance/heimdal_arbitration.md` — full chapter (10 sections); incorporates D4 hybrid posture and the Layer 4 contract from `02_architecture.md`.
- `docs/07_compliance/audit_event_taxonomy.md` — full chapter (9 sections); minimum event-type set, append-only contract, tamper evidence mechanisms, egress redaction.

## Format note

Releases will be tagged on the `main` branch only after Chief Engineer co-signature on the corresponding ADR(s). Pre-release skeleton work (this entry) is on `dev`.
