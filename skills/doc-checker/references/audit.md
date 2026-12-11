# Audit

`/doc-checker audit [file/folder]` checks existing docs, then looks for missing docs in the same area.

## Before starting

1. Setup checks pass: docs repo, Cadence, and a browser tool (see [setup](setup.md), [browser](browser.md)).
2. Test site URL provided and confirmed (see [browser](browser.md)). Sign-in happens at the start of phase 2, after the questions.
3. Resolve the scope to a list of docs. With no argument, ask which file or folder; do not default to everything. `--stale` selects every doc under the docs root whose `last_verified` is missing or more than 14 days ago.
4. Assess every doc in scope for whether it can run: its prerequisites, its required role, and whether the browser can reach its steps. Record each as runnable or blocked before the run starts.
5. If the scope is more than 10 docs, say how many and ask before continuing.
6. Group the docs by `requires_role` so sign-in happens once per role.

## Per doc

Isolate each doc: one failure never stops the rest. Between docs, do not ask whether to continue. Only the gates in this file and [browser](browser.md) stop the run.

Partial results are not checkpoints. A finished doc, a finished browser step, a failed check, or a finished role group does not end the run or prompt a question. Record the result and go straight to the next step. The only confirmations are the gates in this file and [browser](browser.md).

A **blocker** is anything that stops one doc from being checked: a page that won't load, a missing fork or record, a test site error. A blocker is recorded, never a stop:

1. Mark the doc's browser run `blocked` with the reason and the step where it stopped, record it as an issue, and move on to the next doc.
2. Work through every other doc first.
3. At the end, retry each blocked doc once, without asking. Any doc still blocked stays in the summary as `blocked`, with its issue. Its desk check findings still stand.

A **discrepancy** is a label, name, or detail that differs from the product or the code. Record it as an issue with its evidence and continue. A discrepancy that does not stop the task is a flag ([browser](browser.md)). Recording an issue never stops the run.

The run has two phases, so every question is answered before sign-in and the browser phase never pauses for one.

### Phase 1: desk check (no browser)

For every doc in scope, run the [desk check](format-check.md#desk-check): structure check, restructure draft, style check. Structure is not a gate: a doc that fails it still goes through every later step.

Collect the questions for **every doc in scope** (structure questions, and style questions that depend on meaning, see [style check](style-check.md)) and ask them in **one batch**, after all the structure checks. Then build the drafts and run the style checks. This batch is a gate, like the others in this file.

### Phase 2: alignment and browser run

For every doc, run the alignment check and browser run on the test site ([browser](browser.md)), grouped by role. Follow the restructure draft when the doc has one, otherwise the doc as it is. Every doc gets a browser run, even when structure or style failed. It is skipped only when no browser tool is available.

### Combine

For each doc, fold the content findings into the desk check's fix: one diff against the doc as it is, covering structure, style and content. Self-check it: the fixed doc must pass the structure check and break no style error rule.

A doc is marked passing only when structure, style and browser checks all pass. Every finding for a doc goes in the report and in **one ticket** for that doc.

## Gap search

After the docs, look for features in the **area** the audited docs cover that none of them describe. See [missing docs](missing-docs.md), area mode.

## Summary

Show one table: doc, type, structure, style, browser, result. Below it list findings per doc (structure, style, content), then open `TODO:` items, then flags (see [browser](browser.md)), then blocked docs, then missing-doc candidates.

## Tickets

Ask before raising. Each failing doc gets **one ticket** covering every finding from the run: structure, style and content. Run the dedupe check and raise or update it as described in [tickets](tickets.md). A blocked browser run does not hold back the doc's structure and style findings: they are still ticketed, with the browser part listed as `blocked`.

## Acceptance

- Running `audit` twice on unchanged docs creates zero new tickets while the first run's tickets are still in the backlog lane.
- Once a ticket has moved on, a new run raises a fresh ticket for any failure that is still open.

## Stamp

When the run is done, stamp the docs that passed every check, after asking the user once ([verification](verification.md)).
