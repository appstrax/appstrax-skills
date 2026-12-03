# Audit

`/doc-checker audit [file/folder]` checks existing docs, then looks for missing docs in the same area.

## Before starting

1. Config loaded, and a browser tool available (see [setup](setup.md), [browser](browser.md)).
2. Test site URL provided and confirmed; user signed in (see [browser](browser.md)).
3. Resolve the scope to a list of docs. With no argument, ask which file or folder; do not default to everything. `--stale` selects every doc whose `last_audit` in state is more than 14 days ago or missing.
4. If the scope is more than 10 docs, say how many and ask before continuing.
5. Group the docs by `requires_role` so sign-in happens once per role.

## Per doc

Isolate each doc: one failure never stops the rest.

1. **Format gate.** The doc's recorded `format_check` must be `pass` under the current spec version ([format check](format-check.md)). If not, skip it and list it under "needs `/doc-checker format`".
2. **Style check** ([style check](style-check.md)).
3. **Alignment and browser run** on the test site ([browser](browser.md)). Every doc gets a browser run.
4. Draft a fix for each failure. Self-check it.

Record the result in state ([state](state.md)). A doc is marked passing only when format, style and browser checks all pass. When a doc passes everything and no ticket was raised, set `last_audit` to today and `verified_commit` to the code repo head commit checked.

## Gap search

After the docs, look for features in the **area** the audited docs cover that none of them describe. See [missing docs](missing-docs.md), area mode.

## Summary

Show one table: doc, type, format, style, browser, result. Below it list findings, then blocked docs, then missing-doc candidates.

## Tickets

Ask before raising. For each confirmed finding, run the dedupe check and raise or update tickets as described in [tickets](tickets.md). Then record ticket ids in state.

## Acceptance

- Running `audit` twice on unchanged docs creates zero new tickets while the first run's tickets are still in the backlog lane.
- Once a ticket has moved on, a new run raises a fresh ticket for any failure that is still open.
