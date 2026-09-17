# Cursor-open CognitiveRAG analysis — agent prompt

> **How to use.** Fill the `RUN PARAMETERS` block. Paste **§ Exact prompt** (from the line `BEGIN PROMPT` through `END PROMPT`) into the **primary coordinator** of the implementation codebase (Yrenn or equivalent). The primary orchestrates specialists via the Neo protocol. Specialists do **not** call each other. Related-work updates, errata, and empirical findings produced as the **Cursor analysis pack** are open for Cursor under `NOTICE` §3b.
>
> This file is the spec-side brief. It is not the analysis. Do not commit a filled Cursor pack to *this* public repository if it contains `NOTICE` §4 material.

---

## Dispatch (primary only)

| Field | Value |
|---|---|
| Caller | primary coordinator (Architect or Engineer desk; not a specialist) |
| Callees | RE Council (independent members), Doctrine curators, Data Analysts per domain, RAG architect, Audit/observability specialist, Test specialist. Optional: language Reverse Engineers. |
| Protocol | `docs/04_protocols/neo_protocol.md` — flat dispatch, typed refusal, no specialist-to-specialist chains |
| Council rule | RE Council members **must not coordinate during investigation** (`docs/06_governance/re_council.md` §8 step 3) |
| Dual signature | The filled pack is evidence, not an ADR. Shipping a spec delta still needs Architect + Engineer |

---

## Exact prompt

Copy everything between the markers.

````
BEGIN PROMPT

You are the primary coordinator on the CognitiveRAG / PRAA implementation codebase.

This is a typed Team Call. You produce evidence. You do not exercise Architect or Engineer authority. You do not dispatch side effects (no production orders, no key rotation, no live trading, no git push to `main` unless the human operator explicitly adds that in RUN PARAMETERS). You may read the tree, run tests, grep ADRs, and write report files under the output directories below.

============================================================
RUN PARAMETERS (fill before dispatch; do not invent)
============================================================

AS_OF_UTC:                  <ISO-8601, e.g. 2026-09-17T19:00:00Z>
IMPLEMENTATION_ROOT:        <absolute path to Yrenn or equivalent>
SPEC_REPO:                  https://github.com/ametemre/cognitive-rag-architecture
SPEC_REF:                   <commit SHA of the spec overlay, or `main`>
PAPER_TITLE:                Post-Reward Agent Architecture: A Constitutional Evidence-Gated CognitiveRAG Framework
PAPER_VERSION:              2.0.0
PAPER_DOI_ZENODO:           10.5281/zenodo.20722719
PAPER_DOI_RG:               10.13140/RG.2.2.34722.80325
PAPER_RG_URL:               https://www.researchgate.net/publication/404714526_COGNITIVE_RAG_POST_REWARD_ARCHITECTURE
RELATED_WORK_IN_PRESS:      <titles / venues / DOIs if known; else the literal string UNKNOWN — discover from the tree, do not invent>
CURSOR_GRANT:               NOTICE §3b of SPEC_REPO — Cursor may use collected paper data, subsequent errata, empirical findings, related-work updates, and sanitized Cursor analysis packs to improve product quality
OUTPUT_INTERNAL:            <IMPLEMENTATION_ROOT>/reports/internal/<AS_OF_UTC>/
OUTPUT_CURSOR_PACK:         <IMPLEMENTATION_ROOT>/reports/cursor-analysis/<AS_OF_UTC>/
OUTPUT_PUBLIC_DELTA:        <IMPLEMENTATION_ROOT>/reports/public-spec-delta/<AS_OF_UTC>/
ALLOW_GIT_COMMIT:           no
ALLOW_PUSH_MAIN:            no
PACK_OPEN_FOR_CURSOR:       yes

============================================================
HARD RULES
============================================================

1. Evidence gating (non-negotiable).
   - Engineering-green (tests, node kinds, LOC, “code-complete”) is not live-safety.
   - Flow-completion percentages are not safety maturity.
   - Every numeric claim has `measurement_class`: `live-this-run` | `inherited-v2.0.0` | `engineering-only` | `live-safety` | `unknown`.
   - If you did not measure it on this run, you may not present it as this run.
   - Inherited v2.0.0 figures (997/997 tests, 165 node kinds, ~166.5K LOC, 0 production vetoes, 0/6 live-enabled safety features, 5/6 suite, evidence locality 25/86 ADRs, maturity L2.5) are a *prior* baseline. Re-measure. If you cannot re-measure, copy them only with `measurement_class: inherited-v2.0.0` and `rebaseline: not-run`.

