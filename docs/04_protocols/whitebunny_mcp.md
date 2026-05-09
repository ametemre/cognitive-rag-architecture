# Protocol — Cognitive Organ as MCP Service ("WhiteBunny pattern")

> This chapter describes the **protocol surface** of the cognitive organ: its tool catalogue, transport, request/response shapes, and discipline boundaries. The organ itself is documented in `docs/03_organs/cognitive_organ.md`; this chapter is how callers talk to it.

---

## 1. Why MCP

MCP (Model Context Protocol) is a typed-tool protocol for letting an AI agent invoke external capabilities. The cognitive organ exposes its capabilities as MCP tools because:

- MCP enforces typed inputs/outputs at the protocol level (no free-form invocation).
- MCP transports are well-documented (stdio, SSE, HTTP) and the organ can pick whichever fits its deployment.
- MCP tool discovery makes the catalogue explicit; an agent that can't see a tool can't call it.

The cognitive organ being an MCP service is not the spec requirement; *being* a typed-surface key-bearing service *is*. MCP is the recommended implementation. A deployment using a different typed protocol (gRPC, OpenAPI, etc.) is also conformant if it preserves the type and discipline guarantees.

## 2. Tool catalogue (minimum)

### 2.1 Key custody tools

| Tool | Input | Output | Notes |
|---|---|---|---|
| `keys.list` | `{scope: string}` | `[{key_id, label, created_at, last_used_at}]` | Returns metadata only; key values never returned |
| `keys.use` | `{key_id, operation: enum}` | `{result: bytes, audit_ref: UUID}` | The organ performs the operation; caller never sees the key |
| `keys.rotate` | `{key_id}` | `{new_audit_ref: UUID}` | Atomic; writes audit event |
| `keys.revoke` | `{key_id, reason: string}` | `{audit_ref: UUID}` | Used in compromise drill; SLA <60s |

### 2.2 Git authority tools

| Tool | Input | Output | Notes |
|---|---|---|---|
| `git.clone` | `{remote_url, dest_path}` | `{commit_hash, audit_ref}` | Uses organ's credentials |
| `git.commit` | `{repo_path, files[], message, signed: bool}` | `{commit_hash, audit_ref}` | Signed commit if GPG infra present |
| `git.push` | `{repo_path, remote, branch, force: bool}` | `{remote_hash, audit_ref}` | `force` requires dual-signature gate |
| `git.tag` | `{repo_path, tag, signed: bool}` | `{tag_ref, audit_ref}` | Releases use signed tags |
| `git.status` | `{repo_path}` | `{branch, clean: bool, ahead: int, behind: int}` | Read-only |

### 2.3 Identity-channel tools

| Tool | Input | Output | Notes |
|---|---|---|---|
| `identity.who_is` | `{handle: string}` | `{role: enum, registered: bool, audit_ref}` | Returns from pre-registered table; unknown handles are `registered: false` |
| `identity.surface_to_human` | `{question: string, urgency: enum}` | `{routed: true, ticket_ref}` | Surfaces to human authority; never answered by peer instance |

### 2.4 Audit tools

| Tool | Input | Output | Notes |
|---|---|---|---|
| `audit.log` | `{event_type, payload}` | `{event_id, hmac_token_id}` | Append-only; payload size logged, content not |
| `audit.query` | `{filter, redaction: enum}` | `[{event_id, ...}]` | Read-only; redaction applied per `07_compliance/audit_event_taxonomy.md` §6 |

## 3. Transport

The organ supports at least one of:

- **stdio** — for in-process embedding (the agent and the organ share a process boundary).
- **HTTP localhost (loopback)** — for cross-process on the same host.
- **HTTP via authenticated tunnel** — for cross-host. The tunnel itself authenticates; the organ adds its own bearer-token layer (defense in depth).

The organ **does not** bind to a public network interface directly. Public exposure is always tunnel-mediated.

## 4. Auth layering

A request to the organ passes through, in order:

1. **Transport auth** (TLS + tunnel auth, if remote).
2. **Bearer token** (organ-issued; 2-slot rotation; 16-char HMAC ID logged in audit).
3. **Origin header** (`X-Bridge-Origin`); requests without an origin header are rejected at 400.
4. **Allowlist check** for read paths; non-allowlisted paths return 403.
5. **Read-only check**; write methods (POST/PUT/DELETE) on the public-bridge variant return 403.
6. **Rate limit** per origin (token bucket, deployment-tunable).

Any layer rejecting the request produces an audit event with reason. Layers fail closed.

## 5. Allowlist drift detection

The allowlist is a `frozenset` (immutable in process memory). The organ:

1. Computes a hash of the allowlist at boot.
2. Recomputes on every request.
3. Halts immediately if the hashes differ.

Allowlist drift is the failure mode where in-memory state was mutated by a code path that should not have had write access. Drift detection is cheap to run and catches a class of compromises that file-checksum monitoring misses.

## 6. Request/response shapes

### 6.1 Request

```
POST /<tool-path>
Authorization: Bearer <token>
X-Bridge-Origin: <origin-id>
Content-Type: application/json

{
  "tool":     "<tool-name>",
  "request_id": "<UUID>",
  "input":    { ...tool-specific... }
}
```

### 6.2 Response (success)

```
200 OK
Content-Type: application/json

{
  "request_id": "<echo>",
  "ok":         true,
  "output":     { ...tool-specific... },
  "audit_ref":  "<event UUID>"
}
```

### 6.3 Response (refusal)

```
4xx (varies by reason)
Content-Type: application/json

{
  "request_id": "<echo>",
  "ok":         false,
  "error":      "<machine-readable category>",
  "reason":     "<one-line human-readable>",
  "audit_ref":  "<event UUID>"
}
```

The organ never returns 5xx for policy refusals. 5xx is reserved for the organ's own failures (e.g., key store unreachable). Distinguishing these in audit is load-bearing.

## 7. Conformance checks

- [ ] Tool catalogue is discoverable; an agent can list tools without calling them.
- [ ] Inputs and outputs are typed; free-form payloads are rejected at validation.
- [ ] Auth layering (§4) is enforced in order; skipping a layer is a non-conformance.
- [ ] Allowlist drift detection runs every request, not periodically.
- [ ] Audit events are HMAC-keyed; token values never appear in logs.
- [ ] Bind locality (loopback only direct; public via tunnel) is enforced; environment override is forbidden.

## 8. Reference implementation evidence

Yrenn's WhiteBunny exposes the §2 tool catalogue (with deployment-specific extensions) over an HTTP loopback transport. A separate bridge proxy (`tools/wbunny_bridge_proxy.py` in the implementation repo) provides the public-surface variant: read-only, allowlist-driven, with multi-pass redaction on egress per `07_compliance/audit_event_taxonomy.md` §6.
