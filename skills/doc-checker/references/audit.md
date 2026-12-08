# Audit

`/doc-checker audit [file/folder]` checks existing docs, then looks for missing docs in the same area.

## Before starting

1. Setup checks pass: docs repo, Cadence, and a browser tool (see [setup](setup.md), [browser](browser.md)).
2. Test site URL provided and confirmed; user signed in (see [browser](browser.md)).
3. Resolve the scope to a list of docs. With no argument, ask which file or folder; do not default to everything. `--stale` selects every doc under the docs root whose `last_verified` is missing or more than 14 days ago.
4. If the scope is more than 10 docs, say how many and ask before continuing.
5. Group the docs by `requires_role` so sign-in happens once per role.

## Per doc

Isolate each doc: one failure never stops the rest. Between docs, do not ask whether to continue. Only the gates in this file and [browser](browser.md) stop the run.

Partial results are not checkpoints. A finished doc, a finished browser step, a failed check, or a finished role group does not end the run or prompt a question. Record the result and go straight to the next step. The only confirmations are the gates in this file and [browser](browser.md).

A **blocker** is anything that stops one doc from being checked right now: an expired sign-in, a page that won't load, a test site that is down. When a doc hits a blocker:

1. Mark it `blocked` with the reason, and move on to the next doc.
2. Work through every unblocked doc first, so the run finishes as much as it can.
3. At the end, retry the blocked docs once. Ask the user to fix the blocker only if the retry is still blocked, and ask once for all of them, not per doc.
4. Any doc still blocked stays in the summary as `blocked`, with its reason.

1. **Format gate.** Run the [format check](format-check.md) on the doc now. If it fails, do not audit it: list it under "needs `/doc-checker format`" with the failed checks.
2. **Style check** ([style check](style-check.md)).
3. **Alignment and browser run** on the test site ([browser](browser.md)). Every doc gets a browser run, even when style failed. It is skipped only when no browser tool is available.
4. Draft a fix for each failure. Self-check it.

A doc is marked passing only when format, style and browser checks all pass. The result goes in the report and in any ticket.

## Gap search

After the docs, look for features in the **area** the audited docs cover that none of them describe. See [missing docs](missing-docs.md), area mode.

## Summary

Show one table: doc, type, format, style, browser, result. Below it list findings, then flags (see [browser](browser.md)), then blocked docs, then missing-doc candidates.

## Tickets

Ask before raising. For each confirmed finding, run the dedupe check and raise or update tickets as described in [tickets](tickets.md).

## Acceptance

- Running `audit` twice on unchanged docs creates zero new tickets while the first run's tickets are still in the backlog lane.
- Once a ticket has moved on, a new run raises a fresh ticket for any failure that is still open.

## Stamp

When the run is done, stamp the docs that passed every check, after asking the user once ([verification](verification.md)).
