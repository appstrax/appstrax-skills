# Missing docs

A missing-docs ticket carries the finished doc, not an outline. Whoever picks it up copies the files in and opens the PR, with no writing left to do.

## Modes

- **Change mode** (`pr-review`): the candidates come from a PR's changed paths and description.
- **Area mode** (`audit`): the candidates come from the area the audited docs cover. Take the area from their `relates_to` paths and the pages they touch. Search the code under those paths, and walk the matching pages on the test site. Do not sweep the whole app.

In area mode, cap the walk (about 20 pages) and report what was not covered. A partial run never claims "nothing missing".

## Steps

1. **Find gaps.** A gap is either of these:
   - **Uncovered path:** a path in scope that matches no doc's `relates_to`.
   - **Undocumented feature:** a user-facing addition (a page, button, dialog, flow, setting, route or field) that no doc describes, even when its paths match an existing doc's `relates_to`. A path covered by an explanation doc is not covered for a task: a new action the reader performs needs a how-to.
2. **Filter.** Ask the user for each code repo's **ignore** patterns (paths that never need docs, such as tests and mocks) and **user-facing** patterns (such as `src/pages/**`). Drop anything matching the ignore patterns, then keep only paths matching the user-facing patterns. Ignore patterns win. If the user gives no user-facing patterns for a repo, say so, keep every remaining gap in change mode, and in area mode skip the code-side search and run the browser walk only. An empty filter never hides a gap and never floods a report.
3. **Choose the doc types.** One doc per Diátaxis type the feature needs, for example a how-to for a new flow and a reference entry for new settings. Propose a slug for each, following the naming of existing docs.
4. **Draft each doc in full.**
   - Write the complete file to its type spec (`specs/<doc_type>.md`): frontmatter with `doc_type`, `slug`, `title` and `relates_to` (the changed or covered paths for the feature, in every repo it touches), then every required section with its exact heading. Leave out `last_verified` and `verified_commit`.
   - How-to and tutorial steps come from a browser run through the flow, using the exact UI labels shown ([browser](browser.md)). Reference content comes from code.
   - Prerequisites say who can do it (for example "admins only") when the code restricts it. Link a prerequisite only to a doc that exists.
   - If the flow can't be run end to end, still draft from code, and say in the ticket which steps were not seen in the browser.
5. **Place it in the navigation.** A new doc must be reachable from the same place as the docs on its topic. A doc nobody can reach from the navigation is not done.
   - **Find the group.** Take the existing docs closest to the new one (same topic, area or `relates_to` paths) and see how the docs platform groups them: a folder, a category or index page, a heading in a navigation or sidebar file, or a combination. A new "upload transactions" doc goes in the same group as the other transaction docs, for example under the "Transactions" heading.
   - **Put the doc there.** Use the same folder as its siblings, and add it to the same navigation group, in a sensible order (for example, next to the related how-to). Draft every file the placement touches as a diff: the doc's own path, and the navigation, sidebar or index file if the platform has one.
   - **If no group fits,** propose a new group with a clear sentence-case name and the entry for the doc, and flag it in the ticket for the owner to confirm. Never leave the doc at the top level or unlisted just because no group was found.
   - **If you cannot tell how the platform groups docs,** read the docs repo's README or manifest, then ask the user. Do not guess.
6. **Related links.** Add a link to the new doc in `## Related` of each existing doc on the same topic, as a diff. Link from the new doc to those docs. If an explanation doc describes the area, check it still holds with the feature added. Any drift goes in that doc's own ticket, linked to this one.
7. **Self-check.** Each drafted doc must pass the format check and break no style error rule. Every link must point at a doc that exists or is drafted in this ticket. Each new doc must appear in the navigation group chosen in step 5. Fix the draft until it passes. Never raise a ticket with a draft that fails.
8. **Ticket.** Dedupe first ([tickets](tickets.md)), then raise one ticket per feature.

## Ticket content

- **Goal:** the feature, the docs to add (path from the docs repo root, type and slug for each), and what a reader can do after. Name the docs repo, docs root and base commit as in [tickets](tickets.md).
- **Description:** what is new, with evidence (browser-run notes and code references).
- **Acceptance criteria:** each drafted doc as a complete file in a code block, the navigation and placement diffs, the related-link diffs, the structure and new-prose checks for every drafted doc written out as in [self-contained checks](tickets.md#self-contained-checks), and the standard acceptance items in [tickets](tickets.md).
- **Testing & verification:** how to build or preview the docs platform, the page path to open, and what to confirm there (including that each new page shows up under its group in the navigation), as in "Testing a doc change" in [tickets](tickets.md). Test the doc on the docs platform, not on the platform it describes.
- **Additional context:** the group each doc was placed in and why, any new group proposed, the code PR (change mode), proposed `relates_to` entries, warning rule notes, unseen steps, whether the coverage filter was skipped or the walk was capped, and the after-merge paragraph from [tickets](tickets.md).
