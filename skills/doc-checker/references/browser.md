# Browser runs

Alignment against the live product is checked in a browser on a **test site**. The browser run is **never skipped**, except when no browser tool is available (see Tools). A doc that failed structure or style still gets its browser run, following its restructure draft when it has one ([format check](format-check.md#restructure-draft)). Nothing else is a reason to skip it: a missing preview URL or a page that won't load is `blocked`, recorded as an issue, and the run continues. An expired sign-in is a missing sign-in, which stops the run once for the user to sign in.

## Tools

- **Claude in Chrome comes first** when the agent has it. **Playwright MCP is the backup**, and the only option for agents without Claude in Chrome.
- Check at the start which one is available, and tell the user which one the run will use.
- **If neither is available, the browser run is skipped** and nothing else is. Say so at the top of the report. Every affected doc gets `browser_check: not_run` and is never marked passing. Other checks and their tickets still run.
- Read text snapshots (the page's accessibility tree or text), not screenshots.
- Follow the documented steps adaptively from the page and record where they diverge.
- Nothing is saved between runs: no scripts, no results, no session data.
- Claude in Chrome acts in the user's real browser with their own sign-ins. Use it only on the confirmed test site. Never open other sites, accounts or tabs of the user's.

## Test site

- A test site URL is **required before any browsing starts**. Take it from the command or `DOC_CHECKER_TEST_URL`, or ask. Never guess it from the docs, the code or the live product.
- Show the host to the user and ask them to confirm it is a test environment. Stop if the host looks like production and the user has not confirmed otherwise.
- The test site is a test environment. Browser runs follow each documented how-to through to its result, including any step that creates, saves, submits, or otherwise changes data. The user's confirmation of the test site is their approval for all of it. Do not ask before making changes, and do not ask which existing record, account, or resource to use. Where a how-to needs something that does not exist yet, create it. Create entities and submit forms without asking.
- Where a how-to names something that does not match what exists exactly (a label, a name, an option), use the closest match the run can work with, record the mismatch as an issue, and continue. Do not ask.
- Guardrails, all required:
  - Only on the confirmed test site. Never on a production host, even if a step seems to lead there.
  - Purchases and payments are allowed when a documented step makes them, since the run only ever uses test sites.
  - Name records the run creates so they are easy to find, for example with a `doc-checker test` prefix, and list every change in the run report (what was created, saved or submitted, and where). The skill keeps no files, so the report is the only record for cleanup.
  - If a change fails or leaves the account in an unexpected state, record it as an issue with the steps taken, mark the doc `fail`, and continue with the next check. Do not stop the run.

## Sign-in

Docs are tested behind sign-in, so a signed-in session is required before the first doc runs.

1. **Manual sign-in (default).** Open the test site and pause. Ask the user to sign in themselves in that browser session, then say when they are done. Never ask for passwords in chat and never type them.
2. **Already signed in.** If the browser is already signed in to the test site, ask the user to confirm it is the right account and role, then reuse it. Never reuse a session for any other site.

The skill never stores, reads or types credentials, and keeps no session data.

### Role

If a doc has `requires_role`, tell the user which role to sign in as before running it. Group docs by role so the user signs in once per role.

### Expiry

If a run lands on a login page, that is a missing sign-in. Ask the user to sign in again, once, then resume the interrupted doc from the start of its steps. Do not record it as `blocked`. A `blocked` browser run raises no content findings and the doc is never marked passing. Its structure and style findings still go in its ticket ([tickets](tickets.md)).

## Alignment check by type

Every doc gets a browser run. What the run covers depends on the type. Then compare with the code.

| Type | Browser run | Code |
|---|---|---|
| how-to, tutorial | Follow each documented step. Record the step where the run diverges from the doc. Use the exact UI labels shown. | Check what the steps do against the code where behaviour is not visible. |
| reference | Open the matching page or screen and confirm the documented fields, options and limits are there. | Regenerate the facts from code and compare with the doc. |
| explanation | Run only the parts that describe UI. | Check the described behaviour against the code. |

If the code and doc disagree, the code is right.

## Evidence

Keep per doc, for the run's report and any ticket: the browser result (`pass`, `fail`, `blocked` or `not_run`), the step where it diverged, and the quoted doc text plus what the browser or code showed. A ticket quotes the doc line and the run or code result. Nothing is written to disk.

A content ticket needs evidence: a statement the code contradicts, or a documented step that fails in a browser run.

## Flags

A **flag** is a mismatch that does not stop a reader from doing the task. It is not a `fail`. Examples: a UI label named slightly differently in the doc (the doc says "Access Logs", the tab is "Access", and it shows what the doc describes), an outdated icon or colour description, or a step that works but in a different order than the UI shows.

- A flag is listed in the summary under "Flags", with the doc line, the UI text or code result, and the suggested wording.
- A flag does not fail the browser check and does not block a doc from passing. It also raises no ticket by itself.
- If a flag is part of a larger real failure (the step cannot be completed, or the code contradicts the doc), it is a `fail` and follows the ticket rules.
- Ask about flags once at the end of the run, with the other findings, and raise a ticket only if the user asks for one.

## Drafting a fix after a failed run

- **Small drift:** draft targeted edits.
- **Total drift (such as a UI overhaul):** re-explore the new flow and draft a rewrite of the affected section, keeping slug, goal and links. Flag stale screenshots and related explanation docs.
- Fold the fix into the doc's one diff with its structure and style fixes ([audit](audit.md#combine)).
- Self-check: the doc with the whole fix applied must pass the structure check and break no style error rule.
