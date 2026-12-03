# doc-checker

Agent skill that checks documentation against code, using a browser on a test site, and raises Cadence tickets for what it finds. It reports only: it never edits docs or code, commits, or opens PRs. It runs only when you start it.

**Status:** first draft. Not yet tested against a real project.

## Commands

| Command | Does |
| --- | --- |
| `/doc-checker format [path]` | Format check on all docs, or the path. Must pass before a doc can be audited or checked. |
| `/doc-checker audit [file/folder]` | Format gate, style check, code alignment and a browser run for each doc, then a search for missing docs in that area. |
| `/doc-checker check [PR]` | Checks a PR for docs drift and missing docs. With no argument it lists open PRs and asks which to check. |
| `/doc-checker status` | Read-only report from the state file. |
| `/doc-checker setup` | Creates or verifies config, browser, `gh` and Cadence access. |

## Requirements

- Environment variable `DOC_CHECKER_DOCS_REPO` set to the local path of your docs repo. Required for every command.
- Playwright MCP (required), or Claude in Chrome as the fallback.
- A test site URL. Browser runs never use a production site and never submit data.
- A signed-in browser session on the test site. By default you sign in yourself when asked. An env file of test credentials is opt-in. See [browser](references/browser.md).
- The [cadence](../cadence/README.md) skill and MCP server, required for every command. Install it together with this skill:

  ```sh
  npx skills add appstrax/appstrax-skills --skill cadence --skill doc-checker
  ```
- `gh` access to the docs and code repos.
- Project config in the docs repo under `docs-automation/`. See [setup](references/setup.md).

## Docs it expects

Plain Markdown with frontmatter (`doc_type`, `slug`, `title`, `relates_to`) and the section structure in [references/specs/](references/specs/). The style rules are in [style-guide.md](references/style-guide.md).

## Limitations

- Not tested with real runs yet.
- Format checks cover structure only: frontmatter and sections. Site-specific markup is not checked.
- Open PRs are checked in a browser only when you provide a preview URL.