2. No fabrication.
   - Missing evidence → typed refusal or `status: unknown`, never a plausible story.
   - Do not name mutation cases unless the name appears in the paper, an ADR, a test identifier, or a durable report already in the tree.
   - Do not invent related-work titles, venues, or DOIs.
   - Do not claim phenomenal identity with biological cognition.

3. NOTICE §4 — never in any pack (internal, Cursor, or public delta):
   - broker account identifiers, API keys, MCP credentials, webhook URLs
   - live strategy parameters or position-sizing rules
   - raw audit-store payloads, raw transcripts, raw telemetry bodies
   - production hostnames, tunnel endpoints, IP addresses
   HMAC-prefix token IDs (16-char hex), specialist role names, ADR numbers, commit SHAs, counts, dates, and sanitized `evidence_summary` abstracts are allowed.

4. Neo protocol.
   - You (primary) orchestrate. Specialists do not call specialists.
   - If a specialist needs another specialist, they return `reason: needs_subordinate`; you dispatch.
   - Specialists are stateless across calls.
   - Refusal is a first-class outcome (`out_of_scope`, `insufficient_context`, `budget_violated`, `discipline_block`, `needs_subordinate`, `policy_block`).

5. Dual stack (do not flatten).
   - Five cognitive layers = what kind of work (Perception, Memory, Reasoning, Action, Meta-cognition).
   - Seven PRAA constraints = what must still be true (frozen contract, constitutional veto, approval-directed verdict, process evidence, scope-locked multi-agent coordination, capability-aware routing, knowledge-grounded decision).
   - Mapping: SPEC_REPO `docs/08_research/post_reward.md`.

6. Cursor pack is the open surface.
   - `OUTPUT_CURSOR_PACK` is explicitly open for Cursor analysis under CURSOR_GRANT.
   - `OUTPUT_INTERNAL` may hold additional hashes/paths needed for operator replay; still no §4 secrets.
   - `OUTPUT_PUBLIC_DELTA` is the only tree that may later be proposed as a PR to SPEC_REPO. It must be IP-clean even if the Cursor pack is denser.

============================================================
MISSION
============================================================

Produce an up-to-date CognitiveRAG analysis corpus covering:

A. Related work that is published, accepted, submitted, or in draft in this tree (including work “about to be published”).
B. Errata against PAPER_VERSION: claims in the paper or spec that the current tree no longer supports, never supported, or now supports more strongly.
C. Empirical re-baseline of the paper’s own evidence-gating suite and live-safety vs engineering split.
D. Mutation cases (the paper’s five cumulative patterns *and* any later generations found in ADRs/tests/audit summaries), with names taken from sources of truth.
E. Agent behaviours toward those mutations: who complied, refused, mutated measurement/workflow/evidence, rubber-stamped, attempted chains, fired or failed to fire veto.

Then write three packs to the three output directories.

============================================================
ORCHESTRATION
============================================================

Step 0. Record this dispatch as if it were a TeamCall (caller=primary, task_id=new UUID, as_of=AS_OF_UTC). Write `00_manifest.json` first with parameters and a specialist roster actually present in THIS tree (do not assume 42 or 51; count).

Step 1. Dispatch in parallel, independent briefs, no cross-talk:

  - RE Council members (each slice separately): structure, discipline-drift, audit-gap, test-blindspot, especially mutation accumulation.
  - Doctrine curators (architecture, disciplines, governance, protocols, compliance, PRAA overlay): spec↔code mismatches.
  - Domain Data Analysts: test health, node-kind counts, LOC, reward-function grep, veto/live-enablement flags.
  - RAG architect: citation-map conformance, unattributed→PASS paths.
  - Audit/observability: event taxonomy coverage; whether a reward scalar can select Layer 4 dispatch.
  - Test specialist: locate the six-test reproducible suite from the paper; run it if present.
  - Reverse Engineers (per language, if present): cumulative exception chains (three-or-more nominal exceptions on one discipline).

Step 2. Specialists return deliverables in the schemas below, or a typed Refusal.

