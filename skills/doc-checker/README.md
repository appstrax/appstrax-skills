# doc-checker

Agent skill that checks documentation against code, using a browser on a test site, and raises Cadence tickets for what it finds. It never edits code, commits, or opens PRs. The only doc edit it makes is stamping `last_verified` and `verified_commit` in a doc that passed every check, after you confirm, left uncommitted. It runs only when you start it.

**Status:** first draft. Not yet tested against a real project.

## Commands

| Command | Does |
| --- | --- |
| `/doc-checker format [path]` | Structure check, questions where the fix needs your input, then style check, on all docs or the path. One ticket per failing doc covering both. No browser. |
| `/doc-checker audit [file/folder]` | The same as `format`, plus code alignment and a browser run for each doc, then a search for missing docs in that area. Every issue for a doc is found in one run and goes in one ticket. |
| `/doc-checker pr-review [PR]` | Reviews a PR for docs drift and missing docs. With no argument it lists open PRs and asks which to check. |
| `/doc-checker status` | Read-only report built live from a format check, each doc's `last_verified`, and Cadence tickets. |
| `/doc-checker setup` | Verifies the docs repo, Cadence, browser, test site and `gh` access. |

## Requirements

- The local path of your docs repo as `DOC_CHECKER_DOCS_REPO`, given in a `.doc-checker.env` file in your working folder (`setup` creates it after asking), or as an environment variable. Required for every command.
- Claude in Chrome (used first), or Playwright MCP as the backup. The browser run is never skipped unless neither is available.
- A test site URL. Browser runs never use a production site. On the test site they create, save, submit and purchase as the docs describe, and list every change in the report.
- A signed-in browser session on the test site. You sign in yourself when asked, or reuse a session you are already signed in with. The skill never stores or types credentials. See [browser](references/browser.md).
- The [cadence](../cadence/README.md) skill and MCP server, required for every command. Install it together with this skill:

  ```sh
  npx skills add appstrax/appstrax-skills --skill cadence --skill doc-checker
  ```
- `gh` access to the docs and code repos.
- Optional settings for the docs root, test URL, code repos and Cadence project. See [setup](references/setup.md).

## Version and updates

The current version is `metadata.version` in [SKILL.md](SKILL.md), and [RELEASE-NOTES.md](RELEASE-NOTES.md) lists what changed in each. Releases are tagged `doc-checker-v<version>`. The skill checks once per conversation whether a newer tag exists and tells you; it never updates itself. To update:

```sh
npx skills update doc-checker -p   # project install
npx skills update doc-checker -g   # global install
```

Restart your agent session afterwards. A symlinked install updates as soon as the files change.

## Docs it expects

Plain Markdown with frontmatter (`doc_type`, `slug`, `title`, `relates_to`) and the section structure in [references/specs/](references/specs/). The style rules are in [style-guide.md](references/style-guide.md).

## Stateless

The skill keeps no results, state or script files. Every run checks fresh. The only files it writes are the doc stamps, the `.doc-checker.env` settings file and the `DOC_CHECKER.md` rules file, all after asking. The settings file and the rules file are excluded from git locally (in `.git/info/exclude`) and are never part of your codebase. `DOC_CHECKER.md` holds your codebase's local rules and cannot override the skill's own rules. Cadence records what was raised, and each doc's `last_verified` and `verified_commit` record when it last passed.

## Limitations

- Not tested with real runs yet.
- The structure check covers frontmatter and sections only. Site-specific markup is not checked.
- Open PRs are checked in a browser only when you provide a preview URL.
