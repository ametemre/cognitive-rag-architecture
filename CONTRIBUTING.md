# Contributing

Thank you for your interest in this specification. Contributions to the **spec, disciplines, and governance** are welcome. The reference implementation (Yrenn) is private and accepts no external PRs by design.

## What you can contribute

| Category | Where | Review |
|---|---|---|
| Spec clarification | `docs/`, `specs/` | Single-author review acceptable |
| PRAA / research overlay mapping | `docs/08_research/` | Single-author review acceptable unless it rewrites a discipline definition |
| Cursor-open analysis prompt | `docs/08_research/cursor_analysis_agent_prompt.md` | Spec clarification; filled packs stay in the implementation tree |
| Discipline refinement (D14, D17, ModelEvolve, frozen contract, dual authority) | `docs/05_disciplines/` | **Dual signature required** |
| Governance change (authority model, RE Council, agent topology) | `docs/06_governance/` | **Dual signature required** |
| Conformance checklist additions | `tests/conformance/` | Single-author + RE Council notification |
| Typo, formatting, link fix | anywhere | Single-author |

## Dual-signature review

Discipline and governance changes require co-signature from:
- **Chief Architect** — strategic / scope authority
- **Chief Engineer** — engineering / contract / audit authority

Neither bypasses the other. If the two signatures conflict, the change does not land. This is the same dual-authority pattern documented in the spec itself — applying it here is not bureaucracy, it is dogfooding.

## What we will not accept

- PRs that add new restrictions to the existing licenses
- PRs that paraphrase or "improve" the discipline definitions in ways that weaken the constraints they encode
- PRs that introduce information forbidden by `NOTICE` §4 (broker artifacts, keys, transcripts, hostnames)
- PRs that rename core terms without explaining what concrete confusion the rename resolves

## Reporting issues

- Spec flaws or discipline gaps that have **security implications** → use GitHub Security Advisories (see `SECURITY.md` §2). **Do not** open a public issue.
- Spec ambiguity, typos, layout problems → public issue, normal flow.

## License of contributions

By submitting a PR you agree your contribution is licensed under the same terms as the surrounding files — `CC-BY-SA-4.0` for documentation and `Apache-2.0` for code. The Apache-2.0 contribution clause (§5) applies to code contributions.

## Tone

This is a discipline-heavy specification. Reviews can be direct. We aim to be brief and concrete; we expect the same in return. No personal attacks; everything else is in scope.
