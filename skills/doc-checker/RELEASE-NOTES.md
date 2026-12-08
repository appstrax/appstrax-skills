# doc-checker release notes

Newest first. The skill's version is in `metadata.version` in [SKILL.md](SKILL.md). Each release is tagged `doc-checker-v<version>` in the skills repo.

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
