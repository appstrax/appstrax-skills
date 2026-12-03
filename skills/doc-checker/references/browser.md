# Browser runs

Alignment against the live product is checked in a browser on a **test site**. Browser runs are required for `audit`, and for `check` when a preview or test URL exists.

## Tools

- **Playwright MCP** is required. **Claude in Chrome** is the fallback when Playwright is unavailable.
- Check at the start that one is available. If neither is, stop and say so. Do not continue by reading code only.
- Read text accessibility snapshots, not screenshots.
- Reuse saved scripts from `scripts/` under the project's `docs-automation/` folder when they exist. Save passing runs as scripts. If a script is missing or fails, follow the documented steps adaptively from the accessibility tree and record where they diverge.

## Test site

- A test site URL is **required before any browsing starts**. Take it from the command, or from `test_url` in config. Never guess it from the docs, the code or the live product.
- Show the host to the user and ask them to confirm it is a test environment. Stop if the host looks like production and the user has not confirmed otherwise.
- Browser runs never submit anything that changes data. Cancel at the last step. Take the result of saving from the code.

## Sign-in

Docs are tested behind sign-in, so a signed-in session is required before the first doc runs.

1. **Manual sign-in (default).** Open the test site and pause. Ask the user to sign in themselves in that browser session, then say when they are done. Never ask for passwords in chat and never type them.
2. **Saved session (optional).** The user may keep a signed-in browser profile or session state. It must live outside the repo or be gitignored. Reuse it only for the test site it was made for.
3. **Env file (opt-in, Playwright only).** The user may provide test-account credentials in a gitignored env file, used by a saved sign-in script that reads the values itself. Rules:
   - Test accounts on the test site only, never production or real users.
   - The agent reads the variable names from config, never the values, and never prints them.
   - Accounts with two-factor sign-in always use manual sign-in.
   - Never commit the env file. If it is not gitignored, stop and say so.

### Role

If a doc has `requires_role`, tell the user which role to sign in as before running it. Group docs by role so the user signs in once per role.

### Expiry

If a run lands on a login page, pause and ask the user to sign in again. If they cannot, record the doc as `blocked`, not `fail`. A `blocked` doc never raises a ticket.

## Alignment check by type

Run every doc in a browser where it describes something visible, then compare with the code.

| Type | Browser run | Code |
|---|---|---|
| how-to, tutorial | Follow each documented step. Record the step where the run diverges from the doc. Use the exact UI labels shown. | Check what the steps do against the code where behaviour is not visible. |
| reference | Open the matching page or screen and confirm the documented fields, options and limits are there. | Regenerate the facts from code and compare with the doc. |
| explanation | Run only the parts that describe UI. | Check the described behaviour against the code. |

If the code and doc disagree, the code is right.

## Evidence

Record per doc in state: `browser_check` (`pass`, `fail`, `blocked` or `not_run`), the step where it diverged, and the quoted doc text plus what the browser or code showed. A ticket quotes the doc line and the run or code result.

A content ticket needs evidence: a statement the code contradicts, or a documented step that fails in a browser run.

## Drafting a fix after a failed run

- **Small drift:** draft targeted edits.
- **Total drift (such as a UI overhaul):** re-explore the new flow and draft a rewrite of the affected section, keeping slug, goal and links. Flag stale screenshots and related explanation docs.
- Self-check: the doc with the fix applied must pass the format check and break no style error rule.
