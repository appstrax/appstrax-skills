# Missing docs

A missing-docs ticket carries the finished doc, not an outline. Whoever picks it up copies the files in and opens the PR, with no writing left to do.

## Modes

- **Change mode** (`check`): the candidates come from a PR's changed paths and description.
- **Area mode** (`audit`): the candidates come from the area the audited docs cover. Take the area from their `relates_to` paths and the pages they touch. Search the code under those paths, and walk the matching pages on the test site. Do not sweep the whole app.

In area mode, cap the walk (about 20 pages) and report what was not covered. A partial run never claims "nothing missing".

## Steps

1. **Find gaps.** A gap is either of these:
   - **Uncovered path:** a path in scope that matches no doc's `relates_to`.
   - **Undocumented feature:** a user-facing addition (a page, button, dialog, flow, setting, route or field) that no doc describes, even when its paths match an existing doc's `relates_to`. A path covered by an explanation doc is not covered for a task: a new action the reader performs needs a how-to.
2. **Filter.** Drop anything matching the ignore patterns. Keep only paths matching the user-facing patterns (both in config, see [setup](setup.md)). If there is no user-facing entry for the code repo, say so, keep every remaining gap in change mode, and in area mode skip the code-side search and run the browser walk only. An empty filter never hides a gap and never floods a report.
3. **Choose the doc types.** One doc per Diátaxis type the feature needs, for example a how-to for a new flow and a reference entry for new settings. Propose a slug for each, following the naming of existing docs.
4. **Draft each doc in full.**
   - Write the complete file to its type spec (`specs/<doc_type>.md`): frontmatter with `doc_type`, `slug`, `title` and `relates_to` (the changed or covered paths for the feature, in every repo it touches), then every required section with its exact heading. Leave out `last_verified` and `verified_commit`.
   - How-to and tutorial steps come from a browser run through the flow, using the exact UI labels shown ([browser](browser.md)). Reference content comes from code.
   - Prerequisites say who can do it (for example "admins only") when the code restricts it. Link a prerequisite only to a doc that exists.
   - If the flow can't be run end to end, still draft from code, and say in the ticket which steps were not seen in the browser.
5. **Related links.** Add a link to the new doc in `## Related` of each existing doc on the same topic, as a diff. Link from the new doc to those docs. If an explanation doc describes the area, check it still holds with the feature added. Any drift goes in that doc's own ticket, linked to this one.
6. **Self-check.** Each drafted doc must pass the format check and break no style error rule. Every link must point at a doc that exists or is drafted in this ticket. Fix the draft until it passes. Never raise a ticket with a draft that fails.
7. **Ticket.** Dedupe first ([tickets](tickets.md)), then raise one ticket per feature.

## Ticket content

- **Goal:** the feature, the docs to add (path, type and slug for each), and what a reader can do after.
- **Description:** what is new, with evidence (browser-run notes and code references).
- **Acceptance criteria:** each drafted doc as a complete file in a code block, the related-link diffs, the format and style checks passing on every drafted doc, and the three standard items in [tickets](tickets.md).
- **Testing & verification:** the page path to open and the browser steps that confirm the doc.
- **Additional context:** the code PR (change mode), proposed `relates_to` entries, warning rule notes, unseen steps, and whether the coverage filter was skipped or the walk was capped.
