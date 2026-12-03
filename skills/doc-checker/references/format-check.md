# Format check

**Spec version: 1.** Bump this number whenever any file in `specs/` changes. State records the version each pass was made under, so a change invalidates old passes and every doc needs `format` again before `audit` or `check`.

Every check is mechanical. If deciding needs judgment (is this title clear, is this description good), it passes.

## Per doc

1. **Frontmatter.** `doc_type` is required and must be one of `tutorial`, `how-to`, `explanation`, `reference`. Check the other required fields in `specs/<doc_type>.md`.
2. **Sections.** Every required section is present with the spec's exact heading, in the spec's order, and there are no `##` sections the spec doesn't allow. Ignore optional items when they are missing.
3. **Links.** Every relative link in `## Prerequisites`, `## Related` and `## Next steps` points at a file that exists under the docs root. A prerequisite links only to a doc that already exists; otherwise it is plain text.
4. **Slug.** `slug` is unique across the docs root. If a doc has no `slug`, that is a failure. Do not derive one.

If a doc has no `doc_type`, infer the type from its structure to find which spec to quote, and report the missing field as the failure.

## Report

One line per doc: path, type, `pass` or `fail`, and each failed check with the exact heading or field that decided it.

Record `format_check` and `format_spec_version` in state for every doc checked.

## Reformat proposals

For each failing doc, propose the reformatted doc as a diff. Keep the slug, title and facts: only move and relabel content. Content that fits no section goes in the report as a note, not in the fix. Apply the spec's template.

`format` raises one reformat ticket per failing doc, after the user confirms (see [tickets](tickets.md)).

## Scope

`format` with no path checks every doc under the docs root, whatever its recorded status. With a path, only that file or folder.
