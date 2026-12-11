# Format command

`/doc-checker format` gets each doc in scope to a valid format in one pass. It runs the **desk check** below: the structure check, questions for the user where the fix needs them, a restructure draft, then the style check on that draft. Every finding from both checks goes into **one ticket per doc**. No browser. Every doc is checked fresh each time; the skill keeps no record of earlier passes.

`audit` and `pr-review` run the same desk check, then add the alignment check and browser run, and still raise one ticket per doc. Structure is not a gate: a doc that fails structure is still style-checked and, in those commands, still browser-run.

When other files say "the format check", they mean the structure check alone.

## Desk check

For each doc, in order. The draft is held in the conversation for the rest of the run only; nothing is written to disk.

1. **Structure check** (below).
2. **Questions.** Only if structure failed. See "Questions" below.
3. **Restructure draft.** Only if structure failed. See "Restructure draft" below.
4. **Style check** ([style check](style-check.md)) on the draft if there is one, otherwise on the doc as it is. It always runs.
5. **Combined fix.** One diff against the doc as it is, covering the restructure and every style correction. Self-check it: the fixed doc must pass the structure check and break no style error rule.

## Structure check

Every check is mechanical. If deciding needs judgment (is this title clear, is this description good), it passes.

1. **Frontmatter.** `doc_type` is required and must be one of `tutorial`, `how-to`, `explanation`, `reference`. Check the other required fields in `specs/<doc_type>.md`.
2. **Sections.** Every required section is present with the spec's exact heading, in the spec's order, and there are no `##` sections the spec doesn't allow. Ignore optional items when they are missing.
3. **Links.** Every relative link in `## Prerequisites`, `## Related` and `## Next steps` points at a file that exists under the docs root. A prerequisite links only to a doc that already exists; otherwise it is plain text.
4. **Slug.** `slug` is unique across the docs root. If a doc has no `slug`, that is a failure. Never derive one silently: ask for it (see "Questions").

If a doc has no `doc_type`, infer the type from its structure to find which spec to quote, and report the missing field as the failure.

## Questions

When structure failed, ask the user for anything the fix needs that only they can decide, **all at once for the doc** (and, in `audit`, all at once for every doc in scope: see [audit](audit.md)). Offer a suggestion with each question. Ask only what the fix depends on:

- **Type.** Confirm an inferred `doc_type`.
- **Slug.** A missing slug, or a new one when it clashes with another doc's.
- **Content that fits no section.** Where it goes, or whether to drop it.
- **Empty required section.** What a required section with no content should say.
- **A broken link** whose right target is not clear.

Never ask about something the structure check passed, and never ask whether a doc fails: that is mechanical. If the user cannot answer, put a `TODO:` line in the draft where the answer goes and list it in the report and on the ticket.

## Restructure draft

Build the reformatted doc from the spec's template and the user's answers. Keep the slug, title and facts: only move and relabel content, and add only what the user gave. This draft is what the style check reads, and what `audit` and `pr-review` follow in the browser.

## Report

One line per doc: path, type, structure `pass` or `fail`, style `pass` or `fail`, then each finding:

- **Structure:** the exact heading, field or link that decided it.
- **Style:** rule ID, exact text and corrected text. Cite the **line** when structure passed. When structure failed, line numbers in the original no longer apply, so cite the **section** of the draft instead.

Then any open `TODO:` items, then counts.

## Ticket

One ticket per failing doc, covering every finding from the run, after the user confirms. Dedupe first, and build the title, type and description as in [tickets](tickets.md). A doc that passes both checks raises nothing.

## Scope

`format` with no path checks every doc under the docs root. With a path, only that file or folder. Ask the questions for every doc in scope in one batch, after the structure checks and before the style checks.
