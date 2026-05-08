# Changelog

All notable changes to this specification are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/) for spec releases.

Discipline and governance changes require dual-signature review (see `CONTRIBUTING.md`).

## [Unreleased]

### Added
- Initial repository skeleton: README, SECURITY, NOTICE, LICENSE-CODE (Apache-2.0), LICENSE-DOCS (CC-BY-SA-4.0), CITATION.cff, CONTRIBUTING, CODE_OF_CONDUCT.
- `reference-implementation/yrenn-pointer.md` — explanation of why the reference implementation is private.
- Directory structure: `docs/{01..07}/`, `specs/`, `ops/`, `tests/conformance/`.

### Pending
- D2 ADR ratification (license selection — currently dual CC-BY-SA-4.0 + Apache-2.0; Mimar selected, Chief Engineer co-signature pending).
- D3 ADR ratification (package sequence — P1 → P3 → P2 → P4 proposed).
- Spec body content for `docs/02_architecture.md` through `docs/07_compliance/`.
- Zenodo DOI binding.
- arXiv preprint submission.

## Format note

Releases will be tagged on the `main` branch only after Chief Engineer co-signature on the corresponding ADR(s). Pre-release skeleton work (this entry) is on `dev`.
