# Audit

`/doc-checker audit [file/folder]` checks existing docs, then looks for missing docs in the same area.

## Before starting

1. Setup checks pass: docs repo, Cadence, and a browser tool (see [setup](setup.md), [browser](browser.md)).
2. Test site URL provided and confirmed; user signed in (see [browser](browser.md)).
3. Resolve the scope to a list of docs. With no argument, ask which file or folder; do not default to everything. `--stale` selects every doc under the docs root whose `last_verified` is missing or more than 14 days ago.
4. Assess every doc in scope for whether it can run: its prerequisites, its required role, and whether the browser can reach its steps. Record each as runnable or blocked before the run starts.
5. If the scope is more than 10 docs, say how many and ask before continuing.
6. Group the docs by `requires_role` so sign-in happens once per role.

## Per doc

Isolate each doc: one failure never stops the rest. Between docs, do not ask whether to continue. Only the gates in this file and [browser](browser.md) stop the run.

Partial results are not checkpoints. A finished doc, a finished browser step, a failed check, or a finished role group does not end the run or prompt a question. Record the result and go straight to the next step. The only confirmations are the gates in this file and [browser](browser.md).

A **blocker** is anything that stops one doc from being checked: a page that won't load, a missing fork or record, a test site error. A blocker is recorded, never a stop:

1. Mark the doc `blocked` with the reason and the step where it stopped, record it as an issue, and move on to the next doc.
2. Work through every other doc first.
3. At the end, retry each blocked doc once, without asking. Any doc still blocked stays in the summary as `blocked`, with its issue.

A **discrepancy** is a label, name, or detail that differs from the product or the code. Record it as an issue with its evidence and continue. A discrepancy that does not stop the task is a flag ([browser](browser.md)). Recording an issue never stops the run.

For each doc, in order:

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
