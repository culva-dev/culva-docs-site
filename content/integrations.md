---
title: Choose an integration
description: Compare Culva Ledger Hosted Provider Proxy, Local Proxy, and MCP by credential custody, model traffic, memory data, receipts, and operating responsibility.
published: 2026-08-22
updated: 2026-12-04
applies_to: Culva Ledger
mode: explanation
---

# Choose an integration

After this page you can pick between `https://api.culva.dev/mcp` and `https://api.culva.dev/v1` for your setup.

## Compare the paths

Choose the path that matches where you want credentials, model traffic, memory calls, and runtime responsibility to live; all three use hosted memory.

| Path | Credential | Model traffic | Memory | You operate |
|---|---|---|---|---|
| Hosted Provider Proxy | Culva | Through Culva | Automatic | Client |
| Local Proxy | Local | Through local proxy | Automatic unless off | Local proxy |
| MCP | Application | Direct to provider | Explicit tools | Provider and tools |

## Use Hosted Provider Proxy

Use a managed endpoint. Culva receives, recalls, compresses eligible content, forwards in the provider's API dialect, streams the response, and records request metadata.

Provider requests and eligible memory content pass through Culva. Receipts have no token counts or cryptographic signature. Compression may omit exchanges or tool outputs, so source readiness does not guarantee complete recall.

See the [Hosted Proxy quickstart](quickstart.html), [provider configuration](providers.html), and [Provider proxy API](proxy-api.html).

## Use Local Proxy

Keep the provider credential and request hop on your machine. The credential stays in a permissions-restricted local configuration file and goes directly to the provider. Culva does not receive or store it. The package does not encrypt that file.

The Culva API key and eligible query or memory content still reach hosted Culva unless memory mode is disabled. This is not fully local, offline, or self-hosted, and creates no hosted gateway receipts or token accounting.

See the [Local Proxy setup guide](local-proxy.html), [source code](https://github.com/culva-dev/culva-local-proxy), and [npm package](https://www.npmjs.com/package/@spmos/local-proxy).

## Use MCP

Use this when your application should own inference and call memory explicitly. It keeps the provider credential, calls the provider directly, and invokes Culva through `remember`, `recall`, `read`, `delete`, and `status` tools.

Culva sees only submitted memory content. Inference receipts and provider accounting stay in your application or provider account. See the [MCP server](mcp.html).

## Use Python SDK and drop-in clients

The pre-release Python client is source at [github.com/culva-dev/culva-client](https://github.com/culva-dev/culva-client). It provides typed memory and receipt APIs plus OpenAI and Anthropic helpers. See the [Python SDK guide](python-sdk.html).

The repository is proprietary. PyPI release approval is pending, so do not document `pip install culva-client`.

## Choose by boundary

Match the path to credential custody, routing, data processing, observability, and runtime ownership. A local provider credential does not make the system local.

## Connector, harness, and self-host paths

Use the [Evidence connector](connector.html) when a feed or webhook should become governed memory. It maps vendor records to observations, uses separate write and read keys, builds HMAC-signed evidence packs, and keeps purge authority with the operator. Stored packs, evidence fragments, and task records require the connector read token; `/verify` remains open for auditors.

Use [Personal-agent harnesses](harnesses.html) when another application owns channels, scheduling, planning, tools, and the memory UI. OpenViking message parts and CowAgent plugin events have bridge adapters that call the same Culva API. Culva supplies durable storage and evidence gates, but does not run the agent or schedule it.

Use [Self-host Culva Personal](self-host.html) when you need to run the deployment and storage boundary yourself. Culva Personal runs without a control plane; you own persistence, upgrades, backups, network security, and recovery.

## Next

- [Hosted Proxy quickstart](quickstart.html)
- [MCP server](mcp.html)
