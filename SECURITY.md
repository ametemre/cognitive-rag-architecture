# Security Policy

> This is a public **specification** repository. The **reference implementation is private and token-gated**. Read this policy in full before integrating any of the patterns described here, before forking, and before reporting an issue.

---

## 1. Why the implementation is private

The reference implementation (Yrenn) integrates with live brokerage execution, audit trails, MCP key management, and a key-bearing cognitive organ ("WhiteBunny") that holds three monopolies: key custody, git authority, and identity-channel arbitration. Publishing the implementation would publish:

- broker integration patterns specific to live trading accounts
- key-handling code for credentials whose compromise has financial blast radius
- audit-store schemas tied to a specific risk-gate doctrine

None of those benefit the open ecosystem. The **architecture** does. That asymmetry is the reason for the SPEC-ONLY posture.

If you require integration access to the reference implementation, see [§5 Reference Implementation Access](#5-reference-implementation-access).

## 2. Reporting a vulnerability

This repository contains specifications, not running code. Most security-relevant feedback will be one of:

| Type | How to report |
|---|---|
| **Specification flaw** (a pattern that, if implemented as written, would create a vulnerability) | GitHub Security Advisories (private) — *do not* open a public issue |
| **Discipline gap** (e.g., D14 or D17 wording allows a bypass we missed) | GitHub Security Advisories (private) |
| **Reference implementation vulnerability** | Out of scope here; route via the access channel in §5 |
| **Licensing / attribution concern** | Open a public issue *if and only if* it does not reveal exploitation detail |

**Disclosure window:** We commit to acknowledge within 7 calendar days. We do not commit to a fixed remediation timeline for spec changes; spec revisions require dual-signature review and may take longer than typical CVE windows. We will keep reporters updated.

**No bounty program.** This is a research/architecture repository, not a product. We will credit reporters in the changelog if they wish.

## 3. Threat model (what this spec assumes)

The architecture assumes:

1. **Adversaries can read the spec.** Nothing in the spec relies on obscurity.
2. **Implementations vary.** A correct implementation of this spec is *necessary but not sufficient* for security; deployment posture matters.
3. **Key custody is the trust root.** If WhiteBunny (or your equivalent key-bearing organ) is compromised, no other discipline saves you. Treat it accordingly.
4. **Audit trails are append-only and tamper-evident.** A spec implementation that writes mutable audit logs is non-compliant.
5. **The five disciplines are non-negotiable.** Frozen contract, D14, D17, ModelEvolve, dual authority. Removing any one collapses the security argument.

What the spec does **not** assume:
- That you have hardware security modules (recommended, not required by spec)
- That you run on-premise (deployment-agnostic)
- That you use any specific LLM vendor (vendor-agnostic, but ModelEvolve discipline applies)

## 4. Forbidden information in this repository

The following content **must never appear** in this public repository, in commit messages, in issues, or in PRs:

- broker account numbers, server names, or login identifiers
- API keys, bearer tokens, MCP credentials, webhook URLs
- live strategy parameters (specific thresholds, position sizes, stop levels)
- audit-store records from real deployments
- internal hostnames, tunnel hostnames, IP addresses of production systems
- transcripts of actual user-AI conversations from a deployed instance

If any of the above is found in this repository, it is a **leak** and falls under §2 reporting.

## 5. Reference implementation access

The reference implementation is **not openly distributed**. Access is granted case-by-case for:

- academic collaboration (citation-bearing research)
- security research with prior agreement
- regulatory or compliance review

To request access, do **not** open a GitHub issue. Use the contact channel listed in `CITATION.cff` (when populated). All access is logged in the implementation's audit store; the request itself becomes part of the record.

## 6. Cryptographic posture (for implementers)

When implementing this spec:

- **Token rotation:** 2-slot design (current + previous-grace), rotation interval ≤ 7 days. The grace slot exists for orderly rotation, not as a fallback.
- **Token IDs in audit:** never log token values; log HMAC(audit-key, token) with a 16-char hex prefix.
- **Bind locality:** key-bearing services bind to loopback only; remote access goes through an authenticated tunnel (e.g., Cloudflare Tunnel + Access).
- **Read-only bridges:** any cross-instance bridge is GET-only with an explicit allowlist.
- **Allowlist drift detection:** boot-time hash of the allowlist set, recomputed per request; mismatch triggers immediate fail-closed.

These are spec-level requirements, not optional hardening.

## 7. Cross-instance discipline

If multiple AI instances participate in development or operation of an implementation, the cross-instance discipline pattern applies:

- key/endpoint/credential requests across instances are categorically refused
- queries about identity-channel ("who is X for whom") route to the human authority
- frozen contract is binding on all instances simultaneously

Implementations that route trust between AI instances without these constraints are not compliant with this spec.

## 8. Reporting checklist

Before reporting, please confirm:

- [ ] You read §4 and your report does not contain forbidden information
- [ ] You used GitHub Security Advisories (private) for vulnerability or discipline-gap reports
- [ ] If reporting a spec flaw, you cited the specific section/version
- [ ] You understand spec changes are dual-signature and may take time

Thank you for reading this in full.

---

*Last updated: 2026-05-09. This policy is itself subject to dual-signature review.*
