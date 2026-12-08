---
title: Interpret recall verdicts
description: Machine-readable evidence and sufficiency decisions returned by Culva recall.
published: 2026-10-30
updated: 2026-11-29
applies_to: Culva Ledger
schema: TechArticle
mode: reference
---

# Interpret recall verdicts

After this page you can read the `evidence_decision` object that `https://api.culva.dev/v2/recall` returns.

Prerequisite: Save a recall response as `response.json`.

## Read the status

Read `evidence_decision.status` to determine whether Culva can answer.

```json
{
  "evidence_decision": {
    "schema": "evidence-decision-v1",
    "status": "supported",
    "sufficiency_judged": false,
    "sufficiency_source": "gate_only",
    "support_failure_kinds": [],
    "why_no_answer": null
  }
}
```

## Interpret the status

`supported` means the evidence answers the question. Other statuses are `insufficient`, `contradicted`, and `unknown`. Empty results are not successful decisions.

## Choose the next action

For other results, use `why_no_answer`, which contains `code`, `message`, and `action_hint`, to choose the next action. `gate_only` means deterministic acceptance.

## Preserve provenance

Unattributed proxy evidence cannot stand alone as a supported answer. Save important facts with MCP `remember` when provenance matters. See the [Provider Proxy API](proxy-api.html) for proxy details.

## Verify

```bash
jq -e '.evidence_decision.status == "supported"' response.json
```

Expected: `true`.

## Next

- [Connect an MCP client](mcp.html)
- [Understand memory](memory.html)
