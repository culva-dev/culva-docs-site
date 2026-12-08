---
title: Data plane API
description: Call Culva memory directly from your own service — ingest, gated recall, evidence reads, purge and audit — with an API key.
published: 2026-11-29
updated: 2026-12-04
applies_to: Culva Ledger
mode: reference
---

# Data plane API

After this page, you can call the data plane API at `https://api.culva.dev` with an API key to manage memory.

## Authenticate

Send your API key as a bearer token.

```text
Authorization: Bearer culva_live_...
```

Scopes apply per endpoint:

- `memory:write`: `POST /v2/ingest`, `POST /v2/ingest/batch`, `POST /v2/documents`
- `memory:read`: recall, source reads, stats, usage, and limits
- `memory:read` plus `audit`: `GET /v2/purge/{purge_id}/certificate`
- `audit`: `GET /v2/sources`, `GET /v2/lessons`, `GET /v2/skills`, teams, artifacts, cases, `GET /v2/audit`, `GET /v2/audit/export`
- `memory:delete`: `POST /v2/purge`, `POST /v2/partitions/{partition}/wipe`
- `memory:partition`: endpoints that accept `user_partition` or `partition`
- `usage`: `GET /v2/agents`, `POST /v2/agents/{actor_id}/heartbeat`, `GET /v2/events/subscriptions`

Request receipts are a proxy feature. See [Provider Proxy API](proxy-api.html).

## Use endpoints

- Save memory with `POST /v2/ingest` for up to 12,000 characters, or use `POST /v2/documents` to split a long document.
- Recall with `POST /v2/recall`.
- Read evidence with `POST /v2/sources/read`, `GET /v2/sources`, or `POST /v2/sources/text`.
- Delete with `POST /v2/purge`; fetch its certificate with `GET /v2/purge/{purge_id}/certificate`.
- A purge of an id that was never ingested, or is already purged, answers `200` with
  `status: "not_found"` and the id in `not_found[]`, the same field that `read` and
  `status` use for a missing id, so a retried delete stays idempotent. A tenant-wide
  purge with nothing left reports an empty array. The old `404 PURGE_TARGET_NOT_FOUND`
  shape remains only on servers that predate this contract.
- Audit with `GET /v2/audit` or `/v2/audit/export`.
- Edit a source in place with `PATCH /v2/sources/{source_id}`; rate one with `POST /v2/feedback`.
- Run the collaboration surfaces: `POST /v2/lessons` then `/v2/lessons/{source_id}/promote` or `/reject`; `POST /v2/skills`, `/publish`, `/apply`, `/deprecate`; `POST /v2/teams`, `/members`, `/partitions`; `POST /v2/sessions/commit` then `/v2/sessions/{summary_id}/distill`; `POST /v2/artifacts`; `GET /v2/cases/{case}/timeline`; `GET /v2/agents`, `POST /v2/agents/{actor_id}/heartbeat` and `DELETE /v2/agents/{actor_id}`.
- Mint a narrower sub-agent token with `POST /v2/keys/delegate` (subset of your scopes, one partition, short TTL, at most three levels deep).
- Move data with `POST /v2/export`, `POST /v2/import`, or per partition `POST /v2/partitions/{partition}/export`.
- Subscribe to events with `POST /v2/events/subscriptions`, `/replay`, and `DELETE /v2/events/subscriptions/{identifier}`.
- Read account data with `GET /v2/stats`, `/v2/usage`, `/v2/limits`, or `GET /v2/placement`.
- Read provider data with `GET /v2/providers/catalog` or `POST /v2/providers/probe-models`.

## Save and recall

```bash
curl -sS https://api.culva.dev/v2/ingest \
  -H "Authorization: Bearer $CULVA_API_KEY" \
  -H "content-type: application/json" \
  -d '{"text":"The staging deploy window is Thursday 14:00 UTC.","source_id":"runbook-1"}'
```

```bash
curl -sS https://api.culva.dev/v2/recall \
  -H "Authorization: Bearer $CULVA_API_KEY" \
  -H "content-type: application/json" \
  -d '{"query":"When is the staging deploy window?","top_k":3}'
```

`POST /v2/ingest` also takes an optional `origin` (`proxy`, `ingest` or `mcp`). Without it the call is recorded as `ingest`; a client that sits in front of a provider declares `proxy` so the source list tells the two apart.

A supported recall returns an answer and `evidence_refs`. Otherwise, it returns `UNKNOWN` and a `gate_reason`. See [Recall verdicts](verdicts.html).

## Read evidence

Each `evidence_refs` entry contains a source ID and a signed read token:

```json
{"source_id": "runbook-1", "read_token": "{\"payload\":{...},\"signature\":\"...\"}"}
```

Send the [`read_tokens[]`](mcp-tools.html#parameters) values to `POST /v2/sources/read`. Returned spans carry a signed `provenance` label; [MCP tool reference](mcp-tools.html#result-shape) lists the values.

## Read receipts

Every recall and deletion certificate includes a `provenance_receipt`. It records the outcome and points to the signed document; it does not replace that document.

```json
{
  "schema": "culva.provenance.receipt/v1",
  "subject": "recall_evidence",
  "outcome": "refused",
  "request_id": "spm_...",
  "signed": "gated-evidence",
  "provenance": "unknown"
}
```

## Track readiness

Ingest accepts the source before extraction and indexing finish. Keep [`source_id`](mcp-tools.html#parameters) and poll `GET /v2/sources` until it is ready. Repeating identical text with the same `source_id` is a no-op; changed text replaces the source and reprocesses changed parts.

`GET /v2/sources` reports the lifecycle `state` and the `origin` that captured the row (`proxy`, `ingest` or `mcp`); the field is empty on rows written before the column existed, and the console shows those as "unknown" rather than guessing a channel. `PATCH /v2/sources/{source_id}` keeps the previous body as a source version, so an edit is auditable rather than destructive.

## Separate partitions

[`user_partition`](mcp-tools.html#parameters) separates end-user spaces. A source is invisible from other partitions, including the empty default partition. Another partition cannot overwrite its `source_id`. A partition that exists but holds nothing yet answers recall with `424 PARTITION_EMPTY`, which is a "wait for ingest" signal rather than "nothing matched"; an empty *tenant* answers `424 NO_READY_EVIDENCE`.

Recall also accepts a question phrased in another language than the corpus. The cross-language restatement is additive: a second phrasing joins the first instead of replacing it, and the frozen lexical floor still decides admission.

One ingest holds at most 12,000 characters. Use `/v2/documents` for longer input. A `429` response includes `retry_after_seconds`; wait that long before retrying. Traditional and simplified Chinese, and accented and unaccented Latin, compare equal.

## Handle errors

See [Provider Proxy API](proxy-api.html#handle-errors-and-check-health) for HTTP errors and retry behavior.

## Verify

Watch the same thing in the console: [Connect a client](https://app.culva.dev/api) — sign in with the same account.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://api.culva.dev/v2/stats
```

Expected: `401` when no API key is sent.

## Next

- [Recall verdicts](verdicts.html)
- [Provider Proxy API](proxy-api.html)
