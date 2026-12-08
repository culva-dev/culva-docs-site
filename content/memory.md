---
title: Understand your memory
description: How Culva writes, retrieves, admits, reads, and deletes memory with provenance, evidence gates, scopes, and verifiable lifecycle controls.
published: 2026-08-19
updated: 2026-12-04
applies_to: Culva Ledger
mode: explanation
---

# Understand your memory

After this page you can save, recall and delete memory through the MCP tools at `https://api.culva.dev/mcp`.

## Save memory

Memory enters in three ways:

- Your agent calls MCP `remember`, your service calls `POST /v2/ingest`, or you add a source in the console.
- Hosted Provider Proxy or Local Proxy captures eligible user messages, visible assistant replies, and supported tool-result text when your capture policy allows it.
- `culva-ingest` reads transcripts already written by Claude Code or Codex. See [Capture local transcripts](transcripts.html).

Culva never saves model reasoning or thinking blocks, tool-call arguments, partial streamed JSON, or signatures. Those belong to the provider protocol.

Saving the same content twice does not create duplicates. Re-saving a changed document processes only changed parts. If saving is unavailable, the model request may continue, but critical facts are not guaranteed to retry. Save them with `remember` and check readiness.

MCP `remember`, the console, and the direct API create **committed** memory. Proxy-captured conversation creates **observed** memory. Observed memory can be recalled, but consolidation or an explicit save must promote it.

## Understand memory changes

Culva can consolidate related facts into **observations**. An observation may connect a changed fact to earlier facts. It records a proof count: distinct saved facts supporting it. Deleting its backing sources removes or retires the derived memory.

## Ask one focused question

Ask in natural language and name one fact with its important qualifiers. For example: “What deployment checks are required before changing the Polaris project?” See [Best practices](best-practices.html#ask-one-focused-recall-question).

Culva returns saved evidence with references to the original text. When none qualifies, it returns an explicit no-evidence result. Check `evidence_decision.status`, the evidence decision status field, and `why_no_answer`, the reason no answer was returned. A refusal does not prove the fact was never saved. See [Recall verdicts](verdicts.html).

Recall depth uses [`depth`](mcp-tools.html#parameters) and defaults to `auto`.

Set the default in **Settings → Memory**. That tab also controls whether proxy conversations, user messages, and assistant replies are saved.

## Read original text

Recall results include short-lived [`read_tokens[]`](mcp-tools.html#parameters) and [`source_ids[]`](mcp-tools.html#parameters). The current account, memory generation, saved-memory version, partition, and access checks still apply.

## Delete memory

- **One memory:** Use MCP `delete` or the console. The memory and derived data are removed; repeating the deletion returns the original result.
- **All memory:** Use console **Clear memory**. Active memory is wiped and verified absent.
- **Your account:** Use console **Close account**. Culva runs the tracked deletion workflow, including credential revocation.

A deleted source ID cannot be reused until you clear memory. Each completed purge produces a signed receipt. Deletion removes active memory; older backups age out on their normal retention schedule.

## Protect privacy and partitions

Only your account can receive your memory. A degraded lookup fails openly or returns less; it never returns another account’s memory.

A [namespace](architecture.html#understand-memory-and-compression) scopes stored memory. Clearing memory starts a new memory generation and retires the old source IDs, so a deleted ID cannot come back.

For several end users, use a stable [`user_partition`](mcp-tools.html#parameters) with one Culva key. The key needs `memory:partition`; it travels through `remember`, `recall`, and `read`. MCP `status` and `delete` do not accept `user_partition`; use source IDs instead.

Partition selection is not authentication. Your application must authorize partition and source-ID access and protect its application key. An omitted partition uses the tenant’s default space, where the tenant is the account boundary. Use opaque stable IDs such as application user UUIDs, not secrets or mutable display names.

## Correct, rate, and promote memory

A source can be edited in place while its previous text remains available as a version. Feedback can be attached to a source. Lessons move through `pending`, `verified`, and `rejected` states; a session can be committed as a summary plus turns and then distilled into pending lessons. Use [Correct, rate and promote memory](memory-lifecycle.html) for the owner-control workflow.

## Verify

Watch the same thing in the console: [Stored memories](https://app.culva.dev/sources) — sign in with the same account.

Repeat `delete` for the same memory.

Expected: the response returns the original deletion result.

## Next

- [Capture local transcripts](transcripts.html)
- [Ask one focused recall question](best-practices.html#ask-one-focused-recall-question)
