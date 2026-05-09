# Completion Roadmap — Local Skeleton → Reviewer-Ready

> Goal: take the repo from "skeleton with some stubs" to "every chapter has spec body, every internal link resolves, every discipline check is documented." Stop at HIGH-blast gate (push + DOI binding); HIGH gate requires explicit dual signature.

## Phase table

| Phase | Iters | Deliverable | Blast | Gate |
|---|---|---|---|---|
| **F1 — Organs** | 1–2 | `docs/03_organs/rag_organ.md`, `cognitive_organ.md` | LOW | — |
| **F2 — Protocols** | 3–5 | `docs/04_protocols/whitebunny_mcp.md`, `handshake.md`, `neo_protocol.md` | LOW | — |
| **F3 — Governance** | 6–7 | `docs/06_governance/re_council.md`, `42_agents.md` | LOW | — |
| **F4 — Specs** | 8–9 | `specs/coregraph.io.v1.md`, `nodekind_catalog.md` | LOW | — |
| **F5 — Ops** | 10–12 | `ops/deployment.md`, `compromise_drill.md`, `rotation_runbook.md` | LOW | — |
| **F6 — Polish** | 13 | `examples/yrenn_reference.md` (sanitized abstract) + cross-link audit | LOW | — |
| **F7 — Verify** | 14 | Final IP grep + tree audit + status file | LOW | — |
| **F8 — Gate (STOP)** | — | Stop here. Request HIGH-blast signatures. | HIGH | K1 + K2 + chief-eng + license arbitration |

## Per-phase contract

For each phase:
1. Write the file(s) with normative content (no "TBD" leftovers).
2. Run IP grep gate against `mt[45]_yrenn_account|api_key|bearer|sk-…|webhook|hostname` patterns; fail closed.
3. Commit with phase tag in message.
4. Update `CHANGELOG.md` if the phase changes a previously-published claim.

## What this roadmap does NOT do

- **No push.** F8 is a gate, not an action.
- **No license re-write.** D2 drift (CC-BY-SA-4.0 vs CC-BY-4.0) stays open; current local impl is CC-BY-SA-4.0 per Mimar verbal direction. Arbitration is a separate signature.
- **No GPG signing.** H7 (signing infrastructure) is a separate sprint; current commits are unsigned.
- **No Zenodo / arXiv.** Both HIGH-irreversible; deferred until repo is public.

## Discipline boundaries during execution

- **Frozen contract** stays untouched; `coregraph.io.v1` already defined elsewhere.
- **D14, D17** are spec subjects, not implementation here; wording must match the discipline definitions in `docs/05_disciplines/`.
- **Heimdal "uzak gelecek"** — `ops/compromise_drill.md` describes a discipline pattern, not a Yrenn cut-over instruction.
- **Yrenn IP forbidden list** (`NOTICE` §4) applies to every file.

## Iteration log location

Each iter closes with one line in this file's bottom table.

| Iter | Phase | File(s) | Commit | IP grep |
|---|---|---|---|---|
| 1 | F1 | rag_organ.md | `4f` | clean |
| 2 | F1 | cognitive_organ.md | `4f` | clean |
| 3 | F2 | whitebunny_mcp.md | `4f` | clean |
| 4 | F2 | handshake.md | `4f` | clean |
| 5 | F2 | neo_protocol.md | `4f` | clean |
| 6 | F3 | re_council.md | `4f` | clean |
| 7 | F3 | 42_agents.md | `4f` | clean |
| 8 | F4 | coregraph.io.v1.md | `4f` | clean |
| 9 | F4 | nodekind_catalog.md | `4f` | clean |
| 10 | F5 | deployment.md | `4f` | clean |
| 11 | F5 | compromise_drill.md | `4f` | clean |
| 12 | F5 | rotation_runbook.md | `4f` | clean |
| 13 | F6 | examples/ + cross-links | `4f` | clean |
| 14 | F7 | tree audit + STATUS.md | `4f` | clean |
