---
title: Self-host Culva Personal
description: Run the Culva Personal edition on one machine with local embeddings, loopback-only ports, and no hosted control plane.
published: 2026-12-04
updated: 2026-12-04
applies_to: Culva Ledger
mode: how-to
---

# Self-host Culva Personal

Culva Personal is the self-hosted edition of Culva Ledger. Use it when you want a local memory service for one owner or project. It runs on your machine, keeps its ports on loopback, and does not use a hosted control plane or an external model for extraction. It is a working slice, not a full hosted-account replacement.

## Included components

The Personal edition includes local ingest, extraction, recall, purge, export/import, and a stdio MCP adapter. It also includes a small local page for remembering, recalling, forgetting, and listing sources. The page is at `/local`; it has no login because the service binds to `127.0.0.1`.

The same local API also carries the owner-control and hand-off surfaces: correcting a source with its history, feedback, lessons, session commit and distillation, skills, teams, presence, case artifacts and timelines, and delegated keys confined to a team partition. [Correct, rate and promote memory](memory-lifecycle.html) and [Teams, presence and hand-off](teams.html) walk through them; the `personal_acceptance.sh` script exercises every one before a release is published.

Embeddings use the local ONNX `bge-small-zh-v1.5` model. The model has 512 dimensions and an MIT license. It is baked into the Personal embedding image, so extraction does not call a hosted model. You can choose the hash backend when image size matters more than recall quality, but that trades quality for size.

## Install and start

The CLI is `bin/culva-local`, run from the culva-lite checkout, which carries the compose file. `bin/culva-local` keeps state and exported bundles in `./data`, the only mounted directory.

```bash
git clone https://github.com/culva-dev/culva-lite && cd culva-lite
bin/culva-local init
bin/culva-local up
bin/culva-local doctor
```

`init` writes a private environment file and local state at `./data/local.json`. It keeps existing secrets when state already exists. `up` starts the separate Personal compose stack. `doctor` checks the API and embedding health endpoints.

The API listens on host port `CULVA_PORT` (default `8790`). A checkout of the core package instead defaults to `18000`. Set `CULVA_LOCAL_BASE_URL` before `init` when the API uses another address.

All published host ports bind to `127.0.0.1`. This protects the default from direct network access, but it is not authentication. Do not publish `/local` through a proxy unless that proxy adds its own authentication.

## See it work first

`bin/culva-local demo` writes a fact, asks for it, asks a paraphrase with no
shared term, asks an empty partition, then seals a handoff envelope and checks
the seal offline. You get an answer with its source, two different refusals with
their reasons, and a hash that stops verifying when one character changes.

## Use memory from the CLI

```bash
bin/culva-local remember "Our deploy window is Friday at 16:00 UTC."
bin/culva-local recall "When is the deploy window?"
bin/culva-local forget <source_id>
bin/culva-local wipe
```

`recall` exits with status 0 only when `gate_reason=passed`. Any other gate reason is an abstention, so scripts can fail closed instead of treating an unknown answer as success. `forget` purges one source. `wipe` purges the selected partition and advances its generation fence, so old source IDs and read tokens stop resolving to the cleared data.

The remaining commands cover local operations:

- `bin/culva-local export ./bundle` writes a checksummed JSONL bundle.
- `bin/culva-local import ./bundle --partition repo-other` verifies checksums before loading data.
- `bin/culva-local reindex` re-ingests sources under the current embedding space.
- `bin/culva-local mcp` starts the stdio MCP server for clients such as Claude Code or Cursor.
- Read `base_url` and `internal_token` from `./data/local.json` when an npm shim needs the HTTP endpoint; `init` writes both.

The API also exposes `/mcp` for HTTP-only clients. The stdio adapter reads `./data/local.json`; set `CULVA_LOCAL_STATE` to use another state file.

## How local mode differs from hosted Culva

Set `CULVA_DEPLOYMENT_PROFILE=local` and `CULVA_PLAN_AUTHORITY=local`. These settings keep plan and tenant decisions in the data plane. The stack does not need the hosted billing control plane, Supabase, or Stripe.

The local plan is `local_community`. It has no storage cap and allows 120 requests per minute. Personal mode uses one local tenant and one owner. It does not provide hosted account management or seat counting.

For HTTP authentication details and key scope guidance, see [Authentication](authentication.html). A local setup still uses generated local secrets between its services. Treat the state file and environment file as private.

## Distribution and limits

Release images are published as digest-pinned tags:

```text
ghcr.io/culva-dev/culva-personal:<tag>
ghcr.io/culva-dev/culva-personal-embed:<tag>
```

The multi-architecture images do not include `arm64` yet. Deployment assets and the Umbrel package are in the public [culva-lite repository](https://github.com/culva-dev/culva-lite). The image-only compose file is its source copy.

The Personal edition has no account teardown across generations and no Personal-edition license yet. Its vector store uses Postgres with pgvector. The span index is still a no-op, and paraphrases without a shared term may refuse. Local mode is not a guarantee of hosted-quality recall.

Run `personal_acceptance.sh` to check positive and negative recall, restart behavior, export/import, and purge against a throwaway partition. It removes the stack afterward unless you set `KEEP=1`.

For a local agent that owns channels and scheduling, see [Personal-agent harnesses](harnesses.html). Culva supplies the memory boundary; the harness supplies the agent experience.
