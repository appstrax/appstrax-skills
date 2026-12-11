# Tickets

Every issue becomes a Cadence ticket with a proposed fix. No work happens without a ticket. Use the `cadence` skill and its MCP server for all Cadence reads and writes; follow its MCP contract reference for real tool names and versions. Never invent ids.

Show findings and ask the user before raising or updating tickets.

## Where tickets go

The Cadence project and the **backlog lane** are chosen during [setup](setup.md) or at the start of the run: confirm them with the user, never guess. Call `whoami` first; the agent needs `tickets:write` and `comments:write`. Read the project's `ticketTemplate` with `get_project` and write descriptions in its shape. New tickets go in the backlog lane. Never move a ticket to Done.

### Sprint: active sprint, else the backlog

Every new ticket (doc and missing-docs) goes in the project's **active sprint** when there is one, and in the **backlog** (no sprint) when there is not. This is the skill's fixed rule, so do not ask which sprint to use. For doc-checker tickets it takes the place of the `cadence` skill's own sprint question when creating. Resolve it fresh at ticket time, once per run, never from an earlier run:

1. `get_project`. If `sprintsEnabled` is `false`, use the backlog.
2. Otherwise `list_sprints` and take the one sprint that is running: started and not completed, including one past its end date that is still open (overrunning). A project runs at most one at a time. Planned, queued or held sprints that have not started do not count.
3. If one is running, set its `sprintId` on `create_ticket`. If none is, leave the sprint out, so the ticket goes to the backlog.
4. If `list_sprints` fails, say so and use the backlog. Never guess or invent a sprint id.

Show the sprint (its name) or "backlog" with the findings when asking to raise tickets, and in the final report for each ticket.

The sprint is separate from the lane: "backlog lane" in this file is a swimlane, and a ticket in the active sprint still starts in the backlog lane. Dedupe uses the lane, not the sprint, so it is unchanged. Updating an existing ticket never changes its sprint.

## One ticket per doc per run

A run raises **one ticket per failing doc**, covering every finding for it: structure, style and content (alignment and browser). Never split one doc's findings across tickets, and never raise one ticket per check.

| Kind | Type |
|---|---|
| Any content finding: the doc is factually wrong (code contradicts it, or a step fails in the browser) | `bug` |
| Structure, style or drift fixes only | `task` |
| Missing docs | `story` |
| Needs investigation before a fix can be drafted | `spike` |

## Title

Every doc ticket title starts with `[<slug>]`, the doc's `slug` from its frontmatter, or the slug the user gave during the [questions](format-check.md#questions) when it was missing. Then name the parts that failed, in this order: `Fix structure, style and content`, `Fix structure and style`, `Fix style and content`, `Fix structure`, `Fix style`, `Fix content`. For example: `[add-a-route] Fix structure, style and content`. A missing-docs ticket starts with `[missing]` and the proposed slug: `[missing] [loyalty-limits] Add docs`.

## Description (project template headings, in order)

