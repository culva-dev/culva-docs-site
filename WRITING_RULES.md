# Rulebook: docs.spmos.ai

Scope: `docs-site/content/*.md` in `/mnt/intel/PROJGTU/Culva Ledger`. Audience: developers connecting an MCP client or a proxy. Every rule below is checkable by reading one page; the check is stated with the rule. Sources: Stripe docs, Notion API quickstart, and Diátaxis, as supplied.

A writer who has never seen the site can apply this top to bottom: assign the mode, build the skeleton, run the ten checks, then move the tables.

---

## 1. Page modes, and pages that should not exist

Diátaxis separates four modes: tutorial (learning by doing), how-to (a goal), reference (lookup), explanation (why). Mixing them in one page is what produces the current reference-dump shape. Assign one mode per page:

| Page | Mode | Change |
|---|---|---|
| `index.md` | Landing / chooser (no mode) | Keep: one-sentence what-it-is, one 3-row chooser, "Start here". |
| `quickstart.md` | Tutorial | One path only (Hosted Provider Proxy). Options B and C move out to their own how-tos. |
| `authentication.md` | Split | How-to "Create and scope a key" + reference "Scopes". "What a key resolves to" moves to `architecture.md`. |
| `plans.md` | Reference | Keep. |
| `memory.md` | Split | Explanation (`memory.md`: what is saved, how memory evolves) + how-to `recall.md` and `delete-memory.md`. |
| `mcp.md` | Split | How-to "Connect an MCP client" stays; `## Tools` becomes reference page `mcp-tools.md`. |
| `providers.md` | Split | Explanation "Choose credential custody" + reference "Provider configuration fields". |
| `local-proxy.md` | Split | How-to install/run stays; headers, endpoints, and config keys move to `local-proxy-reference.md`. |
| `proxy-api.md` | Reference | Keep; it is the model for the other reference pages. |
| `architecture.md` | Explanation | Keep. |
| `benchmarks.md` | Explanation (evidence) | Keep. |
| `changelog.md` | Reference | Exempt from Diátaxis; release notes. |
| `privacy.md`, `terms.md` | Legal | Exempt. |

Pages that should not exist at all:

1. **`faq.md`.** A FAQ is the symptom of missing task pages. Move every entry to its owner (`status` polling → `recall.md`; `culva doctor` → `local-proxy.md` troubleshooting; deleted IDs → `delete-memory.md`), then delete the file. Keep only cross-surface questions that fit nowhere, in a single `troubleshooting.md`.
2. **The second and third "three ways to use Culva" tables.** `index.md` carries two overlapping tables; `providers.md` carries a third custody table. Keep one chooser on `index.md` and the custody table on `providers.md`; delete the rest.
3. **`architecture.md` `## If something fails` table.** Duplicates `proxy-api.md` `## Errors`. One owner: the error reference.
4. **`mcp.md` `## Health checks`.** One line; fold into `proxy-api.md` `## Health probes`.
5. **`memory.md` `## Who can see your memory`.** Duplicate of architecture and privacy. Keep one.
6. **Full Option B / Option C instructions inside `quickstart.md`.** They are mini-tutorials; a tutorial must have one path.

---

## 2. Page skeleton and the opening-sentence rule

```
---
title: <Outcome, verb phrase>
mode: how-to            # tutorial | how-to | reference | explanation
---

# <Verb phrase the reader does: "Connect Claude Code to Culva memory">

<One sentence: "After this page you can <observable result>, using <artifact> at <endpoint>.">

Prerequisite: <one line, inline, only what step 1 needs>.

## 1. <verb> <object>

<One sentence of why, only if not obvious.>

```bash
<command>
```

## 2. <verb> <object>
...

## Verify

```bash
<command>
```
Expected: `<exact output fragment>`.

## Next

- [<next task>](<page>.html)
```

**Opening-sentence rule.** The first sentence after the H1 states the finished state, names the artifact and endpoint, uses second person, and is at most 25 words. It contains no product pitch and does not start with the product name. Test: delete it — if the reader can no longer tell what they will have, rewrite it.

Good: "After this page you can connect Claude Code to Culva memory at `https://api.spmos.ai/mcp` and save your first fact." (Notion)
Bad (current `mcp.md`): "Culva gives your AI assistant explicit tools for saving, finding, reading, and deleting memory."

---

## 3. Ten hard rules

Each rule is pass/fail on a single page read. Cite the source in review notes.

