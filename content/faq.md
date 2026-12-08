---
title: FAQ
description: Answers about Culva hosting, Local Proxy, MCP, provider billing, memory refusal, evidence, compression, privacy, deletion, and availability.
published: 2026-08-19
updated: 2026-12-05
applies_to: Culva Ledger
mode: reference
schema: FAQPage
---

# FAQ

After this page you can answer the usual questions about connecting to `https://api.culva.dev/mcp` and keeping memory clean.

## Which integration should I choose?

Use MCP `remember` for explicit memory, the data plane API for direct calls, `culva-ingest` for past sessions, Hosted Provider Proxy for hosted setup, or Local Proxy to keep your key local.

## Do I need a new provider account?

Keep your provider account and billing. Culva adds memory.

## Can I reach memory without the proxy?

Use MCP, the data plane API, or `culva-ingest` to reach memory directly. The proxy adds compression.

## Should I use hosted Culva or Local Proxy?

Culva is hosted. Local Proxy handles credentials and traffic.

## What does Culva save?

Culva saves explicit content and, with automatic capture, eligible messages, replies, and tool results. It excludes reasoning, thinking blocks, tool-call arguments, and partial JSON. Capture is best-effort.

## How do I correct information that changed?

State what changed and when, inspect evidence, and delete obsolete material if needed.

## What if recall finds nothing?

Recall may return no evidence and a machine-readable reason. Check it, then ask or look elsewhere.

## Which recall depth should I use?

Use [`depth`](mcp-tools.html#parameters) to choose recall behavior.

## How should I phrase a recall question?

Ask for one fact and its qualifiers, such as “What deployment checks are required before changing the Polaris project?” See [Best practices](best-practices.html#ask-one-focused-recall-question).

## How do I keep memory inside my account?

Memory belongs to your tenant, your account's memory boundary, and results are checked against it. Another account cannot see it.

## Why do I see no token savings?

You see token savings when older history is shortened. Short chats may show no reduction. Memory is not a lossless archive.

## Is provider billing separate from Culva?

Culva figures are estimates, not your provider's bill. Your provider bills separately.

## Where do I check what my plan charges?

Your plan covers memory; see [Plans & quotas](plans.html). Your provider bills usage.

## How do I keep my provider key on my machine?

With Local Proxy, the key stays in protected local configuration and goes directly to the provider.

## How do I recognize Local Proxy traffic?

Memory lookups, recall results, and eligible saved text reach Culva. The full provider request goes directly to the provider.

## How is the model chosen?

Your client selects the model. Culva routes it through your provider.

## How do I delete stored data?

Delete one memory, all memory with **Clear memory**, or your account with **Close account**. Deletion produces a signed receipt.

## Can I reuse a deleted source ID?

Until you clear memory, the deleted ID stays blocked. Use a new ID.

## How do I diagnose a failing live request?

`culva doctor` checks local configuration, not key scopes, provider credentials, or a complete live request.

## Where are Local Proxy receipts?

Local Proxy exposes per-request `x-culva-*` headers, which identify request receipts. It does not create hosted receipts or dashboard savings views.

## Why was a request forwarded unchanged?

Compression may find nothing eligible or prevent removal. Inspect memory, compression, and continuity state; tool-output shortening is separate.

## Why is a Responses request large?

With `previous_response_id`, reasoning items, or protected tool state, Culva preserves provider history and injects recall at the tail. The receipt shows `bypassed_protected_context` when protected context was bypassed.

## How do I test compression and folding?

Use a multi-turn history whose older exchanges are searchable memory. Do not use `previous_response_id`; verify a lower forwarded count and `committed` continuity. Test provider-managed Responses separately and expect the protected bypass.

## How do I check the setup?

Run the doctor and read the result.

```bash
culva doctor
```

Expected: `pass`.

## Owner control and OAuth

### Can I correct a saved source?

Yes. Edit it in place while keeping the previous text as a version, attach feedback, and review lessons through pending, verified, and rejected states. A session can be committed and then distilled into pending lessons. See [memory lifecycle](memory-lifecycle.html).

### Can an MCP client use OAuth?

Yes. MCP OAuth uses authorization-code exchange with PKCE S256. Dynamic registration, endpoint discovery, JWS acceptance, and the one-hour reusable bearer token are documented in [Authentication](authentication.html#oauth-for-mcp-clients). The API-key fallback remains available.

### How do I recover a forgotten password?

Use **Forgot password?** on the sign-in page. The mail links to `app.culva.dev`, the page asks you to continue, and only that click spends the token. A scanner that prefetches the link therefore cannot invalidate it. A second request inside 60 seconds is folded into the first. Links work in another browser or on a phone. Sign-up verification uses a six-digit code you can type instead of opening the link.

### Are there rate limits on sign-in and recovery?

Yes, per client IP: 120 requests a minute on `/v2`, 60 on the OAuth endpoints, and 30 on `/v2/auth/recovery`. The answer is `429` with `Retry-After`. Plan recall and write quotas are separate.

### What are delegated keys?

A delegated key is reusable, has a narrower scope, expires in 60–86,400 seconds, and has depth 1–3. It can be confined to a team and cannot cross that team's partitions. A team-scoped key requires a non-observer member; membership alone is not authorization.

## Next

Start with one of these.

- [Ask one focused recall question](best-practices.html#ask-one-focused-recall-question)
- [Review plans and quotas](plans.html)
