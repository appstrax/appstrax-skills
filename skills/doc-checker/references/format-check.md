# Format command

`/doc-checker format` runs two checks on each doc, in this order: the **structure check** (below), then the **style check** ([style check](style-check.md)). Neither needs a browser. Every doc is checked fresh each time; the skill keeps no record of earlier passes.

When other files say "the format check" or the "format gate", they mean the structure check alone.

## Structure check

Every check is mechanical. If deciding needs judgment (is this title clear, is this description good), it passes.

## Per doc

1. **Frontmatter.** `doc_type` is required and must be one of `tutorial`, `how-to`, `explanation`, `reference`. Check the other required fields in `specs/<doc_type>.md`.
2. **Sections.** Every required section is present with the spec's exact heading, in the spec's order, and there are no `##` sections the spec doesn't allow. Ignore optional items when they are missing.
3. **Links.** Every relative link in `## Prerequisites`, `## Related` and `## Next steps` points at a file that exists under the docs root. A prerequisite links only to a doc that already exists; otherwise it is plain text.
4. **Slug.** `slug` is unique across the docs root. If a doc has no `slug`, that is a failure. Do not derive one.

If a doc has no `doc_type`, infer the type from its structure to find which spec to quote, and report the missing field as the failure.

## Style check

Run the [style check](style-check.md) on every doc that **passed** the structure check. A doc that failed structure gets `style: not_run`, because style is only checked on a doc in the right shape. Error rules (S1 to S12) can fail the doc; warning rules (W1 to W7) are listed as notes only.

## Report

One line per doc: path, type, structure `pass` or `fail`, style `pass`, `fail` or `not_run`, and each failed check with the exact heading, field, or style finding (rule ID, line, exact text, corrected text) that decided it. End with counts.

## Reformat proposals

For each doc that failed the structure check, propose the reformatted doc as a diff. Keep the slug, title and facts: only move and relabel content. Content that fits no section goes in the report as a note, not in the fix. Apply the spec's template.

Raise tickets only after the user confirms, and dedupe first (see [tickets](tickets.md)):

- A doc that failed structure: one reformat ticket, as above.
- A doc that passed structure but failed style: one `[<slug>] Fix style errors` ticket, as in [style check](style-check.md).
- A doc never gets both from one run, since style isn't checked on a doc that failed structure.

## Scope

`format` with no path checks every doc under the docs root. With a path, only that file or folder.
