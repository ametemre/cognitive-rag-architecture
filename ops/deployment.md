# Ops — Deployment Posture

> Default deployment posture for a system implementing this architecture. The shape, not the specific tools, is what the spec endorses; substitute equivalent tooling as your environment requires.

---

## 1. The default

| Surface | Posture |
|---|---|
| All key-bearing services (cognitive organ) | **Loopback bind only** |
| All Memory-layer stores (audit, vector, episodic) | Local network or loopback; never public |
| All inter-layer IPC | Local socket / file / shared memory |
| Public read access | Authenticated tunnel (e.g., Cloudflare Tunnel + Access) |
| Public write access | Disabled by default; admit per-path under dual-signature ADR |

The default is restrictive on purpose. Opening a port is an explicit ADR; closing one is the default. The opposite default (open by default, restrict per ADR) produces accidents that this posture prevents.

## 2. Why loopback by default

A service that binds to `0.0.0.0` (any interface) is one config-rotation accident away from being on the public internet. Binding to `127.0.0.1` (loopback) makes the network surface the *config*, not the bind:

- To expose a service publicly, you configure a tunnel.
- The tunnel has its own auth layer.
- The service has its own auth layer (defense in depth).
- Removing the tunnel removes public access cleanly.

A service that binds to `0.0.0.0` and relies on a firewall rule is one firewall-rule revert away from exposure. Loopback is structural; firewall is operational. Structural beats operational in security.

## 3. Tunnel selection (recommended)

The reference posture uses **Cloudflare Tunnel + Access** because:

- TLS automation (no cert management).
- Authentication layer (OAuth / SSO) provides identity at the tunnel boundary.
- Audit hook (Logpush API) integrates with the audit-event taxonomy.
- Free retention (7 days) for low-volume deployments.

Alternatives:

| Tunnel | Tradeoff |
|---|---|
| **ngrok** | Similar shape; audit and retention are paid features |
| **Tailscale** | WireGuard-based mesh; broader network surface than needed for this posture |
| **Raw WireGuard** | Self-managed; no integrated auth or audit |

Pick the one whose default audit / auth posture matches your discipline. If the tunnel does not have its own auth, the bearer-token layer in the service must carry the full burden, which is doable but more fragile.

## 4. The cross-instance bridge proxy

If the deployment exposes a *read-only* surface to a peer instance (per `04_protocols/handshake.md`), implement it as a **separate proxy** in front of the cognitive organ:

```
Peer instance (remote)
        │
        ▼
  Tunnel (TLS + auth)
        │
        ▼
  Bridge proxy (read-only, allowlisted, redacting)
        │
        ▼  (loopback, internal auth)
  Cognitive organ
```

The bridge proxy's properties:

- Binds to loopback only (the tunnel terminates locally).
- GET-only; write methods return 403.
- Path allowlist as `frozenset`; allowlist drift detection on every request.
- Egress redaction per `07_compliance/audit_event_taxonomy.md` §6.
- 2-slot bearer token; 7-day rotation; HMAC-keyed token IDs in audit.
- Rate limiter per origin (token bucket).
- `ENABLE_REMOTE` flag default `false`; remote IP without flag returns 503.

A bridge proxy that lacks any of these is non-conformant. The properties together define the read-only public surface.

## 5. The audit egress mirror

Audit events accumulate locally in append-only storage. For observability or compliance, a *mirror* may forward redacted records to an external system (Grafana, Splunk, third-party SIEM):

- The mirror is read-only on the source; events are not deleted from the local store.
- Egress redaction is applied (Heimdal fields, broker patterns, secret keys, embedded base64).
- The mirror's retention is *separate* from local retention; mirror can be short, local must be long.
- The mirror is a downstream observer, not a backup; if the local store is lost, the mirror cannot reconstruct it.

## 6. Replica counts (load-bearing)

| Component | Replica count | Reason |
|---|---|---|
| Cognitive organ | **Exactly 1** | Multi-replica defeats rotation atomicity |
| Bridge proxy | 1 (or N behind a stateless LB) | Stateless; can scale horizontally if needed |
| Audit store | 1 primary + replicas for read-only HA | Append-only consistency requires single writer |
| Reasoning runners | N (deployment-dependent) | Stateless; scale on load |
| Memory stores (vector, episodic) | Per their own replication semantics | Out of spec scope |

The **exactly-1** constraint on the cognitive organ is the most violated property in production deployments. Convenience wants horizontal scaling; the discipline forbids it for this organ.

## 7. Boot order

Recommended boot sequence:

1. **Audit store** — must be writable before any other component starts.
2. **Cognitive organ** — loads keys, opens loopback bind.
3. **Memory stores** — vector, episodic, working.
4. **Reasoning runners** — depend on Memory and Cognitive organ.
5. **Action dispatchers** — depend on Reasoning + Arbitration.
6. **Bridge proxy / public tunnel** — opened last, after all internals are ready.

Boot failures cascade: if the audit store is unavailable, the rest of the system fails closed (refusing to operate without audit). This is a feature; "best effort with no audit" is not a posture this spec accepts.

## 8. Health checks

Each component exposes a `GET /health`:

- 200 with body `{status: "ok", details: ...}` when ready.
- 503 with body `{status: "degraded", reason: ...}` when not ready.
- The endpoint is on loopback or behind the tunnel auth; it is **not** public-anonymous.

Public-anonymous health endpoints are a probe surface; the discipline forbids them.

## 9. Conformance checks

- [ ] No service binds to `0.0.0.0` directly. All services bind to loopback.
- [ ] Public access is via authenticated tunnel.
- [ ] The cognitive organ has exactly one replica.
- [ ] The bridge proxy enforces all §4 properties.
- [ ] The audit store is the first component to come up and the last to go down.
- [ ] Boot sequence is documented and rehearsed.
