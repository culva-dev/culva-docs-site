---
title: Python SDK
description: Install and use the pre-release official Culva Python client and its OpenAI and Anthropic drop-in integrations.
published: 2026-10-30
updated: 2026-12-04
applies_to: culva-client 0.2.2 pre-release
schema: TechArticle
mode: how-to
---

# Install and use the Python SDK

After this page you can call Culva gateway at `https://api.culva.dev/v1` and memory at `https://api.culva.dev/mcp` with the Python SDK.

## 1. Install the SDK

Get the pre-release client from [VeridicalTech/culva-client](https://github.com/culva-dev/culva-client). PyPI is pending.

```bash
git clone https://github.com/culva-dev/culva-client.git
cd culva-client
pip install ".[integrations]"
```

There is no public `pip install culva-client` path yet.

## 2. Patch an OpenAI or Anthropic client

Patch a client with an Culva key and gateway URL.

```python
from openai import OpenAI
from culva_client import patch_openai

client = patch_openai(
    OpenAI(api_key="sk-upstream"),
    api_key="culva_live_...",
    base_url="https://api.culva.dev",
)

reply = client.chat.completions.create(
    model="your-configured-model",
    messages=[{"role": "user", "content": "Hello"}],
)
```

For Anthropic clients, patch the client the same way:

```python
from anthropic import Anthropic
from culva_client import patch_anthropic

client = patch_anthropic(
    Anthropic(api_key="sk-ant-upstream"),
    api_key="culva_live_...",
    base_url="https://api.culva.dev",
)

reply = client.messages.create(
    model="your-configured-model",
    max_tokens=256,
    messages=[{"role": "user", "content": "Hello"}],
)
```

Both `https://api.culva.dev` and `https://api.culva.dev/v1` work. Provider keys are not forwarded.

## 3. Configure one-line OpenAI setup

Set the gateway URL and Culva key in the environment.

```bash
export CULVA_API_KEY=culva_live_...
export CULVA_GATEWAY_URL=https://api.culva.dev
```

Then build the client from the environment:

```python
from culva_client import auto

client = auto()
```

`auto()` checks the environment before importing the optional dependency.

## 4. Stream a response

Pass `stream=True` through the OpenAI client.

```python
stream = client.chat.completions.create(
    model="your-configured-model",
    messages=[{"role": "user", "content": "Stream a two-line summary."}],
    stream=True,
    )
for chunk in stream:
    print(chunk.choices[0].delta.content or "", end="")
```

## 5. Save and recall memory

Gateway and memory are separate. Gateway uses `CulvaClient` (the synchronous gateway client) and `ChatSession` (a gateway conversation) on `/v1` and raises `CulvaGatewayError` (the gateway exception). Memory uses `AsyncCulvaMemoryClient` (the asynchronous memory client) on `/mcp` and raises `CulvaError` (the memory exception).

Use memory as an async context manager.

```python
import asyncio
from culva_client import AsyncCulvaMemoryClient, CulvaConfig

async def main() -> None:
    config = CulvaConfig(api_key="culva_live_...", mcp_url="https://api.culva.dev/mcp")
    async with AsyncCulvaMemoryClient(config) as memory:
        await memory.remember(
            text="The docs-smoke project deploys on Fridays at 16:00 UTC.",
            idempotency_key="docs-smoke-20261117-01",
            source_id="docs-smoke-20261117-01",
            topic="docs-smoke",
        )
        await memory.status(source_ids=["docs-smoke-20261117-01"])

        result = await memory.recall("When does the docs-smoke project deploy?")
        if result.supported:
            await memory.read([ref.read_token for ref in result.evidence])

        await memory.delete(
            source_id="docs-smoke-20261117-01",
            idempotency_key="docs-smoke-20261117-01-delete",
        )

asyncio.run(main())
```

Branch on `result.status` (the returned operation status) or `result.supported` (whether recall is supported), not prose. Evidence has [`source_id`](mcp-tools.html#parameters) and [`read_token`](mcp-tools.html#parameters); see [Recall verdicts](verdicts.html). `user_partition` needs `memory:partition`. Use source IDs for MCP `status` and `delete`.

## Run the tests

```bash
pip install ".[dev]"
python -m pytest client_tests -q
```

Do not commit Culva/provider keys. The SDK is not a self-hosted Culva deployment; see [integration boundaries](integrations.html).

## Lifecycle events and exports

The client also exposes exports, receipts, lifecycle events, and evidence verification. Event deliveries use signed payloads; verify the signature before applying a source, lesson, session, or purge update. The TypeScript client and LangChain adapter are source-only for now; see [TypeScript client](typescript-sdk.html) and [LangChain adapter](langchain.html).

## Verify

Watch the same thing in the console: [Manage keys](https://app.culva.dev/api) — sign in with the same account.

Run the evidence-token check after supplying the token and `published_keys`.

```python
from culva_client import verify_evidence_token

verified = verify_evidence_token(read_token, public_keys=published_keys)
print(verified.kid, verified.expiry, verified.payload)
```

`EvidenceVerificationError.reason` distinguishes signature, expiry, and encoding failures.

Expected: the command prints the verified key ID, expiry, and payload.

## Next

- [Recall verdicts](verdicts.html)
- [Integration boundaries](integrations.html)
