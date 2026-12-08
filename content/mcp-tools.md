---
title: MCP tool reference
description: Parameters, scopes and result shape for the Culva memory and collaboration tools.
published: 2026-11-29
updated: 2026-12-05
applies_to: Culva Ledger
mode: reference
---

# MCP tool reference

After this page you can look up every parameter, scope and result field the Culva tools accept at `https://api.culva.dev/mcp`.

Connect a client first: [Connect an MCP client](mcp.html).

## Tools

Annotations: `read` tools do not change memory; `write` tools are additive and idempotent where the parameters say so; `delete` is destructive.

| Name | Kind | Meaning |
|---|---|---|
| `remember` | write | Saves one memory, idempotently. Needs `memory:write`. |
| `status` | read | Reports whether saved memories are ready to recall, optionally waiting. Needs `memory:read`. |
| `recall` | read | Answers a question with the strongest saved evidence. Needs `memory:read`. |
| `read` | read | Fetches a selected span or its backing source. Needs `memory:read`. |
| `delete` | delete | Removes one memory and everything derived from it. Needs `memory:delete`. |
| `lesson_list` / `lesson_propose` / `lesson_review` | read / write | Review queue for lessons: list, propose, promote or reject. |
| `session_commit` / `session_distill` | write | Store a summarized session, then turn it into pending lessons. `session_commit` answers `turns_ingested`, `turns_failed` and a `failures` list of `{index, code}` for turns it refused. |
| `skill_list` / `skill_apply` | read | List skills and apply a published one without writing memory. |
| `skill_create` / `skill_publish` | write | Draft and publish a skill. |
| `team_list` / `team_create` / `team_member_add` / `team_partition_add` / `team_delete` | read / write / delete | Collaboration teams, their members and partitions; `team_delete` drops the team record, never memory. |
| `agent_list` / `agent_heartbeat` / `agent_delete` | read / write | Registered agents, their liveness stamps, and cleanup of finished ones. |
| `artifact_add` / `case_timeline` | write / read | Attach an artifact to a case and read the case timeline. |
| `delegate_key` | write | Mints a narrower key for a sub-agent (subset scopes, one partition, TTL). Scopes may be written as `memory:*`, as the tool names `read`/`remember`/`delete`, or as the API names `recall`/`ingest`/`purge`. |
| `usage` | read | Usage and allowance for the authenticated account. |

The aliases `add_memory`, `search_memory` and `delete_memory` take the same parameters as `remember`, `recall` and `delete`.

A delegated key can delegate again, at most three levels deep (`409 DELEGATION_TOO_DEEP` beyond that). A team-scoped key must name a partition and is confined to the team's partitions.

## Parameters

| Name | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `text` | string | Yes, `remember` | — | The memory to save. |
| `idempotency_key` | string, 8–128 chars | Yes, `remember` and `delete` | — | Prevents a retried call from writing or deleting twice. |
| `source_id` | string | No, `remember`; yes, `delete` | Server-assigned on save | Identifies the saved content. Reusing a deleted ID returns `409 SOURCE_ID_PURGED` until you clear memory. |
| `source_ids[]` | string array | One of `source_ids[]` or `read_tokens[]`, `read` | — | Source-level read. Needs no token but still enforces account, partition and access checks. |
| `read_tokens[]` | string array | One of `source_ids[]` or `read_tokens[]`, `read` | — | Span-level read. Short-lived; pass the values from `evidence_refs` verbatim. |
| `question` | string | Yes, `recall` | — | One intent, with every qualifier the answer depends on. |
| `top_k` | integer | No, `recall` | 20 | Result count. Raise it only when several facts are needed. |
| `depth` | enum: `fast`, `auto`, `deep` | No, `recall` | Account setting, initially `auto` | How much gathering `recall` may do. See [`depth`](#depth). |
| `lane_policy` | enum: `explicit_first`, `blended`, `observed_only` | No, `recall` | `explicit_first` | Where evidence may come from. See [`lane_policy`](#lane_policy). |
| `user_partition` | string | No | Tenant default | Routes to one end user's memory. Needs `memory:partition`. |
| `topic` | string | No, `remember` | — | Groups related memories. |
| `source_timestamp` | ISO 8601 string | No, `remember` | — | When the event happened, if not now. |
| `wait_seconds` | integer, 0–30 | No, `status` | 0 | How long `status` may wait before answering. |

`status` and `delete` take no `user_partition`; target them with source IDs.

## `depth`

| Value | What it does |
|---|---|
| `fast` | One bounded lookup, no provider tokens. Simple, well-named questions. |
| `auto` | Fast path first, deeper rounds only when needed. A no-evidence result is not a reason to repeat paid deep calls. |
| `deep` | Multi-round gathering from the start, for hard multi-part questions. The response reports rounds, tokens, latency, why it stopped, and an estimated cost, which is not your provider bill. |

Without a configured deep selector, `deep` fails closed with `DEEP_RECALL_UNAVAILABLE`.

## `lane_policy`

| Value | What it does |
|---|---|
| `explicit_first` | Prefers things you saved over things the proxy captured. |
| `blended` | One shared pool, ranked by relevance. |
| `observed_only` | Answers only from captures. Suits "what did I say in chat" questions. |

## Result shape

`answer` is the single strongest saved line, not a rewritten summary. Each evidence ref carries a `console_url`: open it to see the source in the console (the reader still signs in). `evidence_refs` holds the wider supporting set, each with a short-lived read token.

`read` returns the original text in chunks, with `content_truncated`, `chunks_total`, `chunks_returned` and `tokens_dropped` so you can see what was cut. Each saved source also carries a `source_kind` and an `origin`, set when it was saved and shown in the console's Stored Memories list; neither is rewritten afterwards.

When nothing qualifies you get an explicit no-evidence result with a machine-readable reason, never an invented answer. `evidence_decision` says how well the evidence is backed; [Recall verdicts](verdicts.html) lists its fields.

Captures whose speaker cannot be attributed appear in `source_ids` but cannot support an answer alone.

## Next

- [Interpret recall verdicts](verdicts.html)
- [Connect an MCP client](mcp.html)