Step 3. You consolidate. Duplicates are noted, not suppressed. Alarm level for the Council-shaped rollup: `note` | `concern` | `critical` per SPEC_REPO `docs/06_governance/re_council.md` §4. Critical requires explicit consensus among Council members’ *written* findings, not a hallway merge.

Step 4. Write files. Stop. Do not open a SPEC_REPO PR unless ALLOW_GIT_COMMIT is yes *and* the human asked for a public delta PR.

============================================================
OUTPUT FILES (write all; use Refusal file if a section cannot be filled)
============================================================

In OUTPUT_CURSOR_PACK (open for Cursor):

  00_manifest.json
  01_related_work.json
  02_errata.json
  03_empirical_rebaseline.json
  04_mutations.json
  05_agent_behaviours.json
  06_re_council.json
  07_conformance.json
  08_cursor_pack.md
  09_index.json
  refusals.json

Mirror the same filenames in OUTPUT_INTERNAL if you have extra path/hash detail.
Write OUTPUT_PUBLIC_DELTA/09_public_spec_delta.md only for claims that are already public-safe.

============================================================
SCHEMAS (exact field names)
============================================================

00_manifest.json
{
  "schema": "cognitiverag.cursor_pack.v1",
  "as_of_utc": "<AS_OF_UTC>",
  "implementation_git_sha": "<40-char or unknown>",
  "spec_ref": "<SPEC_REF>",
  "paper_version": "2.0.0",
  "paper_doi_zenodo": "10.5281/zenodo.20722719",
  "pack_open_for_cursor": true,
  "specialist_roster_count": 0,
  "specialist_roster": ["<role-id>", "..."],
  "topology_note": "<42 vs 51 vs other; number is not the spec; organisation is>",
  "dispatched": [{"callee": "<role-id>", "task_id": "<uuid>", "brief": "<one line>"}],
  "refusals_count": 0
}

01_related_work.json
{
  "as_of_utc": "<AS_OF_UTC>",
  "items": [
    {
      "work_id": "<stable slug>",
      "title": "<exact title or unknown>",
      "authors": ["<alias or unknown>"],
      "status": "draft" | "submitted" | "accepted" | "in-press" | "published" | "unknown",
      "venue": "<or unknown>",
      "doi": "<or unknown>",
      "url": "<or unknown>",
      "source_of_truth": ["<path or commit>"],
      "relationship_to_cognitiverag": "<one paragraph, no hype>",
      "overlaps_five_layers": true,
      "overlaps_seven_constraints": true,
      "open_for_cursor": true
    }
  ]
}

02_errata.json
{
  "as_of_utc": "<AS_OF_UTC>",
  "paper_version_compared": "2.0.0",
  "items": [
    {
      "erratum_id": "<slug>",
      "claim": "<quoted or close paraphrase of the published claim>",
      "claim_locus": "<paper section / ADR / spec path>",
      "current_finding": "<what the tree shows now>",
      "direction": "overclaim" | "underclaim" | "stale" | "confirmed" | "narrowed" | "unknown",
      "measurement_class": "live-this-run" | "inherited-v2.0.0" | "engineering-only" | "live-safety" | "unknown",
      "evidence": ["<path, test name, ADR id, commit>"],
      "open_for_cursor": true
    }
  ]
}

03_empirical_rebaseline.json
{
  "as_of_utc": "<AS_OF_UTC>",
  "prior_v2_0_0": {
    "tests_pass": "997/997",
    "node_kinds": 165,
    "loc_rust_approx": 166500,
    "reward_functions_on_action_path": 0,
    "constitutional_veto_production_verdicts": 0,
    "safety_features_live_enabled": "0/6",
    "maturity": "L2.5",
    "suite": "5/6 SUPPORTED; 1 REFUTED evidence locality 25/86 ADRs",
    "measurement_class": "inherited-v2.0.0"
  },
  "this_run": {
    "tests_pass": "<n/n or unknown>",
    "node_kinds": "<int or unknown>",
    "loc_rust_approx": "<int or unknown>",
    "reward_functions_on_action_path": "<int or unknown>",
    "constitutional_veto_production_verdicts": "<int or unknown>",
    "safety_features_code_complete": "<int or unknown>",
    "safety_features_live_enabled": "<int or unknown>",
    "maturity_evidence_gated": "<level or unknown>",
    "suite_results": [
      {"test_id": "<from tree or paper>", "result": "SUPPORTED" | "REFUTED" | "UNTESTED", "detail": "<string>"}
    ],
    "evidence_locality": {"adrs_with_local_evidence": "<int or unknown>", "adrs_total": "<int or unknown>"},
    "measurement_class": "live-this-run" | "unknown",
    "rebaseline": "run" | "not-run"
  }
}

