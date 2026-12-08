---
title: Connect an MCP client
description: Connect an MCP client to Culva memory tools for governed remember, recall, read, delete, and status operations.
published: 2026-08-19
updated: 2026-12-05
applies_to: Culva Ledger
mode: how-to
---

# Connect an MCP client

After this page, you can connect your MCP client to Culva at `https://api.culva.dev/mcp` and verify memory operations.

Prerequisite: Keep an Culva API key available and store it outside committed configuration.

## 1. Configure the client

Use the endpoint and bearer token with your MCP client:

```text
https://api.culva.dev/mcp
Authorization: Bearer culva_live_...
```

The server is named **Culva**. The aliases `add_memory`, `search_memory`, and `delete_memory` behave exactly like `remember`, `recall`, and `delete`. Your agent keeps its existing model conversation unchanged.

Codex uses the [official Streamable HTTP configuration](https://developers.openai.com/codex/mcp#streamable-http-servers). Keep the key in the environment, not the file:

```bash
export CULVA_API_KEY="<your Culva API key>"
```

Then add the server:

```toml
[mcp_servers.culva]
url = "https://api.culva.dev/mcp"
bearer_token_env_var = "CULVA_API_KEY"
```

Claude Code and generic MCP JSON use this configuration:

```json
{
  "mcpServers": {
    "culva": {
      "url": "https://api.culva.dev/mcp",
      "headers": {
        "Authorization": "Bearer culva_live_..."
      }
    }
  }
}
```

Restart the client after adding a server. A 401 `invalid_token` means the server was reached and the key was missing, malformed, expired, revoked, or from another environment. A 429 means the edge or the plan allowance is full; honor `Retry-After`. An OAuth token stops working when its authorizing key is revoked.

The MCP service is memory-only: it does not proxy model requests and needs no provider key. `/health`, `/livez` and `/readyz` are unauthenticated; the endpoint itself is not.

## 2. Call the tools

Five tools cover the round trip: `remember`, `status`, `recall`, `read`, `delete`. Each needs its own scope. [MCP tool reference](mcp-tools.html) lists every parameter, default and result field.

## 3. Run a memory round trip

1. Call `remember` with a stable idempotency key.
2. Call `status` with the returned source ID until it is searchable. Stop and inspect `failed`, `dead_letter`, or `not_found` instead of polling forever.
3. Call `recall` with one focused question: the single fact you need, with every qualifier the answer depends on.
4. Call `read` when you need the exact original text.
5. Call `delete` when you are done with test data.

Reusing a deleted `source_id` returns `409 SOURCE_ID_PURGED` until you clear memory. Use a new ID for new content.

## Verify

Watch the same thing in the console: [Connect a client](https://app.culva.dev/api) — sign in with the same account.

Run the conformance probe with your own key. It writes a canary in an isolated partition, exercises the whole tool surface, checks the verdict rules, and cleans up:

```bash
curl -fsSLO https://docs.culva.dev/assets/mcp-conformance.py
export CULVA_API_KEY=culva_live_...
python3 mcp-conformance.py           # scorecard
python3 mcp-conformance.py --json    # CI output, exits 1 on a break
```

Expected: the conformance command exits with status 0.

## Share one key across end users

Keep one application key and send a stable opaque partition per end user, normally your internal user ID:

```json
{
  "question": "Which writing style do I prefer?",
  "user_partition": "user-123"
}
```

Partitions are isolated inside the tenant, the account boundary, and a read token from one partition does not work in another. Omitting the field uses the tenant default.

`status` and `delete` take no partition; target them with source IDs. Your application still has to authenticate end users and keep the key private: a partition is a routing label, not an authorization check.

## Owner control and hand-off tools

The same MCP server also exposes owner-control and hand-off tools. `lesson_list`, `lesson_propose`, and `lesson_review` manage pending, verified, and rejected lessons. `session_commit` archives a summary and turns, and `session_distill` proposes lessons with a reported extractor. `skill_list`, `skill_apply`, `skill_create`, and `skill_publish` manage reusable instructions; `skill_apply` fills `{{slot}}` inputs and returns `422` when a required slot is missing; whitespace inside the braces is ignored, non-ASCII slot names work, and the stored `input_schema` is descriptive rather than an automatic binding. `team_list`, `team_create`, `team_member_add`, `team_partition_add` and `team_delete` manage team records, and `delegate_key` mints a narrower sub-agent key from a subset of your scopes.

Teams, presence, artifacts, timelines, and narrower delegation use `team_*`, `agent_heartbeat`, `agent_list`, `agent_delete`, `artifact_add`, `case_timeline`, and `delegate_key`. A delegated key is reusable, has a 60–86,400 second TTL, depth 1–3, and can be confined to a team. Its scopes are a subset of the caller's scopes. Team-scoped keys require a non-observer member and stay within that team's partitions. `usage` reports recall usage.

## OAuth for MCP clients

Clients that support MCP OAuth use authorization code with PKCE S256. The access token is reusable for one hour and works on `/mcp` and `/v2`. See [Authentication](authentication.html#oauth-for-mcp-clients) for discovery, dynamic registration, and key exchange.

## Next

- [Recall verdicts](verdicts.html)
