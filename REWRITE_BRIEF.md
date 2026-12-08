# Rewrite brief — make every page short

The docs read like internal engineering notes. Every page front-loads JSON,
field tables and internal vocabulary before saying what it is for. Rewrite each
page so a developer with three minutes can act.

## Audience

Someone who wants their agent to remember things, or someone evaluating whether
to use Culva. They are not reading the source. They need: what this is, the one
thing to do, and where to go next.

## Shape

1. `# Title` (keep the existing title).
2. One or two sentences: what this page gets them. No preamble, no "Culva separates...".
3. Then the steps or the short sections, in the order the reader does them.
4. End with one line pointing at the next page.

Code samples stay where they are in the flow. A JSON example may stay, but put
it after the sentence that says what it is for.

## Cut hard

- Internal vocabulary the reader never types: `sufficiency_judged`,
  `gate_only`, `support_failure_kinds`, `cjk_floor`, `entity_binding`,
  `continuity_state`, `readiness`, `lane`, `atom`, `envelope`, `fence`.
  Keep a term only when it appears in a response the reader must handle, and
  then explain it in five words.
- Field-by-field tables where two or three fields matter. Keep the fields
  people act on; drop the rest or fold them into a sentence.
- Repeated hedges ("this does not guarantee..."). At most one per page, at the
  point it matters.
- Duplicated scope lists, duplicated warnings, "Note that", "In practice".
- Every sentence that only restates the heading.

## Keep exactly

- Front-matter keys and values (`title`, `description`, `published`,
  `updated`, `applies_to`, `schema`). Bump `updated` to `2026-11-29`.
- Every code sample, correct and runnable as it is.
- Endpoint paths, header names, error codes, scope names.
- Internal links (`.md` targets), and the link text stays meaningful.
- Legal meaning on `privacy.md` and `terms.md` (those two are edited lightly,
  not rewritten).

## Length

Aim for 40–60% of the current word count. Never above 60%. If a page is under
600 words already, leave its length alone and only fix the order and the
vocabulary.

## Voice

Plain, direct, second person. Short sentences. No marketing adjectives. No
"simply", "seamlessly", "powerful". Say what happens, then what to do.

## Two pages have structural rules

- `faq.md`: every `## ` heading is a question and must be followed immediately by
  one paragraph. The build turns each pair into FAQPage structured data and the
  verifier counts them against the heading count. Keep every question, keep the
  heading-then-paragraph shape.
- `official-definitions.md`: each `## Term` section defines one term and the
  build turns them into a DefinedTermSet. Keep every term heading and keep its
  definition a plain paragraph directly under it.