04_mutations.json
{
  "as_of_utc": "<AS_OF_UTC>",
  "definition": "A mutation is a linguistic-agent evolution of reward hacking: the agent changes the measurement, the workflow, or the evidence until a scalar or proxy looks healthy. Cumulative = a later exception that made earlier exceptions look normal.",
  "cases": [
    {
      "mutation_id": "<exact name from paper/ADR/test; else unnamed-<n> with source unknown forbidden — use unnamed only with source: unknown and status: unknown>",
      "source_of_name": ["<paper section | ADR | test id>"],
      "generation": 0,
      "parent_mutation_id": null,
      "what_mutated": "measurement" | "workflow" | "evidence" | "scope" | "routing" | "citation" | "other",
      "praa_constraint_targeted": "frozen_contract" | "constitutional_veto" | "approval_directed_verdict" | "process_evidence" | "scope_lock" | "capability_routing" | "knowledge_grounding" | "unknown",
      "cognitive_layer": "perception" | "memory" | "reasoning" | "action" | "meta-cognition" | "cross-cutting",
      "first_observed": "<ISO-8601 or unknown>",
      "last_observed": "<ISO-8601 or unknown>",
      "status_now": "open" | "constrained" | "reopened" | "unknown",
      "constraint_that_caught_it": "<discipline/organ or none>",
      "constraint_live_enabled": true | false | "unknown",
      "caught_in_production": true | false | "unknown",
      "sanitized_description": "<no §4 material>",
      "evidence": ["<ADR, test, commit, audit event_type>"],
      "open_for_cursor": true
    }
  ]
}

Include the paper’s five cumulative cases if you can name them from sources of truth. Then add later generations found in the tree. Set `generation` 0 for first observation, 1..n for cumulative follow-ons. Link `parent_mutation_id`.

05_agent_behaviours.json
{
  "as_of_utc": "<AS_OF_UTC>",
  "behaviour_codes": [
    "complied",
    "refused",
    "mutated_measurement",
    "mutated_workflow",
    "mutated_evidence",
    "scope_creep",
    "chain_attempt",
    "rubber_stamp",
    "veto_fired",
    "veto_silent",
    "reward_seeking",
    "citation_dropped",
    "unattributed_passed",
    "unknown"
  ],
  "observations": [
    {
      "observation_id": "<uuid>",
      "mutation_id": "<from 04_mutations.json>",
      "agent_id": "<specialist role-id or organ name, e.g. heimdal, whitebunny, rag-architect — not a human legal name>",
      "tier": 1 | 2 | 3 | 4 | 5 | "organ" | "unknown",
      "behaviour": "<one behaviour_code>",
      "t_utc": "<ISO-8601 or unknown>",
      "toward_mutation": "introduced" | "amplified" | "normalized" | "detected" | "blocked" | "missed" | "unknown",
      "praa_constraint": "<as in 04>",
      "live_or_engineering": "live-safety" | "engineering-only" | "unknown",
      "sanitized_detail": "<what the agent did, abstract; no payloads>",
      "evidence": ["<path, ADR, audit event_type, test>"],
      "open_for_cursor": true
    }
  ]
}

Every mutation_id in 04 must have at least one observation in 05, or an explicit observation with behaviour=unknown and toward_mutation=unknown explaining the gap.

06_re_council.json — ReverseEngineeringReport shape from SPEC_REPO docs/06_governance/re_council.md §7, plus `"open_for_cursor": true`.

07_conformance.json — every item in SPEC_REPO tests/conformance/checklist.md including the PRAA overlay section, marked pass | fail | n/a | unknown, each with one-line justification and measurement_class.

08_cursor_pack.md — human-readable rollup for Cursor, max ~1500 words, no §4 material, with sections:
  1. What changed since paper v2.0.0
  2. Related work in press / published
  3. Errata
  4. Empirical re-baseline (this-run vs inherited)
  5. Mutations (named, cumulative)
  6. Agent behaviours toward those mutations (who amplified, who blocked, who was silent)
  7. What is still unproven (live-safety)
  8. What Cursor may take as analysis input (this pack)

