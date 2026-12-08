---
title: Understand proxy behavior and safety
description: When Culva recall, compression, reversible fold, and protected-state bypass apply.
published: 2026-10-30
mode: explanation
updated: 2026-11-29
applies_to: Culva Ledger
schema: TechArticle
---

# Understand proxy behavior and safety

After this page you can predict how `https://api.culva.dev/v1` handles recall and compression.

Prerequisite: Use a proxy endpoint and a multi-turn chat with older exchanges available as searchable memory.

Start a multi-turn chat with older exchanges available as searchable memory.

## Check recall and compression

Use a multi-turn chat whose older exchanges are searchable memory. For an eligible compression, Culva may recall older exchanges and shorten removable history. Recall may be empty or degraded when memory is short or unavailable. When nothing is safe to remove, Culva keeps the history unchanged.

With `previous_response_id`, Culva keeps provider history and may add recalled memory at the end. It does not shorten that history. Protected state follows the same boundary: Culva does not rewrite unsafe reasoning or tool state. In `shadow` mode, it measures shortening without applying it.

## Handle oversized messages

Culva keeps an oversized message instead of deleting it. Its deterministic recovery packet keeps the opening lines, then preserves instructions, open items, verification commands, and conclusions with original line numbers. It counts omitted lines and reports pinned commits. If `HEAD` moved, it asks for re-verification. Culva does not call a model to create the packet.

## Check provider-managed state

For provider-managed Responses state, send `previous_response_id`. A large request with a small memory addition is expected. Culva token counters are estimates. `recalled_tokens` greater than zero means memory was added, not that history was removed. When coverage or evidence is insufficient, Culva forwards the complete request.

## Verify

Watch the same thing in the console: [Recall playground](https://app.culva.dev/recall) — sign in with the same account.

Check the response from the path you ran for a recorded memory or continuity result.

```bash
jq -e 'has("recalled_tokens") or has("receipt")' response.json >/dev/null && echo "proxy state recorded"
```

Expected: `proxy state recorded`

For eligible compression, also verify lower forwarded tokens and a committed continuity state. If history was folded, check the receipt.

## Next

- [Provider Proxy API](proxy-api.html) explains the request interface.
