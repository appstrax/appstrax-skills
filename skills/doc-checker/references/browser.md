# Browser runs

Alignment against the live product is checked in a browser on a **test site**. The browser run is **never skipped**, except when no browser tool is available (see Tools). A doc that failed style still gets its browser run. Nothing else is a reason to skip it: a missing preview URL or an expired sign-in is `blocked`, and is reported as such.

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
- Browser runs follow each documented how-to through to its result, including steps that create, save or submit data. The user's confirmation of the test site is also their approval for those changes, so the run does not stop to ask at each one.
- Guardrails, all required:
  - Only on the confirmed test site. Never on a production host, even if a step seems to lead there.
  - Purchases and payments are allowed when a documented step makes them, since the run only ever uses test sites.
  - Name records the run creates so they are easy to find, for example with a `doc-checker test` prefix, and list every change in the run report (what was created, saved or submitted, and where). The skill keeps no files, so the report is the only record for cleanup.
  - If a change fails or leaves the account in an unexpected state, stop the run and say so in the report.

## Sign-in

Docs are tested behind sign-in, so a signed-in session is required before the first doc runs.

1. **Manual sign-in (default).** Open the test site and pause. Ask the user to sign in themselves in that browser session, then say when they are done. Never ask for passwords in chat and never type them.
2. **Already signed in.** If the browser is already signed in to the test site, ask the user to confirm it is the right account and role, then reuse it. Never reuse a session for any other site.

The skill never stores, reads or types credentials, and keeps no session data.

### Role

If a doc has `requires_role`, tell the user which role to sign in as before running it. Group docs by role so the user signs in once per role.

### Expiry

If a run lands on a login page, pause and ask the user to sign in again. If they cannot, record the doc as `blocked`, not `fail`, and list it in the summary. A `blocked` doc never raises a ticket and is never marked passing.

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

## Drafting a fix after a failed run

- **Small drift:** draft targeted edits.
- **Total drift (such as a UI overhaul):** re-explore the new flow and draft a rewrite of the affected section, keeping slug, goal and links. Flag stale screenshots and related explanation docs.
- Self-check: the doc with the fix applied must pass the format check and break no style error rule.
