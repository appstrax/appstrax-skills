# Tickets

Every issue becomes a Cadence ticket with a proposed fix. No work happens without a ticket. Use the `cadence` skill and its MCP server for all Cadence reads and writes; follow its MCP contract reference for real tool names and versions. Never invent ids.

Show findings and ask the user before raising or updating tickets.

## Where tickets go

From config ([setup](setup.md)): the Cadence project id, and the **backlog lane** id and name. Call `whoami` first; the agent needs `tickets:write` and `comments:write`. Read the project's `ticketTemplate` with `get_project` and write descriptions in its shape. New tickets go in the backlog lane. Do not set a sprint unless the project uses sprints and the user says to. Never move a ticket to Done.

| Kind | Type |
|---|---|
| Drift fix | `task` |
| Doc factually wrong | `bug` |
| Missing docs | `story` |
| Needs investigation before a fix can be drafted | `spike` |

## Title

Every doc ticket title starts with `[<slug>]`, the doc's `slug` from its frontmatter: `[add-a-loyalty-amount] Reformat how-to`. A missing-docs ticket starts with `[missing]` and the proposed slug: `[missing] [loyalty-limits] Add docs`.

## Description (project template headings, in order)

- **Goal:** the doc path and type, and what the fix achieves.
- **Description:** what failed, with evidence (browser-run notes or code references). Each style finding gives its rule ID, line, exact text and corrected text.
- **Acceptance criteria:** the proposed fix as a diff, the format check passing, the style error rules (S1 to S12) passing on the fixed text, and always these items, in this order:
  - `- [ ] Create a PR in the docs repo with this fix and link it to this ticket.`
  - `` - [ ] After the PR merges, update `last_verified` and `verified_commit` in the doc's frontmatter. ``
  - `- [ ] After the PR merges, move this ticket to Done.`
- **Testing & verification:** the saved script or steps that confirm the fix.
- **Additional context:** the code PR, the doc's `relates_to`, and any warning rule (W1 to W7) findings, labelled as notes.

If the project has no template, use these headings.

## Dedupe a doc ticket (before every create)

Only tickets in the **backlog lane** count. A ticket in any other lane is ignored completely: it never blocks a new ticket and is never updated, because someone may already be working on it and would miss new comments. Check both, in this order:

1. **State file:** look up the doc's path. If it has a ticket, read it with `get_ticket`. Ignore it unless it is in the backlog lane.
2. **Board:** `list_tickets` with `text: "[<slug>]"` (brackets included) and `done: false`. Keep only tickets whose title starts with exactly `[<slug>]` and whose lane is the backlog lane.

Then:

- **Backlog ticket found:** it's a duplicate. Don't create one. If the run found something new, update it with `update_ticket` (send the last-read `version`) and add a comment saying what changed. If nothing is new, leave it alone.
- **None found:** create the ticket, even if one for the same doc is already in progress, in review or done.
- One backlog ticket per doc, whatever the kind (format, style or content).

## Dedupe a missing-docs ticket

These have no doc yet, so match on code paths, not slug:

1. **State file:** look in `missing_docs` for an entry whose paths overlap the uncovered paths.
2. **Board:** `list_tickets` with `type: "story"` and `done: false`, keep only backlog-lane tickets, and read each ticket's proposed `relates_to` for overlapping paths.

Any overlap with a backlog ticket is a duplicate: update that ticket instead of creating one.

## Done means merged

Only move a ticket to Done once its PR is merged (the agent never does this). A ticket in Done whose fix isn't merged is raised again on the next run.

## When not to raise a ticket

The checker must not invent work.

- Only the mechanical checks in the spec can fail a format check.
- Only error rules (S1 to S12) can fail the style check. Warning rules never raise or reopen a ticket.
- Never raise or reopen a ticket for optional items, recommendations, tone or length.
- A content ticket needs evidence: a statement the code contradicts, or a documented step that fails in a browser run. Quote the doc line and the code or run result.
- A `blocked` doc raises nothing.
- If no check fails, report the doc as passing and stop.

## Record

After creating or updating a ticket, store its id and key in state ([state](state.md)).
