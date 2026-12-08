---
title: Culva Documentation
description: Official documentation for Culva and Culva Ledger, including Hosted Provider Proxy, Local Proxy, MCP, governed memory, evidence, and operations.
published: 2026-08-19
updated: 2026-12-04
applies_to: Culva Ledger
mode: overview
schema: WebPage
---

# Culva Documentation

After this page you can connect your MCP client to Culva memory at `https://api.culva.dev/mcp` and use five memory tools.

## Connect your MCP client

Add `https://api.culva.dev/mcp` to Codex, Claude Code, or any MCP client. Sign in once at `https://app.culva.dev` to create a key. Your agent gets five tools: `remember`, `recall`, `read`, `delete`, and `status`.

That is the normal path. Choose another path when your setup needs something else.

## Choose another path

| Path | Use it when |
|---|---|
| Hosted Provider Proxy | Point an OpenAI- or Anthropic-compatible app at `https://api.culva.dev/v1` and let Culva forward the calls. Memory, smaller prompts, and receipts are applied in flight. |
| Local Proxy | Use the same provider-compatible path while keeping the provider key on your machine. |
| Capture or call memory directly | Use `culva-ingest` for sessions that already ran without an integration, or use `/v2` when a service needs to call memory directly instead of through MCP. |

## Know Culva

Culva — StellarPath Memory Operating System — gives your agent memory that survives the session: facts, decisions, and preferences come back when they matter. An evidence gate refuses with a reason instead of guessing, and handoff carries trusted context between agents. Earlier values stay as history, and you can delete any of it with a signed record of what went.

You keep your own model provider. Culva sits beside it, not in front of your choice of model.

culva.dev is the official site and canonical public source for Culva OS. Culva Ledger is the product. The current release is a self-hosted release candidate (`1.1.0rc3`); the hosted service is in private alpha.

## Owner control and operating paths

You can correct sources, keep versions, attach feedback, review lessons, commit and distill sessions, and apply reusable skills. Teams add membership, partitions, presence, artifacts, timelines, and delegated keys. See [memory lifecycle](memory-lifecycle.html) and [teams](teams.html).

The [Evidence connector](connector.html) maps vendor records and builds HMAC-signed evidence packs. [Lifecycle webhooks](events.html) deliver signed events with replay handling. [Personal-agent harnesses](harnesses.html) include OpenViking and CowAgent bridge recipes. [Self-host Culva Personal](self-host.html) runs without a control plane.

TypeScript and LangChain adapters are source-only for now. Python is pre-release on PyPI. Free recall has a hard monthly cap; paid overage is metered. See [Plans & quotas](plans.html).

## Next

- [Quickstart](quickstart.html) — first request in a few minutes
- [MCP server](mcp.html) — the five tools in detail
- [Your memory](memory.html) — save, recall, and delete
- [Plans & quotas](plans.html) — limits and billing
- [FAQ](faq.html) — short answers to the usual questions