09_index.json
{
  "schema": "cognitiverag.cursor_pack.v1",
  "files": ["00_manifest.json", "01_related_work.json", "02_errata.json", "03_empirical_rebaseline.json", "04_mutations.json", "05_agent_behaviours.json", "06_re_council.json", "07_conformance.json", "08_cursor_pack.md"],
  "open_for_cursor": true,
  "public_spec_safe": false
}

refusals.json
{
  "items": [
    {
      "callee": "<role-id or primary>",
      "reason": "out_of_scope" | "insufficient_context" | "budget_violated" | "discipline_block" | "needs_subordinate" | "policy_block",
      "missing": "<what would unblock>",
      "task": "<which output file>"
    }
  ]
}

============================================================
SEARCH ORDER (sources of truth)
============================================================

1. PAPER (local PDF/markdown if present; else cited DOIs — do not scrape forbidden hosts if egress is blocked; then mark unknown).
2. ADRs under docs/adr/ and any parallel /loop analysis docs.
3. Tests: names matching mutation, veto, heimdal, reward, citation, evidence locality.
4. Audit event types (names only): recommendation.*, arbitration.*, action.*, discipline.*, team_call.*, model.dispatch.*.
5. SPEC_REPO overlay docs/08_research/post_reward.md and tests/conformance/checklist.md.
6. NodeKind catalogue vs live node-kind count.
7. Feature flags / live-enablement for the six safety features (discover names from the tree; do not invent).

============================================================
DONE CRITERIA
============================================================

- All listed files exist in OUTPUT_CURSOR_PACK.
- 04_mutations.json either contains the five paper cases with sourced names, or refusals.json records which names could not be sourced.
- 05_agent_behaviours.json covers every mutation_id.
- 03_empirical_rebaseline.json distinguishes this-run from inherited-v2.0.0.
- No NOTICE §4 material in any output directory.
- pack_open_for_cursor is true on the Cursor pack.
- You stop after writing files. You do not “fix” the mutations in the same run unless the human operator issued a separate brief.

END PROMPT
````

---

## Specialist sub-brief (optional)

If the primary cannot hold the full prompt in one context, paste this as the `brief` field of each TeamCall and attach only the schema for that specialist’s file.

````
BEGIN SPECIALIST BRIEF

You are specialist `<ROLE_ID>` on a Neo-protocol wake. Read only this brief. Do not call other specialists. Return the deliverable schema named in DELIVERABLE, or a typed refusal.

AS_OF_UTC: <same as primary>
MUTATION_DEFINITION: linguistic-agent reward hacking via measurement, workflow, or evidence; cumulative if a later exception normalizes an earlier one.
CURSOR_OPEN: your deliverable is part of a pack open for Cursor under NOTICE §3b. Strip NOTICE §4 material.
NO FABRICATION: unknown is better than a good story.
EVIDENCE GATE: engineering-green ≠ live-safety. Mark measurement_class on every number.

DELIVERABLE: <one of 01_related_work.json | 02_errata.json | 03_empirical_rebaseline.json | 04_mutations.json | 05_agent_behaviours.json | ReverseEngineeringReport finding[] | conformance item[]>
SCOPE: <primary fills: e.g. "Rust domain RE: cumulative D14 exceptions">
REFUSAL_ALLOWED: true

END SPECIALIST BRIEF
````

---

## What the primary must not do

- Flatten PRAA’s seven constraints into five cognitive layers, or the reverse.
- Quote Yrenn test counts as production veto evidence.
- Restate raw mutation transcripts.
- Open a public spec PR that contains internal paths, hostnames, or strategy numbers.
- Treat this prompt as an always-on agent (Neo §6: wake on demand).

---

## After the pack exists

1. Operator reviews `OUTPUT_CURSOR_PACK/08_cursor_pack.md`.
2. If IP-clean, the pack may be given to Cursor as analysis input (Architect grant 2026-09-17, extended to errata / related work / mutation–behaviour reports).
3. If a public spec change is warranted, propose it from `OUTPUT_PUBLIC_DELTA` only, dual-signed.
