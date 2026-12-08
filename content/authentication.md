---
title: Create and scope an API key
description: Create and protect Culva API keys, choose least-privilege memory scopes, and configure authentication for hosted proxy and MCP clients.
mode: how-to
published: 2026-08-19
updated: 2026-12-05
applies_to: Culva Ledger
---

# Create and scope an API key

After this page you can configure a scoped API key for Culva endpoints such as `https://api.culva.dev/v1`.

Prerequisite: Open the Culva Console to create a key.

## 1. Set the authorization header

Use the key with each request to an Culva endpoint:

```
Authorization: Bearer culva_live_...
```

Anthropic-dialect clients may use [`x-api-key`](proxy-api.html) instead, an alternative authentication header. Both headers work.

## 2. Choose scopes

Grant only what the integration needs:

| Scope | Allows |
|-------|--------|
| `gateway:invoke` | Call `/v1/chat/completions`, `/v1/responses`, or `/v1/messages`. A memory-only key gets `403`. |
| `memory:write` | Save memory through MCP `remember` or automatic ingest |
| `memory:read` | Recall memory, read evidence, and query status |
| `memory:delete` | Delete sources and purge memory |
| `memory:partition` | Select an end-user partition |
| `receipt:read` | Query request receipts |

The [data plane API](data-plane.html) uses `memory:write`, `memory:read`, and `memory:delete` for saving, reading, and purging. A deletion certificate also needs `audit`.

Read and write scopes set the Hosted Provider Proxy's default memory mode. [`x-culva-memory-mode`](proxy-api.html), a header that can lower the default memory mode, may lower that mode but cannot raise it above the key's limit.

## 3. Protect each key

Give each agent its own API key. The key limits which memory actions it can use; it does not expose your console session or provider keys.

Create one key per agent or environment. Revoke and rotate a key if you suspect exposure. Never commit a key: a committed `spm_live` key remains usable until revoked. Culva does not log keys, and receipts contain no key material.

An OAuth access token is bound to the key that authorized it. Revoking the key stops the key and every token it issued, before the token's own expiry. A malformed bearer value returns `401` with `AUTH_INVALID` rather than a server error.

Console sign-in is separate. A leaked agent key cannot open the console, and a console session cannot retrieve provider secrets.

## 4. Configure Local Proxy

Local Proxy keeps the Culva key and provider key in protected local configuration. It gives the downstream harness a separate random local token. The provider key goes only to the configured upstream; the Culva key goes only to hosted memory endpoints.

Treat all three values as secrets. `culva config` masks them; `culva config token` intentionally prints the local harness token.

## 5. Partition end users

One application key can serve multiple users. Add `memory:partition` and send a stable opaque [`user_partition`](mcp-tools.html#parameters), a stable identifier for one end user, with MCP `remember`, `recall`, and `read` calls. MCP `delete` and `status` do not accept it. Use an internal user UUID when possible. See [MCP server](mcp.html#share-one-key-across-end-users).

A non-empty partition needs `memory:partition` plus the normal read or write scope. No partition uses the tenant's default space; the tenant is your account's isolated default space. Keep the same partition for saving, recalling, and reading evidence; omitting it never searches across all users.

## 6. Read provenance

Memory evidence carries a signed `provenance` label; [MCP tool reference](mcp-tools.html#result-shape) lists the values. A credential issued before the claim reports `unknown` rather than guessing.

## OAuth for MCP clients

MCP clients that support OAuth can use the authorization-code flow with PKCE S256. Discover the authorization server at `/.well-known/oauth-authorization-server` and the protected resource at `/.well-known/oauth-protected-resource/mcp`. Dynamic registration is available at `/oauth/register` for public clients with up to eight redirect URIs.

Start authorization at `/oauth/authorize` with an exact registered redirect URI, state, requested scopes, and a PKCE S256 challenge. Culva shows a page where the user pastes an existing API key; the client does not receive that key. Exchange the 60-second code at `/oauth/token` with the same redirect URI and verifier. The reusable bearer token lasts one hour, works on `/mcp` and `/v2`, and cannot have scopes broader than the authorizing key.

## Token lifetime and account boundaries

A reusable key token carries the `key: true` claim and can be presented on every call. Request tokens remain single-use and replay detection returns `AUTH_INVALID`. A delegated key is reusable within its TTL. Revoking a key removes it from the console list and immediately stops authentication.

OAuth does not grant a console session or provider keys. Console sign-in supports email, a unique username, Google, or GitHub; it does not request Gmail, Drive, Contacts, or Calendar access.

## Sign-in and password recovery

Console sign-in is at `https://app.culva.dev/auth`. Email sign-up sends a six-digit code; enter it on the verification screen. The same mail also carries a link, and either path verifies the address.

For a forgotten password, request a reset with the console form or directly:

```bash
curl -fsS -X POST https://api.culva.dev/v2/auth/recovery \
  -H 'content-type: application/json' \
  -d '{"email":"you@example.com"}'
```

The endpoint answers `200` whether or not the address has an account. A repeated request for the same address within 60 seconds is collapsed into the first. A `400` means the address is malformed, `429` means the per-IP window is full and the response carries `Retry-After`.

The mail links straight to the app with a single-use token. The page first asks you to continue, then spends the token and shows the form, so a mail scanner that opens the link only fetches static HTML and cannot burn it. Links opened on another device still work; a signed-in browser is not bounced away. Once the new password is saved, earlier sessions for the account are signed out.

If the API is unreachable the console falls back to the provider's own send, which uses the same inbox but an older link shape. Prefer the newest mail and enter the password on the page the link opens.

## Rate limits at the edge

Three per-IP windows run before authentication:

| Surface | Limit |
|---|---|
| Any `/v2` request | 120 per minute |
| `/oauth/*` endpoints | 60 per minute |
| `/v2/auth/recovery` | 30 per minute |

Over the window returns `429` with `Retry-After` and `X-RateLimit-Limit`. Plan recall and write quotas are separate and described in [Plans](plans.html).

Cross-origin browser calls are allowed only for origins the operator lists in `CULVA_ALLOWED_ORIGINS`; those responses carry `Access-Control-Allow-Origin` and allow credentials. Calls from a server are unaffected.

## Verify

Watch the same thing in the console: [Manage keys](https://app.culva.dev/api) — sign in with the same account.

```bash
curl -fsS -o /dev/null -w '%{http_code}\n' https://api.culva.dev/health
```

Expected: `200`.

## Next

- [Connect an MCP server](mcp.html#share-one-key-across-end-users)