- **Goal:** where to work and what the fix achieves: the docs repo as `<owner/name>` (from the `origin` remote of `DOC_CHECKER_DOCS_REPO`), the docs root, the doc's path from the repo root, its type, and the docs repo commit the diff was made against (its `HEAD` when the check ran; say so if the doc had uncommitted changes).
- **Description:** what failed, grouped under **Structure**, **Style** and **Content**, leaving out any group with no findings. Structure findings name the exact field, heading or link. Each style finding gives its rule ID, location (line, or the draft's section when structure failed), exact text and corrected text. Each content finding quotes the doc line and the browser result or code reference. List the user's answers to the [questions](format-check.md#questions) the fix relies on, and any open `TODO:` items. If the browser run was `blocked`, say so and why.
- **Acceptance criteria:** the proposed fix as **one diff** covering every finding, then the checks written out as described in "Self-contained checks" below, and always these items, in this order:
  - `- [ ] Apply the fix. If the diff no longer applies because the doc changed after <commit>, make the same changes by hand from the findings in the Description.`
  - `- [ ] Verify the doc on the docs platform: build or preview the docs and open the page. Do not test it on the platform the doc describes.`
  - `- [ ] Create a PR in the docs repo with this fix and link it to this ticket.`

  Every item must be something the builder can finish before the PR is reviewed. Nothing that waits for a merge goes here.
- **Testing & verification:** how to confirm the doc on the docs platform. See "Testing a doc change" below.
- **Additional context:** the code PR, the doc's `relates_to`, and any warning rule (W1 to W7) findings, labelled as notes. End with this paragraph, as written:

  > After merge (not part of building this ticket): whoever merges the PR moves this ticket to Done. Do not set `last_verified` or `verified_commit` by hand: the next `/doc-checker audit` stamps the doc once it passes every check, including a browser run.

If the project has no template, use these headings.

## Self-contained checks

Whoever builds the ticket may not have this skill. They cannot look up rule IDs, specs or "the format check", so never use them as a criterion. Write every check as a checkbox that can be ticked by opening the file. A rule ID may follow in brackets, for tracing only.

- **Structure.** From `specs/<doc_type>.md`, list for this doc:
  - each required frontmatter field by name, and `doc_type` and `slug` with their exact values;
  - each required `##` heading, exactly as written, in order, and that there are no other `##` headings except the optional ones the spec allows (name them);
  - that every relative link in `## Prerequisites`, `## Related` and `## Next steps` points at a file that exists under the docs root (give the docs root path).

  Include this when structure failed or for a new doc. For any other ticket, one line is enough: "The frontmatter fields and `##` headings are unchanged."
- **Style findings.** One checkbox per finding: the location, the exact text and the corrected text, with the rule name. For example: `- [ ] Line 14: "color" → "colour" (S1 British spelling)`, or when structure failed, `- [ ] Steps section: "color" → "colour" (S1 British spelling)`.
- **Content findings.** One checkbox per finding: the doc text as it is and what it must say instead, with the evidence in brackets. For example: `- [ ] Step 3: "Open **Settings › Routes**" → "Open **Admin › Routing**" (seen on the test site)`.
- **Open `TODO:` items.** One checkbox per item the user could not answer: `- [ ] Replace the TODO in <section> with <what is needed>`.
- **New prose.** When the fix adds or rewrites prose (a restructure, a content fix or a new doc), add one checkbox: "The new or changed text passes each of these tests". Under it, list the [style guide](style-guide.md) error rules as plain questions, copying each rule's test and its Don't and Do example, and write out the Terms and Avoid lists for S6 and S12. Leave out rules that cannot apply to the text, such as S3 and S4 when it has no numbered steps.

Under **Testing & verification**, you may add: "If the `doc-checker` skill is installed, `/doc-checker format <path>` should report structure `pass` and style `pass`. Do not raise tickets from that run." This is a shortcut only: the checkboxes above must be enough without it.

## Testing a doc change

These tickets are built later, for example with the `cadence` skill's `build`. The person or agent building one must test the doc **on its own platform, not on the platform it documents**.

- **Docs platform:** where the docs are built, published and read. Testing there means building or previewing the docs, opening the page at its published path, and confirming it renders, its links and navigation entry work, and the structure and style checkboxes in the acceptance criteria are met.
- **Documented platform:** the product the doc describes. Do **not** run the product to test a doc change. Whether the doc matches the product is what `/doc-checker audit` checks, with its own browser run, not part of building this ticket.

When writing **Testing & verification**, state:

1. The command or steps to build or preview the docs platform. Read them from the docs repo (its README or manifest scripts). If they are not clear, ask the user, and if they cannot say, write "Not known: ask the docs owner" instead of guessing.
2. The page path to open once it is running.
3. What to confirm: the page renders, internal links resolve, the new or changed content is there, and the structure and style checkboxes in the acceptance criteria are met. For a new doc, also that it appears in the navigation under the right group, next to the docs on the same topic.
4. A line saying the product is not part of this test.

## Dedupe a doc ticket (before every create)

Only tickets in the **backlog lane** count. A ticket in any other lane is ignored completely: it never blocks a new ticket and is never updated, because someone may already be working on it and would miss new comments. Search the board:

1. `list_tickets` with `text: "[<slug>]"` (brackets included) and `done: false`. Keep only tickets whose title starts with exactly `[<slug>]` and whose lane is the backlog lane.

Then:

- **Backlog ticket found:** it's a duplicate. Don't create one. If the run found something new, update it with `update_ticket` (send the last-read `version`): merge the new findings into its groups, replace the diff with one covering them all, update the title and type if the failed parts changed, and add a comment saying what changed. If nothing is new, leave it alone.
- **None found:** create the ticket, even if one for the same doc is already in progress, in review or done.
- One backlog ticket per doc, holding every kind of finding (structure, style and content).

## Dedupe a missing-docs ticket

These have no doc yet, so match on code paths, not slug:

1. `list_tickets` with `type: "story"` and `done: false`, keep only backlog-lane tickets, and read each ticket's proposed `relates_to` for overlapping paths.

Any overlap with a backlog ticket is a duplicate: update that ticket instead of creating one.

## Done means merged

Only move a ticket to Done once its PR is merged (the agent never does this). A ticket in Done whose fix isn't merged is raised again on the next run.

## When not to raise a ticket

The checker must not invent work.

- Only the mechanical checks in the spec can fail a format check.
- Only error rules (S1 to S12) can fail the style check. Warning rules never raise or reopen a ticket.
- Never raise or reopen a ticket for optional items, recommendations, tone or length.
- A content ticket needs evidence: a statement the code contradicts, or a documented step that fails in a browser run. Quote the doc line and the code or run result.
- A `blocked` browser run raises no content findings. The doc's structure and style findings from the same run still go in its ticket, with the browser run listed as `blocked`.
- If no check fails, report the doc as passing and stop.
