---
title: How Culva works
description: Architecture of Culva Ledger across hosted memory, provider traffic, recall, compression, storage, deletion, and failure behavior.
published: 2026-08-19
updated: 2026-11-29
applies_to: Culva Ledger
mode: reference
---

# How Culva works

After this page, you can trace requests through the Culva memory service at `api.culva.dev` and choose where credentials stay.

## Trace request paths

Culva stores eligible text in hosted memory, recalls it, and can shorten history. Choose a hosted proxy, local proxy, MCP, data plane, or transcript capture.

```
Hosted Provider Proxy
client -> api.culva.dev -> memory lookup -> your provider
                         | receipts + eligible saved text
                         v
                    hosted Culva memory service

Local credential custody
client -> 127.0.0.1 Local Proxy -> your provider
              |
              +---- memory lookup + eligible saving ----> hosted Culva memory service

MCP
agent -> api.culva.dev/mcp -> hosted Culva memory service

Data plane
your service -> api.culva.dev/v2 -> hosted Culva memory service

Transcript capture
transcripts on disk -> culva-ingest -> api.culva.dev/v2 -> hosted Culva memory service
```

Every path shares hosted memory. Only a proxy can compress model traffic. The Local Proxy keeps your key local while memory stays hosted. Receipts are records of requests and saved text.

The Console at `app.culva.dev` manages sign-in, keys, providers, billing, usage, memories, and deletion. The Request service at `api.culva.dev` handles authentication, limits, lookup, forwarding, MCP, and receipts. Existing Culva keys work if the Console is unavailable.

## Understand memory and compression

Culva can save eligible user messages, visible assistant replies, and supported tool-result text under your capture policy. It never saves reasoning, thinking blocks, tool-call arguments, partial JSON, or signatures.

For long conversations, Culva protects recent and protocol-sensitive context, then may remove older exchanges already stored safely. A large removed range may become a deterministic summary with a reversible reference. Otherwise Culva forwards full history, subject to provider limits. Shorter history does not prove every original detail remains available.

With OpenAI Responses and `previous_response_id`, a provider-managed conversation identifier, history stays with the provider. Culva sees only the new tail, does not rewrite that history, and may add recalled memory. The result is `bypassed_protected_context`, meaning the provider kept the protected history; this is not a compression failure.

## Delete memory and handle failures

Deleting removes active memory and verifies removal. **Clear memory** resets stored memory. **Close account** also revokes credentials. Deleted source IDs remain unavailable until you clear memory; older backups expire normally.

## Names

| Name | Means |
|---|---|
| Culva OS | StellarPath Memory Operating System, the governed long-term-memory system and the master brand. |
| Culva | The approved short form of Culva OS. Not a separate product or entity. |
| Culva Ledger | The Culva OS product for agent memory: an evidence gate that fails closed, portable evidence, and handoff between sessions and agents. The current release is a self-hosted release candidate. |
| culva.dev | The official website and canonical public source of Culva OS. |

These names are related but not interchangeable.

## Next

- [Choose an integration](integrations.html).
