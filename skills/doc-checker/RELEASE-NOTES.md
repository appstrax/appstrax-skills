# doc-checker release notes

Newest first. The skill's version is in `metadata.version` in [SKILL.md](SKILL.md). Each release is tagged `doc-checker-v<version>` in the skills repo.

## 0.1.3

Every issue in a doc is now found in one run and raised in one ticket.

- **Structure is no longer a gate.** `audit` and `pr-review` no longer refuse a doc that fails structure and send you to `format`. Every doc goes through structure, style and (in `audit` and `pr-review`) the browser run in the same pass.
- **Questions for the fix.** When structure fails, the skill asks for what the fix needs that only you can decide: confirming the type, a missing slug, where stray content goes, what an empty required section should say. It asks once, in one batch for every doc in scope, with a suggestion for each. Anything left unanswered becomes a `TODO:` on the ticket.
- **Style runs on the restructure draft.** A doc that fails structure is still style-checked, on the draft built from your answers, so the findings match the proposed text. Those findings cite the section instead of a line number. The style check can also ask when the right fix depends on meaning, and still leaves out anything it is unsure breaks a rule.
- **`audit` runs in two phases.** Phase 1 is the desk check for every doc, with the questions answered up front. Phase 2 is sign-in and the browser run for every doc, with no pauses for questions.
- **One ticket per doc.** Structure, style and content findings go in one ticket, with one combined diff and a checkbox group for each. The title names the failed parts, for example `[add-a-route] Fix structure, style and content`. The type is `bug` when content is wrong, otherwise `task`. The separate reformat and `Fix style errors` tickets are gone.
- A blocked browser run no longer holds back a doc's structure and style findings: they are still ticketed, with the browser part listed as `blocked`.
- **New tickets go in the active sprint.** Every new ticket is placed in the project's running sprint when there is one, and in the backlog (no sprint) otherwise, resolved fresh each time tickets are raised. It no longer waits for you to name a sprint. Tickets still start in the confirmed backlog lane, so dedupe is unchanged, and updating an existing ticket never moves its sprint.
- `setup` offers a local rules file, `DOC_CHECKER.md`, in the working folder. It is created after asking from a starter template, excluded from git locally, and never overwritten. It holds this codebase's rules only (docs conventions, paths to skip, ticket criteria, test site notes). Settings stay in `.doc-checker.env`.
- The rules file adds rules but cannot override the skill's own rules. A conflicting rule is reported, not followed.
- Setup check 2a reports whether the rules file exists, is excluded and is untracked. A missing file does not block any command.

## 0.1.2

- Ticket acceptance criteria no longer say "format check passes" or "S1 to S12 pass", which a builder without this skill cannot check. Tickets now write each check out in full: the required frontmatter fields and headings for the doc type, one checkbox per style finding with its line and corrected text, and the style rule tests as plain questions for any new prose. See [tickets](references/tickets.md#self-contained-checks).
- The ticket's Goal names the docs repo (`owner/name`), the docs root, the doc's path from the repo root and the commit the diff was made against. A new first acceptance item says to make the changes by hand from the findings if the diff no longer applies.
- Acceptance criteria no longer include "after the PR merges" items, which a builder could never finish. Moving the ticket to Done is left to whoever merges, and stamping `last_verified` and `verified_commit` is left to the next `audit`. Both are noted in Additional context.

## 0.1.1

- `audit` no longer pauses between docs to ask whether to continue. Only the documented gates (docs repo confirmation, scope over 10 docs, test site confirmation, sign-in, tickets, stamping) stop the run.

## 0.1.0 (first draft)

Not yet tested against a real project.

- Commands: `format` (structure check, then style check), `audit` (format gate, style, alignment, browser run, area gap search), `pr-review` (PR drift and missing docs), `status`, `setup`.
- Browser runs use Claude in Chrome first and Playwright MCP as the backup, on a user-confirmed test site. They are never skipped unless no browser tool is available.
- Tickets are raised through the `cadence` skill, which is required. Doc tickets must be tested on the docs platform, not the platform the doc describes.
- Missing docs are drafted in full and placed in the navigation group of the docs on the same topic.
- Stateless: no results, state or script files. A passing doc gets `last_verified` and `verified_commit` stamped in its frontmatter, after asking.
- Settings come from the command, `.doc-checker.env` in the working folder (created by `setup` after asking, excluded locally from git), or `DOC_CHECKER_*` environment variables.
- The skill tells the user when a newer version is available. See [updates](references/updates.md).

### Updating

```sh
npx skills update doc-checker -p   # project install
npx skills update doc-checker -g   # global install
```
