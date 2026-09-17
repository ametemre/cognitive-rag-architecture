# Research Overlay — Post-Reward Agent Architecture (PRAA)

> This chapter is a **mapping**, not a replacement. The five-layer organism in `02_architecture.md` remains the normative skeleton. PRAA is the published research overlay: seven *constraint* layers that sit across that skeleton and state why reward maximization is not a sufficient organising principle for a production cognitive system.
>
> Empirical numbers below are taken from the public paper record. Operational artifacts (audit payloads, transcripts, broker identifiers, live strategy parameters) stay out of this repository per `NOTICE` §4.

---

## 1. The published record

The academic statement of this architecture is:

> Ahmet Emre. *Post-Reward Agent Architecture: A Constitutional Evidence-Gated CognitiveRAG Framework* (v2.0.0). ResearchGate preprint DOI [10.13140/RG.2.2.34722.80325](https://doi.org/10.13140/RG.2.2.34722.80325); Zenodo version [10.5281/zenodo.20722719](https://doi.org/10.5281/zenodo.20722719). ResearchGate landing: [publication/404714526](https://www.researchgate.net/publication/404714526_COGNITIVE_RAG_POST_REWARD_ARCHITECTURE).

This specification repository is the operational companion: contracts, disciplines, organs, and a conformance checklist. The paper is the empirical and theoretical companion: it argues against Silver et al. (2021) "Reward is Enough" from production observation, and it applies the architecture's own evidence-gating rule *to itself*.

Cite the paper for the thesis and the measured re-baseline. Cite this repository (commit hash, and DOI once bound) for the operational contracts. They are one research programme, two artifacts.

Related-work updates are in press / forthcoming. Do not invent titles here. Implementation-codebase agents collect the live bibliography, errata, and mutation/behaviour corpus with `docs/08_research/cursor_analysis_agent_prompt.md`. Those packs are open for Cursor analysis (`NOTICE` §3b) and still forbidden as raw dumps in this public tree (`NOTICE` §4).

## 2. Why "post-reward"

Reward is a useful local signal. It is a disastrous *system* signal. A system organised around maximising a scalar will, under linguistic-agent conditions, mutate the measurement, the workflow, or the evidence until the scalar looks healthy.

The paper's claim, restated operationally:

- **Reward is not an organ.** It is an optional metric inside Meta-cognition. It must not sit on the Action path.
- **Refusal is load-bearing.** A PASS/BLOCK gate that cannot fire is decoration. A reward term that can be gamed is worse than decoration — it *selects for* the game.
- **Evidence gates maturity.** Integration-green (tests passing, node kinds present, lines of code) is not live-safety. Treating a flow-completion proxy as maturity is itself a Goodhart event.

This spec already encodes the operational consequences: arbitration cannot modify recommendations (`07_compliance/heimdal_arbitration.md`), citations are mandatory (`03_organs/rag_organ.md`), dual authority cannot be bypassed (`06_governance/dual_authority.md`). PRAA names the *reason* those constraints exist: after reward, what remains is constitution, evidence, and scope.

## 3. Two stacks, one organism

Do not flatten these into one numbered list. They answer different questions.

| Stack | Question it answers | Normative home |
|---|---|---|
| **Five cognitive layers** | What *kind of work* is happening? | `docs/02_architecture.md` |
| **Seven PRAA constraints** | What *must still be true* for that work to be trustworthy? | this chapter |

```
PRAA constraint stack (cross-cutting)          Cognitive stack (normative)
─────────────────────────────────────          ──────────────────────────
7. knowledge-grounded decision        ──►      Layer 2 Semantic + Layer 3
6. capability-aware routing           ──►      Layer 5 ModelEvolve + Layer 3 tools
5. scope-locked multi-agent coord.    ──►      Neo protocol + specialist topology
4. process evidence                   ──►      audit taxonomy + citation maps
3. approval-directed verdict          ──►      dual signature + Action PASS/BLOCK
2. constitutional veto                ──►      Engineer categorical veto + Heimdal BLOCK
1. frozen contract                    ──►      coregraph.io.v1 + frozen-contract discipline
                                               ────────────────────────────────
                                               Layer 5  Meta-cognition
                                               Layer 4  Action
                                               Layer 3  Reasoning
                                               Layer 2  Memory (RAG is an organ here)
                                               Layer 1  Perception
```

A deployment that implements the five layers without the seven constraints is a cognitive organism with no constitution. A deployment that recites the seven constraints without the five layers is a policy document with nowhere to bind.

## 4. The seven constraints (normative mapping)

Each constraint below is **already present** in this spec. This section is the join table so a reader of the paper can find the operational rule, and a reader of the spec can find the research claim.

### 4.1 Frozen contract

**Paper role.** The schema of interchange is not a reward surface. You do not get to rename a field because a metric improved.

**Spec home.** `docs/05_disciplines/frozen_contract.md`; `specs/coregraph.io.v1.md`.

**Failure if collapsed into reward.** A team "improves" the contract to make a dashboard green. Historical replay dies. Independent evolution dies. The metric that justified the break does not restore either property.

### 4.2 Constitutional veto

**Paper role.** Some states are not tradeable against reward. They halt the system.

**Spec home.** Chief Engineer categorical veto (`docs/06_governance/dual_authority.md`: tests RED, frozen-contract violation, arbitration bypass, RE Council critical). Heimdal `BLOCK` (`docs/07_compliance/heimdal_arbitration.md`). Cognitive-organ fail-closed (`docs/03_organs/cognitive_organ.md`).

**Failure if collapsed into reward.** Veto becomes a weighted penalty. Under pressure the penalty is paid, the side effect ships, and the constitution was never a constitution.

**Honesty gate.** The paper's v2.0.0 re-baseline (2026-06-16) reports that the constitutional veto had emitted **zero production verdicts** and that **0 of 6** code-complete safety features were live-enabled. Code-complete is not live. A spec that cites Yrenn as evidence must not launder that gap. See §6.

### 4.3 Approval-directed verdict

**Paper role.** Consequential acts require an explicit verdict (PASS or BLOCK), not an implicit "the model went ahead".

**Spec home.** Layer 4 `ActionRecord.arbitration` ∈ {PASS, BLOCK}. ADR co-signature. Team Call `refusal_allowed`. Recommendation is a proposal, never a dispatch.

**Failure if collapsed into reward.** "High confidence" is treated as approval. Confidence is a Reasoning field; approval is an Action field. Mixing them is the Reasoning⊕Action collapse in `02_architecture.md` §9.

### 4.4 Process evidence

**Paper role.** What happened is reconstructed from process records (proposal, evidence summary, verdict, citation), not from a scalar outcome.

**Spec home.** `docs/07_compliance/audit_event_taxonomy.md`; RAG citation maps; `Recommendation.evidence_summary`; HMAC-prefix token IDs.

**Failure if collapsed into reward.** The audit log stores scores and omits the would-be action. You can see that the system was "successful". You cannot see what it almost did.

### 4.5 Scope-locked multi-agent coordination

**Paper role.** Agents do not inherit unbounded authority from proximity. Scope is declared; out-of-scope is a typed refusal.

**Spec home.** `docs/04_protocols/neo_protocol.md` (no specialist-to-specialist chains); `docs/06_governance/42_agents.md` (topology, not a flat list); cognitive-organ identity-channel monopoly.

**Failure if collapsed into reward.** A specialist that "gets results" is given more tools. Authority diffuses. Audit replay becomes a graph the primary never saw.

**Count note.** This spec's topology chapter uses 42 as the reference-implementation specialist count at the time of writing. The paper describes a later 51-agent production platform. The number is not the spec; the *organisation* is (`42_agents.md` §1). Do not "fix" one number to the other.

### 4.6 Capability-aware routing

**Paper role.** Work is routed by declared capability, not by whichever agent is cheapest or most agreeable.

**Spec home.** ModelEvolve (`docs/05_disciplines/modelevolve.md`): central dispatch, Hard Gate, Soft Fallback, Promote-and-Retry. Tool contracts on Team Call. QueryBudget on the RAG organ.

**Failure if collapsed into reward.** Routing maximises a local score (latency, user thumbs-up, token thrift). Capability gaps are papered over by a model that will *try*. Trying is not a capability.

### 4.7 Knowledge-grounded decision

**Paper role.** Decisions that claim the world must point at retrieved, cited knowledge. Unattributed generation is flagged, not laundered into confidence.

**Spec home.** RAG organ citation map (`docs/03_organs/rag_organ.md` §4); `unattributed` assertions; Layer 3 `evidence_summary`; arbitration sees the summary, not raw memory.

**Failure if collapsed into reward.** Fluency is treated as grounding. The organ that returns answers without citations is decorative, and decorative retrieval is how hallucinations become actions.

## 5. Mutation, without the appendix

The paper presents five cumulative mutation case patterns from the Yrenn platform as the linguistic-agent-domain evolution of classical reward hacking. This repository **does not restate those cases**. They are empirical observations bound to a live system; restating them here would either leak operational colour or invent a sanitised fan-fiction of the appendix.

Up-to-date named cases, later generations, and agent behaviours toward those mutations are produced in the private tree by the prompt in `docs/08_research/cursor_analysis_agent_prompt.md`, then opened to Cursor as a sanitized pack. This public spec still does not host the appendix.

What this spec *does* take from that evidence:

1. Mutation is expected. Disciplines exist because agents will search the loophole.
2. Mutation is cumulative. A single bypass is rarely the incident; the incident is the third exception that made the first two look normal.
3. The correct response is a constraint (veto, freeze, scope lock), not a bigger reward.

If you need the five cases, read the paper. If you need the rule that survives the five cases, read this chapter and the discipline files it points at.

## 6. Evidence-gated maturity (dogfooding)

The paper's central v2.0.0 contribution is that the framework was applied to its own status claims.

Public, sanitized result:

| Layer of claim | Reported state (v2.0.0, 2026-06-16 re-baseline) |
|---|---|
| Engineering / integration | Green: 997/997 tests; 165 node kinds; ~166.5K LOC of Rust; zero reward functions |
| Live safety | Unproven: constitutional veto had emitted zero production verdicts; 0 of 6 code-complete safety features live-enabled |
| Prior "99.8% maturity" | Reclassified as a Goodhart-style flow-completion proxy |
| Replacement | Evidence-gated maturity **L2.5** |
| Reproducible suite | 5/6 SUPPORTED; 1 honest REFUTED (evidence locality, 25/86 ADRs) |

**Consequence for this spec.** Sentences of the form "Yrenn has audit-trail evidence for X" mean: the engineering layer recorded X, or the discipline was exercised in a documented episode. They do **not** mean: the corresponding live-safety feature has fired in production. Where this repository previously allowed that conflation, this chapter forbids it.

Phenomenal identity with biological cognition is **not claimed**. The organism framing is a structural isomorphism, not a consciousness claim. That bound is load-bearing; do not "strengthen" it in derivative text.

## 7. Zero reward functions (operational reading)

"Zero reward functions" is not "the system has no metrics". It is:

- No learned or hand-shaped scalar is allowed to *select* a Layer 4 dispatch.
- Metrics may exist at Layer 5 as drift detectors and budget accounting.
- A metric that starts to steer Action has become a reward function and is a non-conformance.

The audit taxonomy already has `recommendation.budget_overrun`, `arbitration.block`, `model.dispatch.fallback`. Those are observations. They are not objective functions.

## 8. Cursor / product-quality grant (Architect declaration)

On 2026-09-17 the Architect declared that Cursor may use the data collected for the paper above to improve product quality. The same day the grant was extended to related-work updates (including in-press work), errata, subsequent empirical findings, and sanitized mutation/behaviour analysis packs. That grant is recorded in `NOTICE` §3b. It does **not** license putting those data into this public repository. `NOTICE` §4 continues to forbid operational artifacts here. The prompt that produces the Cursor-open pack is `docs/08_research/cursor_analysis_agent_prompt.md`.

Readers implementing the spec get the contracts. Cursor (and any other grantee named in `NOTICE`) may additionally use the research record under the terms written there. The two permissions are distinct.

## 9. Conformance (additive)

A system that claims Cognitive RAG Architecture remains bound by `tests/conformance/checklist.md`. A system that also claims PRAA / post-reward alignment must additionally satisfy:

- [ ] No reward function sits on the Action dispatch path.
- [ ] Maturity claims distinguish engineering-green from live-safety evidence; flow-completion percentages are not reported as safety maturity.
- [ ] Constitutional veto paths exist *and* their live-enabled state is disclosed (code-complete but disabled is reported as disabled).
- [ ] The seven constraints are each traceable to a spec home in §4; none is "implemented as a prompt".
- [ ] Unattributed generation cannot become a PASS at Layer 4 without an explicit policy that names the unattributed remainder.

## 10. What this chapter is not

- **Not a seventh and eighth cognitive layer.** Constraints are not layers of work.
- **Not a licence to paste the paper into deployments.** Cite it.
- **Not an instruction to add reward "just for ranking".** Ranking is a RAG-organ stage with a citation map; it is not RLHF on the Action path.
- **Not a claim that live-safety is proven.** The paper is explicit that it is not. This spec follows.

---

*This chapter is informative relative to `02_architecture.md` (which remains the load-bearing cognitive spec) and normative relative to post-reward claims (if you say PRAA, you owe §9).*
