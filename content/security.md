---
title: Security
description: Security boundaries for Culva as implemented by Culva Ledger, including tenant isolation, credential custody, memory admission, provider forwarding, deletion evidence, and shared responsibilities.
published: 2026-08-22
updated: 2026-12-05
applies_to: Culva Ledger
mode: explanation
---

# Review Culva security boundaries

After this page you can check how `https://api.culva.dev` protects keys, memory, traffic and deletion.

## Protect account access

- **Your account:** Culva checks API keys, scopes, [`tenant`](architecture.html#understand-memory-and-compression), [`namespace`](architecture.html#understand-memory-and-compression), and [`memory generation`](architecture.html#understand-memory-and-compression). Protect and rotate your keys.
- **Your memory:** Recall checks access, source state, and provenance before using evidence. If nothing is admissible, Culva returns an empty, `UNKNOWN`, or refused result instead of using another tenant's data.
- **Password recovery:** the reset mail carries a single-use token and points at the app, not at the provider's verify URL, so an inbox scanner that opens it does not consume it. The page confirms first and spends the token only on that click. Sign-up codes are six digits.
- **OAuth tokens:** an access token is bound to the authorizing key and stops working as soon as that key is revoked, before its own one-hour expiry. A capability token longer than 24 hours is rejected.
- **Abuse limits:** `/v2` admits 120 requests per minute per client IP before authentication, OAuth endpoints 60, and recovery 30. A limited caller gets `429` with `Retry-After`; the plan quota is enforced separately.

Review [integration choices](integrations.html) and [provider custody](providers.html) before choosing a boundary.

## Protect provider credentials and traffic

- **Your provider credential:** Hosted Provider Proxy keeps the upstream credential in Culva's hosted request path. Local Proxy keeps it in a permissions-restricted local file and sends it directly to your provider. With MCP, your application owns inference and Culva does not need the provider credential.
- **Provider traffic:** Hosted forwarding preserves the provider's JSON and streaming events. Memory capture uses a separate copy and stores only visible response text. It excludes reasoning, thinking, tool arguments, signatures, and partial JSON.

## Review memory and deletion

Culva stores sources, extracted records, jobs, fences, and receipts in its authoritative store. Retrieval indexes are derived and rebuildable. Recall combines lexical and vector candidates, checks source trust, and applies a final bound before admitting evidence.

Targeted deletion and clear-memory operations purge eligible authoritative and derived state and return verifiable evidence. A purge tombstone prevents the same source from being re-enqueued in the same memory generation.

Deletion cannot remove pre-existing backups, write-ahead logs, replicas, provider records, or customer copies before their retention or rotation periods. Review the [Privacy Policy](privacy.html), [Terms of Service](terms.html), and [memory, evidence, and deletion](memory.html).

## Review audit activity

Use the console audit view for activity available to your account. For a scoped export, contact [contact@culva.dev](mailto:contact@culva.dev) with the time window and event types. Do not send passwords, API keys, provider credentials, or personal data.

Audit reads support timestamp bounds and an event-ID cursor. A checksum can show that an exported file matches its manifest, but it does not prove server signature, completeness, or backup status. Confirm availability, retention, and delivery for the account and period you need.

## Report a security issue

Do not report secrets or exploit details publicly. Email [contact@culva.dev](mailto:contact@culva.dev) with the affected surface, reproducible impact, and a safe way to coordinate evidence.

## Next

- [Review memory, evidence, and deletion](memory.html)
- [Read the Privacy Policy](privacy.html)
