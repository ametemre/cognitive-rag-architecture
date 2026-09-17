# Motivation

> Why this architecture exists, written for the reader who has not yet decided whether to invest the time in the spec.

## The problem

Production AI systems handling non-trivial work — financial decisioning, regulatory advisory, security-relevant automation — are being deployed faster than the discipline to build them is being written down. The deployment pattern is:

1. A team builds a RAG pipeline. It works on a demo.
2. The team adds tools, retries, prompts, guardrails. The pipeline is now a tangle.
3. The team adds an audit log. The audit log is the only thing that knows what the system actually did.
4. Something goes wrong. The audit log explains *what* happened but not *why* the system was structured to allow it.
5. The team rewrites. The rewrite has the same shape, because the failure mode was structural, not local.

This pattern repeats because RAG-as-system, rather than RAG-as-organ, is the implicit architecture in most public material. There is no widely-cited specification of *what the rest of the system should look like*.

This repository is one such specification.

## What "RAG is one organ" means in practice

If you collapse retrieval, ranking, decision, side-effect, and self-monitoring into a single pipeline, you get a system that:

- cannot answer "what did we almost do" (no Action layer)
- cannot answer "is the system getting worse" (no Meta-cognition)
- cannot replay an event from last week (no Episodic memory separate from working memory)
- cannot prove a side effect was authorized (no arbitration record)

If you separate them — five layers, contracts between layers, refusal as a first-class outcome at Layer 4, drift detection at Layer 5 — you get a system that can answer those questions on demand.

Separation is necessary and not sufficient. A system that still *steers* Layer 4 with a reward scalar will mutate the measurement until the scalar looks healthy (classical reward hacking, in linguistic-agent clothing). The published companion paper names the alternative **Post-Reward Agent Architecture**: constitution, verdict, evidence, and scope instead of reward-as-organiser. Mapping: `docs/08_research/post_reward.md`.

The cost of separation is upfront discipline. The cost of *not* separating is the rewrite in step 5 above.

## Why this is published as a spec, not as code

Three reasons:

1. **The architecture is the contribution.** The implementation is a particular instantiation; many valid implementations exist. Publishing the implementation is publishing artefacts whose value to the open ecosystem is asymmetric (broker patterns, key-handling, audit schemas — see `SECURITY.md`).
2. **Forking a spec is healthier than forking a system.** A spec invites independent implementations that test the architecture's portability. A system invites copies that drift.
3. **Disciplines are spec-shaped.** D14 ("no periodic IO"), D17 ("source-unique naming"), ModelEvolve, dual authority — these are rules about how implementations should behave. They are not code.

## The audience

This spec is for:

- Engineers building production AI systems who have hit the failure pattern above and want a structured alternative.
- Researchers in cognitive architectures who want to see what happens when ACT-R / SOAR / CoALA-style decompositions are applied to LLM-era production systems.
- Reviewers and auditors who need a reference posture against which to evaluate a deployed system.

It is **not** for:

- Readers looking for a tutorial on RAG. (Plenty exist; this isn't one.)
- Readers expecting a runnable system. (See `reference-implementation/yrenn-pointer.md`.)
- Readers expecting a marketing piece for a product. (There is no product.)

## How to read the rest

| If you want | Read |
|---|---|
| The architecture itself | `02_architecture.md` |
| Why RAG is one organ, not the system | `02_architecture.md` §4-5 |
| Why reward is not the organiser (PRAA overlay) | `08_research/post_reward.md` |
| Exact prompt for mutation / errata / related-work packs | `08_research/cursor_analysis_agent_prompt.md` |
| The disciplines that make a deployment survive | `05_disciplines/` |
| The governance that prevents drift | `06_governance/` |
| The audit / arbitration posture | `07_compliance/` |
| The reference implementation's existence (and absence) | `reference-implementation/yrenn-pointer.md` |
| How to know whether your implementation is conformant | `tests/conformance/checklist.md` |
