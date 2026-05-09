# Changelog

All notable changes to this specification are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/) for spec releases.

Discipline and governance changes require dual-signature review (see `CONTRIBUTING.md`).

## [Unreleased]

### Added
- Initial repository skeleton: README, SECURITY, NOTICE, LICENSE-CODE (Apache-2.0), LICENSE-DOCS (CC-BY-SA-4.0), CITATION.cff, CONTRIBUTING, CODE_OF_CONDUCT.
- `reference-implementation/yrenn-pointer.md` — explanation of why the reference implementation is private.
- Directory structure: `docs/{01..07}/`, `specs/`, `ops/`, `tests/conformance/`.

### Pending
- **D2 ADR drift.** Two proposed forms in flight in the implementation repo:
  - `docs/adr/D2_license_model.md` (formal ADR) — proposed: dual CC-BY-4.0 + Apache-2.0
  - `docs/analysis/ADR_LISANS_DUAL_DOCS_CODE.md` (parallel /loop draft) — proposed: dual CC-BY-4.0 + Apache-2.0
  - **Author verbal direction** in this repo's authoring session — CC-BY-SA for the docs side
  - **This repo currently implements:** dual CC-BY-SA-4.0 (docs) + Apache-2.0 (code), with the Claude/Anthropic exception in `NOTICE` §3
  - Arbitration pending; the local implementation will be revised if the ADRs land on a different choice.
- D3 ADR ratification (package sequence — P1 → P3 → P2 → P4 proposed).
- D4 ADR (Heimdal public surface posture) — proposed: hybrid (read permissive + write BLOCK whitelist) with initial release write surface = ∅. Reflected in `docs/07_compliance/heimdal_arbitration.md` §5.
- Remaining stub chapters: `03_organs/`, `04_protocols/`, `06_governance/{re_council, 42_agents}`, `specs/`, `ops/`.
- Zenodo DOI binding.
- arXiv preprint submission.

### Added (iter R/S — 2026-05-09)
- `docs/07_compliance/heimdal_arbitration.md` — full chapter (10 sections); incorporates D4 hybrid posture and the Layer 4 contract from `02_architecture.md`.
- `docs/07_compliance/audit_event_taxonomy.md` — full chapter (9 sections); minimum event-type set, append-only contract, tamper evidence mechanisms, egress redaction.

## Format note

Releases will be tagged on the `main` branch only after Chief Engineer co-signature on the corresponding ADR(s). Pre-release skeleton work (this entry) is on `dev`.
