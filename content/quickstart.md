---
title: Connect your agent to Culva memory
description: Save and recall a fact through the Culva Hosted Provider Proxy.
published: 2026-08-19
updated: 2026-12-04
applies_to: Culva Ledger
mode: tutorial
---

# Connect your agent to Culva memory

After this page you can save and recall a fact through the Hosted Provider Proxy at `https://api.culva.dev/v1`.

Prerequisite: Create an Culva API key with `memory:read`, `memory:write`, and `gateway:invoke`.

## 1. Create a key

Sign in at `https://app.culva.dev`, open **API Keys**, and create a key. It is shown once.

Add `memory:delete` only if the agent should delete memories. For one key across several end users, add `memory:partition` and send a stable `user_partition` value, which separates users' memories.

## 2. Connect your agent

In the console, open **Settings → Providers**, add your provider and models, then point your client at Culva:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.culva.dev/v1",
    api_key="culva_live_...",
)

response = client.chat.completions.create(
    model="your-configured-model",
    messages=[{"role": "user", "content": "Remember that our deploy window is Friday."}],
)
print(response.choices[0].message.content)
```

The console pre-selects `gateway:invoke`, the permission to send model requests through Culva.

## 3. Save a fact

Save something with `remember`, using a fresh [`source_id`](mcp-tools.html#parameters) and [`idempotency_key`](mcp-tools.html#parameters):

```json
{
  "text": "The docs-smoke project deployment window is Friday at 16:00 UTC.",
  "source_id": "docs-smoke-20261020-01",
  "idempotency_key": "docs-smoke-20261020-01-save"
}
```

Call `status` with `{"source_ids":["docs-smoke-20261020-01"]}` until that source is searchable. Then call `recall` with `{"question":"When is the docs-smoke project deployment window?"}` and check the evidence against what you saved. Pass the returned `read_token` values, which identify saved text for reading, to `read` to see the original text. Delete the test source afterwards.

## 4. Run the conformance check

The conformance probe does the same round trip, checks the verdicts, and cleans up:

```bash
curl -fsSLO https://docs.culva.dev/assets/mcp-conformance.py
export CULVA_API_KEY=culva_live_...
python3 mcp-conformance.py
```

It exits non-zero on a failed check, so it also works as a CI smoke test.

## Understand token savings

You see token savings only when older exchanges are stored as sources and left out of a later prompt. Short or new conversations can correctly show none.

## Verify

Watch the same thing in the console: [Connect a client](https://app.culva.dev/api) — sign in with the same account.

Run the conformance check:

```bash
curl -fsSLO https://docs.culva.dev/assets/mcp-conformance.py
export CULVA_API_KEY=culva_live_...
python3 mcp-conformance.py
```

Expected: the command exits with status `0` after the round trip, verdict checks, and cleanup pass.

## MCP memory-only round trip

If you want memory without changing your model provider, connect the hosted MCP endpoint with an API key scoped to `memory:write`, `memory:read`, and `memory:delete`. Call `remember`, wait for `status`, call `recall` with one focused question, call `read` with the returned token when exact text matters, and delete the test source. A deleted source ID cannot be reused until memory is cleared.

## Next

- [Use the Local Proxy](local-proxy.html)
- [Understand your memory](memory.html)