1. **First-screen rule.** Everything before the first `##` holds only: the opening sentence, one inline prerequisite line, and the first action. No table, no bullet list longer than four items, no code block longer than the first command. *Check:* scroll to the first `##`; list what is above it. *Source: Stripe quickstart, Notion quickstart.*
2. **Opening-sentence rule.** As in section 2. *Check:* count words; confirm artifact and endpoint appear. *Source: Notion.*
3. **Heading rule.** Every `##`/`###` is an imperative verb phrase ("Create a key", "Check the result") or a literal resource/field name ("`recall`", "`top_k`"). Banned: Overview, Notes, Related, Additional information, Background, Introduction. *Check:* read the table of contents alone; each line predicts content. *Source: Notion headings.*
4. **Code-proximity rule.** Every state-changing step has its code block within three lines of the instruction, and no code block precedes the step that uses it. *Check:* distance between instruction and fence. *Source: Stripe step/code interleaving.*
5. **Verify rule.** Every tutorial and how-to ends with a `## Verify` section containing a command and an exact expected output fragment. *Check:* heading exists; `Expected:` line exists. *Source: Notion "Check the result".*
6. **Next rule.** Every page ends with `## Next` and one or two links. No Summary, Conclusion, or "In this page we covered". *Check:* last heading. *Source: Notion "Next steps"; Diátaxis.*
7. **Single-owner rule.** A parameter, header, or error code is defined on exactly one reference page. Task pages mention it in one clause and link to the anchor. *Check:* search the term site-wide; more than one definition is a fail. *Source: Diátaxis; Stripe tutorial/reference split.*
8. **Table rule.** No table before the first `##`. Tables only for enumerable reference data: fields, scopes, endpoints, error codes. Never for comparing two options inside a how-to — that is prose or a numbered list. *Check:* table position and column headers. *Source: Stripe reference structure.*
9. **Internal-name rule.** Internal names (`tenant`, `namespace`, `generation`, `memory_state`, `receipt_id`, `x-culva-*`) appear only on reference or explanation pages, and each first use is followed by a gloss of at most 12 words. Code keeps exact spelling. *Check:* grep the term on a task page. *Source: Stripe concept-before-fields ordering.*
10. **Mode rule.** Front matter declares `mode:`. A page may not hold both a tutorial section and a reference table without a heading that names the switch ("Tool reference"). *Check:* read front matter, then scan headings. *Source: Diátaxis.*

Banned-word check, run over any page: seamless, powerful, robust, cutting-edge, revolutionary, effortless, "in plain terms" unless the preceding sentence contains a field name.

---

## 4. Parameter tables and internal field names

**Tables.** Move every parameter table to one reference page per surface: `mcp-tools.md`, `proxy-api.md`, `local-proxy-reference.md`. Fixed columns: `Name | Type | Required | Default | Meaning`. Delete the prose "Purpose" and "Important parameters" columns. Order inside a reference page follows Stripe: resource concept paragraph → object/fields → the action → parameters → returns. The table never comes first.

**Task pages.** Keep only a "what you need" line: "You need a key with `memory:read` and `memory:write`." Link the reference page. Do not restate a parameter.

**Internal field names.** Keep them, but relocate. Three destinations:

- Reader-typed names (`top_k`, `depth`, `source_id`, `idempotency_key`): reference page, exact spelling, one gloss.
- Names the reader never types (`tenant`, `namespace`, `generation`): `architecture.md`, one gloss each.
- Response-only names (`memory_state`, `x-culva-continuity-state`): `proxy-api.md` response section, with the meaning table already there.

Add a glossary page mapping internal term → user-facing term ("source" → "saved memory"), and use the user-facing term on task pages.

---

## 5. Worked before/after

Target: the `depth` parameter, currently a prose block in `mcp.md` `### Recall depth`.

**Before** (task page, prose, parameter defined here):

> Omit `depth` to use your account default, which is `auto` until you change it in **Settings → Memory**:
>
> - `fast` performs one bounded lookup with no provider-token spend. Use it for simple, well-named questions.
> - `auto` tries the fast path first and gathers more evidence only when the answer is not confident enough. A question about something you never saved is declined without deep gathering.
> - `deep` gathers evidence in multiple rounds from the start. Use it for difficult, multi-part questions. The response reports the rounds used, selector tokens, latency, and stopping reason.
>
> If no deep selector is configured, `deep` fails closed with `DEEP_RECALL_UNAVAILABLE`; `auto` stays on the fast path.

**After — task page (`recall.md`), one clause plus link:**

> Pass `depth` only to override your account default. `fast` never spends provider tokens; `deep` costs most. See [`depth`](mcp-tools.html#depth).

**After — reference page (`mcp-tools.md`), the table row:**

| Name | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `depth` | enum: `fast`, `auto`, `deep` | No | Account setting, initially `auto` | How much evidence gathering `recall` may do. `fast`: one bounded lookup, no provider-token spend; for simple, well-named questions. `auto`: fast path first, deeper rounds only when confidence is low; declines unsaved topics without deep gathering. `deep`: multi-round from the start; response reports rounds, selector tokens, latency, stopping reason. If no deep selector is configured, `deep` fails closed with `DEEP_RECALL_UNAVAILABLE` and `auto` stays on `fast`. |

All facts survive: default, where the default is set, per-value cost, fail-closed code, and `auto` fallback. Only the location and shape change.

---

## Review checklist (run per page)

- [ ] Front matter has `mode:`; headings match the mode.
- [ ] First screen passes rule 1.
- [ ] Opening sentence passes rule 2.
- [ ] No banned heading or adjective.
- [ ] Every parameter defined elsewhere is a link, not a restatement.
- [ ] `## Verify` present with expected output.
- [ ] Page ends at `## Next`; no summary.
- [ ] No table above the first `##`; tables have the five fixed columns.
- [ ] Internal names glossed or moved.
- [ ] `git diff --check` passes; site builds.